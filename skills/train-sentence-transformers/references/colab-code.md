# Training code for Google Colab

How the student runs it:
1. In Colab, choose Runtime → Change runtime type → a GPU (the free tier is usually a T4).
2. First cell: install packages (below). If Colab asks to restart the session afterwards, do so.
3. Paste the script into the next cell, edit the variables at the top, and run it with `SMOKE_TEST = True` first. That runs a single training step on about 50 rows, so mistakes show up in a minute. When it finishes with a `VERDICT` line, set `SMOKE_TEST = False` and run again for the real training.
4. Paste back the last part of the output (the baseline, the evaluation lines and the `VERDICT` line), or any error.

Install cell:

```python
%pip install -q -U "sentence-transformers[train]" datasets accelerate
```

To load the student's own file instead of a Hub dataset, upload it to Colab (or Google Drive) and use, for example, `load_dataset("csv", data_files="/content/pairs.csv", split="train")`. Check that the columns are in the order the loss expects and drop any extra ones.

These templates follow a proven structure (baseline first, smoke test, verdict line, saved model). They have not been run in this exact form, so read the first error carefully if one appears.

## A. Bi-encoder (embedding model) with MultipleNegativesRankingLoss

Works for (anchor, positive) pairs and (anchor, positive, negative…) rows. Evaluates on three NanoBEIR datasets (English) or on the student's own held-out rows.

