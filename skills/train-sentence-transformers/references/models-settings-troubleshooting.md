# Base models, training settings and troubleshooting

## 1. Choosing a base model

Leaderboards change every few months, so treat the names below as families to look at, not a fixed "best" list. The student should open the model's Hub page to confirm the exact ID, the embedding size, the maximum text length, the licence and the languages. If web search is available in this chat, it can be used to compare current options (for example on the MTEB leaderboard); otherwise ask the student to check the page and paste what it says.

**General rule**: continuing from an existing model of the same type beats starting from a raw language model plus 100k–500k pairs. Start from a raw base only with 500k+ pairs and a reason (a very different domain).

### Bi-encoder
- English retrievers: `sentence-transformers/all-*` (for example all-MiniLM-L6-v2, all-mpnet-base-v2, still among the most downloaded), `BAAI/bge-*-en-v1.5`, `nomic-ai/nomic-embed-text-v1.5`, `mixedbread-ai/mxbai-embed-large-v1`, `Alibaba-NLP/gte-*`, `Snowflake/snowflake-arctic-embed-*`.
- Multilingual: `sentence-transformers/paraphrase-multilingual-*`, `intfloat/multilingual-e5-*`, `google/embeddinggemma-300m`.
- Long documents (8k+ tokens): `nomic-ai/modernbert-embed-*`.
- Decoder LLM embedders (need last-token pooling): `Qwen/Qwen3-Embedding-*` (0.6B, 4B, 8B).
- Raw bases for starting fresh (500k+ pairs): `microsoft/mpnet-base`, `answerdotai/ModernBERT-base`, `google-bert/bert-base-uncased`; multilingual `FacebookAI/xlm-roberta-base`, `microsoft/mdeberta-v3-base`.

### Cross-encoder (reranker)
- English: `cross-encoder/ms-marco-*`, `BAAI/bge-reranker-*`, `mixedbread-ai/mxbai-rerank-*`, `Alibaba-NLP/gte-reranker-modernbert-*`.
- Multilingual: `cross-encoder/mmarco-*`, `BAAI/bge-reranker-v2-m3`, `Alibaba-NLP/gte-multilingual-reranker-*`.
- Raw bases: `microsoft/MiniLM-L12-H384-uncased`, `answerdotai/ModernBERT-base`; multilingual `FacebookAI/xlm-roberta-base`.
- Data guide: 10k–100k labelled pairs to continue training on your own domain; 500k+ for a production model from scratch. A usable small multilingual reranker is about 100M+ parameters.

### Sparse encoder (SPLADE)
- Continue from: `naver/splade-*`, `opensearch-project/opensearch-neural-sparse-encoding-*`, `prithivida/Splade_PP_en_v*`.
- Fresh start: any encoder with a fill-mask head (`distilbert/distilbert-base-uncased`, `google-bert/bert-base-uncased`, multilingual `FacebookAI/xlm-roberta-base`). Plain encoders without that head and decoder LLMs do not work.
- Data guide: 50k+ triplets to adapt an existing SPLADE; 500k+ triplets with hard negatives for a competitive model from scratch.

### Architecture and pooling (bi-encoder)

| Family | Examples | Pooling |
|---|---|---|
| Encoder | BERT, RoBERTa, MPNet, ModernBERT, XLM-R | `mean` (default, strongest) or `cls` if the base was trained that way |
| Decoder (causal LLM) | Qwen, Llama, Mistral, Gemma | `lasttoken` only (in a causal model only the last token has seen the whole text; mean pooling gives garbage) |
| Static embeddings | `StaticEmbedding` | none (a lookup table averaged over tokens) |

Loading a raw encoder such as `SentenceTransformer("microsoft/mpnet-base")` adds mean pooling automatically. Do not change pooling partway through training. Do not use a checkpoint fine-tuned for another task (for example a question-answering model) as a base: its head is not a usable embedding.

**Static models**: size = vocabulary size × dimension × 4 bytes, so pick a small-vocabulary tokenizer (a 30k-vocabulary tokenizer at 128 dimensions is about 15 MB; a 250k vocabulary at 256 dimensions is about 256 MB). Not suitable for tasks that need context (words with several meanings, long-range structure).