```python
import logging
import os
from contextlib import nullcontext

import torch
from datasets import load_dataset
from sentence_transformers import (
    SentenceTransformer,
    SentenceTransformerModelCardData,
    SentenceTransformerTrainer,
    SentenceTransformerTrainingArguments,
)

try:  # newer releases
    from sentence_transformers.base.sampler import BatchSamplers
    from sentence_transformers.sentence_transformer.evaluation import (
        InformationRetrievalEvaluator,
        NanoBEIREvaluator,
    )
    from sentence_transformers.sentence_transformer.losses import MultipleNegativesRankingLoss
except ImportError:  # older releases
    from sentence_transformers.training_args import BatchSamplers
    from sentence_transformers.evaluation import InformationRetrievalEvaluator, NanoBEIREvaluator
    from sentence_transformers.losses import MultipleNegativesRankingLoss

# ---- edit these ----
MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"  # confirm the ID on its Hub page
DATASET_NAME = "sentence-transformers/all-nli"
DATASET_CONFIG = "triplet"          # None if the dataset has no configurations
TRAIN_SPLIT = "train"
EVAL_SPLIT = "dev"                  # None: hold out 5% of the training split
DROP_COLUMNS = []                   # e.g. ["id", "source"]: extra columns break training
TRAIN_SIZE = 20_000                 # rows used for training
EVAL_SIZE = 1_000
EVAL_MODE = "nanobeir"              # "nanobeir" (English benchmark) or "own" (held-out rows)
LANGUAGE = "en"
BATCH_SIZE = 64                     # lower to 32 or 16 if memory runs out
MAX_SEQ_LENGTH = 128                # longer texts are cut; 256 for paragraphs
EPOCHS = 1
LEARNING_RATE = 2e-5
RUN_NAME = "minilm-finetuned"
OUTPUT_DIR = f"models/{RUN_NAME}"   # or a Google Drive folder, so checkpoints survive
SMOKE_TEST = True                   # True: 1 step on 50 rows. Then set False.
PUSH_TO_HUB = False                 # True needs your own Hugging Face login with a write token
# --------------------

os.makedirs("logs", exist_ok=True)
logging.basicConfig(
    format="%(asctime)s - %(message)s",
    datefmt="%H:%M:%S",
    level=logging.INFO,
    handlers=[logging.StreamHandler(), logging.FileHandler(f"logs/{RUN_NAME}.log")],
    force=True,
)
for noisy in ("httpx", "httpcore", "huggingface_hub", "urllib3", "filelock", "fsspec"):
    logging.getLogger(noisy).setLevel(logging.WARNING)

has_gpu = torch.cuda.is_available()
use_bf16 = has_gpu and torch.cuda.get_device_capability()[0] >= 8   # A100, L4, A10G...
use_fp16 = has_gpu and not use_bf16                                 # T4, V100
logging.info(f"GPU: {torch.cuda.get_device_name(0) if has_gpu else 'none'} | bf16={use_bf16} fp16={use_fp16}")


def autocast_ctx():
    """Mixed precision for evaluator calls outside the trainer."""
    if not has_gpu:
        return nullcontext()
    return torch.autocast("cuda", dtype=torch.bfloat16 if use_bf16 else torch.float16)


# ---- data ----
train_dataset = load_dataset(DATASET_NAME, DATASET_CONFIG, split=TRAIN_SPLIT)
if EVAL_SPLIT:
    eval_dataset = load_dataset(DATASET_NAME, DATASET_CONFIG, split=EVAL_SPLIT)
else:
    parts = train_dataset.train_test_split(test_size=0.05, seed=12)
    train_dataset, eval_dataset = parts["train"], parts["test"]
if DROP_COLUMNS:
    train_dataset = train_dataset.remove_columns(DROP_COLUMNS)
    eval_dataset = eval_dataset.remove_columns(DROP_COLUMNS)
train_size = 50 if SMOKE_TEST else min(TRAIN_SIZE, len(train_dataset))
eval_size = 20 if SMOKE_TEST else min(EVAL_SIZE, len(eval_dataset))
train_dataset = train_dataset.shuffle(seed=12).select(range(train_size))
eval_dataset = eval_dataset.select(range(eval_size))
logging.info(f"train: {len(train_dataset):,} rows | eval: {len(eval_dataset):,} rows")
logging.info(f"columns (order matters): {train_dataset.column_names}")
logging.info(f"first row: {train_dataset[0]}")

# ---- model, loss, evaluator ----
model = SentenceTransformer(
    MODEL_NAME,
    model_card_data=SentenceTransformerModelCardData(
        language=LANGUAGE,
        model_name=f"{MODEL_NAME.split('/')[-1]} fine-tuned ({RUN_NAME})",
    ),
)
model.max_seq_length = MAX_SEQ_LENGTH
loss = MultipleNegativesRankingLoss(model)

if EVAL_MODE == "nanobeir":
    evaluator = NanoBEIREvaluator(dataset_names=["msmarco", "nfcorpus", "nq"], batch_size=64, show_progress_bar=False)
else:
    cols = eval_dataset.column_names
    queries = {f"q{i}": text for i, text in enumerate(eval_dataset[cols[0]])}
    corpus = {f"d{i}": text for i, text in enumerate(eval_dataset[cols[1]])}
    for col in cols[2:]:  # extra columns are negatives: add them as distractors
        corpus.update({f"{col}{i}": text for i, text in enumerate(eval_dataset[col])})
    relevant_docs = {f"q{i}": {f"d{i}"} for i in range(len(eval_dataset))}
    evaluator = InformationRetrievalEvaluator(
        queries=queries, corpus=corpus, relevant_docs=relevant_docs,
        name="own-eval", batch_size=64, show_progress_bar=False,
    )

logging.info("Baseline evaluation (before training):")
with autocast_ctx():
    baseline_eval = evaluator(model)[evaluator.primary_metric]
metric_key = f"eval_{evaluator.primary_metric}"   # read only after the evaluator has run once
logging.info(f"baseline {metric_key} = {baseline_eval:.4f}")

args = SentenceTransformerTrainingArguments(
    output_dir=OUTPUT_DIR,
    num_train_epochs=EPOCHS,
    max_steps=1 if SMOKE_TEST else -1,
    per_device_train_batch_size=BATCH_SIZE,
    per_device_eval_batch_size=BATCH_SIZE,
    learning_rate=LEARNING_RATE,
    weight_decay=0.01,
    warmup_steps=0.1,                 # older versions: use warmup_ratio=0.1 instead
    lr_scheduler_type="linear",
    fp16=use_fp16,
    bf16=use_bf16,
    batch_sampler=BatchSamplers.NO_DUPLICATES,   # essential for this loss
    eval_strategy="steps",
    eval_steps=0.1,
    save_strategy="steps",
    save_steps=0.1,                   # same as eval_steps, so the best checkpoint is kept
    save_total_limit=2,
    logging_steps=0.01,
    logging_first_step=True,
    load_best_model_at_end=True,
    metric_for_best_model=metric_key,
    greater_is_better=True,
    report_to="none",
    run_name=RUN_NAME,
    seed=12,
)

trainer = SentenceTransformerTrainer(
    model=model,
    args=args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    loss=loss,
    evaluator=evaluator,
)
trainer.train()

logging.info("Evaluation after training:")
with autocast_ctx():
    score = evaluator(model)[evaluator.primary_metric]
delta = score - baseline_eval
verdict = "WIN" if delta >= 0.005 else "MARGINAL" if delta >= 0 else "REGRESSION"
logging.info(f"VERDICT: {verdict} | score={score:.4f} | baseline={baseline_eval:.4f} | delta={delta:+.4f}")

final_dir = f"{OUTPUT_DIR}/final"
model.save_pretrained(final_dir)
logging.info(f"Saved final model to {final_dir}")

if PUSH_TO_HUB and not SMOKE_TEST:
    try:
        url = model.push_to_hub(RUN_NAME)
        logging.info(f"Uploaded to {url}")
    except Exception as err:  # a failed upload must not lose the trained model
        logging.error(f"Hub upload failed: {err}")
```