### Traps
- ModernBERT, mmBERT, Ettin, gte-modernbert and nomic-modernbert bases default to `max_seq_length=8192`, using memory for 8192-token inputs whatever the data: set `model.max_seq_length = 256` (512 for documents).
- Recent `datasets` versions reject datasets that need a loading script ("Dataset scripts are no longer supported"); use a parquet copy (for example `sentence-transformers/miracl` instead of `miracl/miracl`).
- Non-English retrieval data to look at: `sentence-transformers/miracl`, `unicamp-dl/mmarco` (14 languages).

## 2. Training settings

```python
args = SentenceTransformerTrainingArguments(
    output_dir="models/my-model",
    num_train_epochs=1,                  # 1 for large data (500k+), 3-10 for small
    per_device_train_batch_size=64,
    per_device_eval_batch_size=64,
    learning_rate=2e-5,
    warmup_steps=0.1,                    # a fraction below 1 = share of all steps
    lr_scheduler_type="linear",
    fp16=True,                           # T4 / V100; use bf16=True on A100, L4, A10G, RTX 30xx/40xx
    batch_sampler=BatchSamplers.NO_DUPLICATES,
    eval_strategy="steps", eval_steps=0.1,
    save_strategy="steps", save_steps=0.1,
    save_total_limit=2,
    load_best_model_at_end=True,
    metric_for_best_model="eval_NanoBEIR_mean_cosine_ndcg@10",
    greater_is_better=True,
    logging_steps=0.01, logging_first_step=True,
    report_to="none",
    run_name="my-model",
    seed=12,
)
```

- **Duration**: `num_train_epochs`, or `max_steps` for a fixed budget (overrides epochs).
- **Effective batch** = per-device batch × number of GPUs × gradient accumulation steps. Contrastive losses: as large as memory allows (64–256). Similarity-score losses: 16–64. Cross-encoders: 32–128. Gradient accumulation does **not** add in-batch negatives; use a `Cached*` loss instead. In-batch negatives per question = batch size − 1 (63 for batch 64). For a large retrieval corpus aim for 512+; for small clean similarity data 64 is plenty.
- **Learning rate**: 2e-5 full fine-tuning; 1e-4 to 5e-4 LoRA; about 2e-1 static embeddings from random start (5e-2 warm start). If the loss becomes NaN, lower the learning rate first. `"cosine"` scheduling works as well as `"linear"`. Older `transformers` versions that reject a fraction in `warmup_steps` accept `warmup_ratio=0.1`.
- **Precision**: load weights in 32-bit (the default) and let `fp16=True`/`bf16=True` handle mixed precision. Never pass `torch_dtype=torch.bfloat16` for full training (the optimizer state becomes bf16 and quality drops silently). Never set both flags. Exception: with LoRA, the frozen base may be loaded in bf16, since the trained adapter stays in 32-bit.

  | GPU | Use |
  |---|---|
  | T4, V100, RTX 20xx | `fp16=True` |
  | RTX 30xx/40xx, A10G, A100, L4, H100 | `bf16=True` (more stable) |
  | Apple M-series / others | `fp16` or 32-bit |

- **Sampler**: `NO_DUPLICATES` for MNRL-style losses (bi-encoder and sparse); `GROUP_BY_LABEL` for batch-triplet losses.
- **Evaluation and saving**: `save_steps` equal to (or a multiple of) `eval_steps` when `load_best_model_at_end=True`; `eval_strategy="epoch"` needs `save_strategy="epoch"`. Evaluation switched on without an eval dataset makes training hang.
- **Early stopping**: `callbacks=[EarlyStoppingCallback(early_stopping_patience=3)]` (from `transformers`), which needs `load_best_model_at_end` and the metric key. Strongly recommended for cross-encoders; bi-encoders and sparse encoders usually plateau rather than get worse.
- **Resuming**: `trainer.train(resume_from_checkpoint=True)` continues from the latest checkpoint in `output_dir` (on Colab, put `output_dir` on Google Drive so checkpoints survive a disconnect).
- **Memory savers**: `gradient_checkpointing=True` (about 30% slower, about 40% less activation memory; not with `Cached*` losses), shorter `max_seq_length`, `dataloader_num_workers=2`.
- Leave `remove_unused_columns` at its default and the Adam settings alone unless there is a specific reason. Runs are not bit-for-bit reproducible across different GPUs even with a fixed seed.
- **Hub saving** (optional, needs the student's own account and a token with write permission): `model.push_to_hub("name")` at the end, wrapped in `try/except` so a failed upload does not lose the run; or `push_to_hub=True`, `hub_model_id=…`, `hub_strategy="every_save"` in the arguments to upload every checkpoint.

## 3. Out of memory: what to try, in order

1. Lower `per_device_train_batch_size`; for MNRL, switch to the Cached loss with a small `mini_batch_size` and keep the large batch.
2. Gradient accumulation (for non-contrastive losses).
3. `gradient_checkpointing=True` (not with `Cached*` losses).
4. Mixed precision if not already on.
5. Shorter inputs: `model.max_seq_length = 128`.
6. LoRA for large decoder bases.
7. A bigger GPU. (The original also covers multi-GPU, FSDP and DeepSpeed, which are not available on free Colab.)

## 4. Troubleshooting table

| Symptom | Likely cause and fix |
|---|---|
| `CUDA out of memory` | Section 3 |
| Loss is `nan` or `inf` | Lower the learning rate (5e-6 or 1e-6); keep warmup at 0.1; bf16 instead of fp16 if the GPU supports it (or a 32-bit sanity run); look for empty strings, missing labels or wrong column counts (`print(dataset[:5])`); try `max_grad_norm=1.0`; some inputs (only spaces or unusual characters) may produce no tokens |
| Metrics stay at the baseline | Check column order and label name against the loss; negatives too easy (mine hard negatives); metric key does not match the evaluator (the last checkpoint is kept instead of the best); `NO_DUPLICATES` missing; wrong base for the task (for example a decoder LLM for short-text similarity); learning rate too low; too little data (contrastive losses need more than about 10k pairs to be meaningful) |
| Training hangs at the first evaluation | Evaluation switched on but no (or an empty) eval dataset: give one or set `eval_strategy="no"` |
| Error "element 0 of tensors does not require grad" with a Cached loss | `gradient_checkpointing=True` is on; switch it off |
| "None of the inputs have requires_grad=True" with Cached loss and LoRA | After adding the adapter call `model.transformers_model.enable_input_require_grads()` |
| Hub upload error 401 or 403 | Not logged in, token without write permission, or wrong repository name |
| `encode` gives constant, zero or NaN vectors | Base is a task-specific checkpoint (use the underlying pretrained model); decoder with mean pooling (use last-token); SPLADE base without a fill-mask head |
| Eval score is 1.0 from the first evaluation | Evaluation data overlaps training data; split again and check the splits are separate |
| Cross-encoder nDCG crashes after distillation, listwise or pairwise training | Default sigmoid activation; rebuild with `activation_fn=torch.nn.Identity()` and retrain |
| LambdaLoss training loss around 1e-4 | Normal with long candidate lists; judge by the evaluation metric |
| `num_labels` mismatch on a cross-encoder | `num_labels=1` with BCE; 2 or more with `CrossEntropyLoss` |
| SPLADE vectors have thousands of non-zero entries | `SpladeLoss` wrapper missing; regulariser weights too low (raise towards 1e-4); run too short for the warm-up ramp to finish |
| "The dataset has … columns but the loss expects N" | Drop extra columns or reorder with `select_columns` |
| `KeyError: 'scores'` when predicting with a custom cross-encoder head | The head must write `features["scores"]` |
| `ImportError: Module "__main__" does not define …` when loading | A custom module class was defined inside the training notebook; rebuild from stock modules or move it into an importable file |
| Model loaded from the Hub ignores `prompt_name="query"` | Prompts were not saved; set `model.prompts` before saving |
| Encoding is very slow | Model is on the CPU (`model.to("cuda")`); for CPU-only use, consider a static-embedding model |
| Model card missing or warning about it | Pass `model_card_data=SentenceTransformerModelCardData(...)` with explicit fields |
| Labels read as text after loading a CSV | Convert: `dataset.map(lambda x: {"label": float(x["label"])})` |
| Colab session disconnected mid-run | Put `output_dir` on Google Drive, then `trainer.train(resume_from_checkpoint=True)`; use fewer rows or `max_steps` |