Changes for other bi-encoder setups:
- **(text1, text2, score) data**: `from ...losses import CoSENTLoss`, `loss = CoSENTLoss(model)`; evaluator `EmbeddingSimilarityEvaluator(sentences1=..., sentences2=..., scores=..., name="sts-dev")` from the same evaluation module; remove the `batch_sampler` line. Key becomes `eval_sts-dev_spearman_cosine`.
- **Matryoshka**: `loss = MatryoshkaLoss(model, MultipleNegativesRankingLoss(model), matryoshka_dims=[384, 256, 128, 64])` (dimensions must not exceed the model's embedding size; all-MiniLM-L6-v2 has 384).
- **Big effective batch**: `CachedMultipleNegativesRankingLoss(model, mini_batch_size=32)` with `BATCH_SIZE = 256`; do not turn on gradient checkpointing.
- **Prompts**: add `prompts={"anchor": "query: ", "positive": "passage: ", "negative": "passage: "}` to the arguments (keys are column names), and before saving set `model.prompts = {"query": "query: ", "document": "passage: "}`.

Using the trained model afterwards:

```python
model = SentenceTransformer("models/minilm-finetuned/final")
q = model.encode(["How do plants make food?"])
docs = model.encode(["Photosynthesis turns light into chemical energy.", "The Moon orbits the Earth."])
print(model.similarity(q, docs))   # higher = closer in meaning
```

## B. Cross-encoder (reranker) with mined hard negatives and BCE

Starts from (question, answer) pairs, mines 5 hard negatives per question with a fast retriever, and trains with `BinaryCrossEntropyLoss`, `pos_weight` = negatives ÷ positives, and early stopping.

```python
import logging
import os
from contextlib import nullcontext

import torch
from datasets import load_dataset, load_from_disk
from transformers import EarlyStoppingCallback
from sentence_transformers import (
    CrossEncoder,
    CrossEncoderModelCardData,
    CrossEncoderTrainer,
    CrossEncoderTrainingArguments,
    SentenceTransformer,
)
from sentence_transformers.cross_encoder.evaluation import CrossEncoderNanoBEIREvaluator
from sentence_transformers.cross_encoder.losses import BinaryCrossEntropyLoss
from sentence_transformers.util import mine_hard_negatives

# ---- edit these ----
MODEL_NAME = "microsoft/MiniLM-L12-H384-uncased"   # or an existing reranker (usually better)
DATASET_NAME = "sentence-transformers/gooaq"       # needs (question, answer) columns, in that order
RETRIEVER_NAME = "sentence-transformers/static-retrieval-mrl-en-v1"
TRAIN_SIZE = 20_000           # questions; each becomes 1 positive + NUM_NEGATIVES negative rows
EVAL_SIZE = 1_000
NUM_NEGATIVES = 5
BATCH_SIZE = 64
EPOCHS = 1
LEARNING_RATE = 2e-5
RUN_NAME = "minilm-reranker"
OUTPUT_DIR = f"models/{RUN_NAME}"
HARD_NEG_CACHE = f"data/{RUN_NAME}-hard-negatives"   # delete this folder to mine again
SMOKE_TEST = True
PUSH_TO_HUB = False
# --------------------

os.makedirs("logs", exist_ok=True)
logging.basicConfig(
    format="%(asctime)s - %(message)s",
    datefmt="%H:%M:%S",
    level=logging.INFO,
    handlers=[logging.StreamHandler(), logging.FileHandler(f"logs/{RUN_NAME}.log")],
    force=True,
)
for noisy in ("httpx", "httpcore", "huggingface_hub", "urllib3", "filelock", "fsspec"):
    logging.getLogger(noisy).setLevel(logging.WARNING)

has_gpu = torch.cuda.is_available()
use_bf16 = has_gpu and torch.cuda.get_device_capability()[0] >= 8
use_fp16 = has_gpu and not use_bf16


def autocast_ctx():
    if not has_gpu:
        return nullcontext()
    return torch.autocast("cuda", dtype=torch.bfloat16 if use_bf16 else torch.float16)


model = CrossEncoder(
    MODEL_NAME,
    num_labels=1,   # one relevance score per pair; goes with BCE
    model_card_data=CrossEncoderModelCardData(language="en", model_name=f"{RUN_NAME} reranker"),
)

train_size = 50 if SMOKE_TEST else TRAIN_SIZE
eval_size = 20 if SMOKE_TEST else EVAL_SIZE
cache_dir = HARD_NEG_CACHE + ("-smoke" if SMOKE_TEST else "")
if os.path.isdir(cache_dir):
    labeled = load_from_disk(cache_dir)
else:
    pairs = load_dataset(DATASET_NAME, split="train").select(range(train_size + eval_size))
    retriever = SentenceTransformer(RETRIEVER_NAME)
    labeled = mine_hard_negatives(
        dataset=pairs,
        model=retriever,
        num_negatives=NUM_NEGATIVES,
        range_min=10,               # skip the top 10, which often contain real answers
        range_max=100,
        sampling_strategy="top",
        output_format="labeled-pair",   # (question, passage, label 1/0)
        use_faiss=False,            # True is faster but needs the faiss package
    )
    labeled.save_to_disk(cache_dir)
    del retriever
    torch.cuda.empty_cache()

split = labeled.train_test_split(test_size=eval_size, seed=12)
train_dataset, eval_dataset = split["train"], split["test"]
logging.info(f"train: {len(train_dataset):,} rows | eval: {len(eval_dataset):,} rows | columns: {train_dataset.column_names}")

n_pos = sum(1 for label in train_dataset["label"] if label > 0.5)
n_neg = len(train_dataset) - n_pos
pos_weight = n_neg / max(n_pos, 1)
logging.info(f"positives: {n_pos:,} | negatives: {n_neg:,} | pos_weight: {pos_weight:.2f}")
loss = BinaryCrossEntropyLoss(model, pos_weight=torch.tensor(pos_weight))

evaluator = CrossEncoderNanoBEIREvaluator(dataset_names=["msmarco", "nfcorpus", "nq"], batch_size=64)
logging.info("Baseline evaluation (before training):")
with autocast_ctx():
    baseline_eval = evaluator(model)[evaluator.primary_metric]
metric_key = f"eval_{evaluator.primary_metric}"   # eval_NanoBEIR_R100_mean_ndcg@10

args = CrossEncoderTrainingArguments(
    output_dir=OUTPUT_DIR,
    num_train_epochs=EPOCHS,
    max_steps=1 if SMOKE_TEST else -1,
    per_device_train_batch_size=BATCH_SIZE,
    per_device_eval_batch_size=BATCH_SIZE,
    learning_rate=LEARNING_RATE,
    weight_decay=0.01,
    warmup_steps=0.1,
    lr_scheduler_type="linear",
    fp16=use_fp16,
    bf16=use_bf16,
    eval_strategy="steps",
    eval_steps=0.1,
    save_strategy="steps",
    save_steps=0.1,
    save_total_limit=2,
    logging_steps=0.01,
    logging_first_step=True,
    load_best_model_at_end=True,
    metric_for_best_model=metric_key,
    greater_is_better=True,
    report_to="none",
    run_name=RUN_NAME,
    seed=12,
)

trainer = CrossEncoderTrainer(
    model=model,
    args=args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    loss=loss,
    evaluator=evaluator,
    callbacks=[EarlyStoppingCallback(early_stopping_patience=3)],   # rerankers often peak mid-training
)
trainer.train()

with autocast_ctx():
    score = evaluator(model)[evaluator.primary_metric]
delta = score - baseline_eval
verdict = "WIN" if delta >= 0.005 else "MARGINAL" if delta >= 0 else "REGRESSION"
logging.info(f"VERDICT: {verdict} | score={score:.4f} | baseline={baseline_eval:.4f} | delta={delta:+.4f}")

final_dir = f"{OUTPUT_DIR}/final"
model.save_pretrained(final_dir)
logging.info(f"Saved final model to {final_dir}")

if PUSH_TO_HUB and not SMOKE_TEST:
    try:
        logging.info(f"Uploaded to {model.push_to_hub(RUN_NAME)}")
    except Exception as err:
        logging.error(f"Hub upload failed: {err}")
```

Notes:
- With a raw base such as MiniLM-L12-H384-uncased, the baseline score is low (the scoring head is untrained), so a large gain is expected. Starting from an existing reranker gives a higher baseline and a smaller, more meaningful gain.
- For any loss other than BCE/CE, build the model with `activation_fn=torch.nn.Identity()`.
- Using it: `model.rank("How do plants make food?", ["passage one", "passage two"])` returns the passages' positions in the list with their scores, best first.

## C. Sparse encoder (SPLADE): changes to template A

```python
from sentence_transformers import (
    SparseEncoder, SparseEncoderModelCardData, SparseEncoderTrainer, SparseEncoderTrainingArguments,
)
from sentence_transformers.sparse_encoder.evaluation import SparseNanoBEIREvaluator
from sentence_transformers.sparse_encoder.losses import SparseMultipleNegativesRankingLoss, SpladeLoss

MODEL_NAME = "distilbert/distilbert-base-uncased"   # must have a fill-mask head
model = SparseEncoder(MODEL_NAME)
loss = SpladeLoss(
    model=model,
    loss=SparseMultipleNegativesRankingLoss(model=model),
    query_regularizer_weight=5e-5,
    document_regularizer_weight=3e-5,
)
evaluator = SparseNanoBEIREvaluator(dataset_names=["msmarco", "nfcorpus", "nq"])
# key: eval_NanoBEIR_mean_dot_ndcg@10; batch size 32; keep BatchSamplers.NO_DUPLICATES
# use SparseEncoderTrainingArguments and SparseEncoderTrainer in place of the SentenceTransformer ones

# after training, report sparsity on the verdict line:
with autocast_ctx():
    result = evaluator(model)
score = result[evaluator.primary_metric]
qad = next((v for k, v in result.items() if k.endswith("query_active_dims")), "n/a")
cad = next((v for k, v in result.items() if k.endswith("corpus_active_dims")), "n/a")
# add f" | query_active={qad} corpus_active={cad}" to the VERDICT line
```

Healthy sparsity: about 30–50 active dimensions per query and 150–250 per document. A good nDCG with thousands of active dimensions is not a win.
