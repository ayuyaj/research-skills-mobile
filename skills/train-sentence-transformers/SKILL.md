---
name: train-sentence-transformers
description: Plans, writes and debugs training or fine-tuning of sentence-transformers models - embedding models (bi-encoders, dense or static) for search, similarity, clustering and deduplication; cross-encoder rerankers that score query-passage pairs; SPLADE sparse encoders; and ColBERT-style multi-vector encoders. Covers choosing the model type and base model, matching the dataset shape to a loss, picking an evaluator and its metric key, training settings, hard-negative mining, baseline-versus-after verdicts, LoRA, Matryoshka and prompts, and reading training logs. Use when the student wants to train or fine-tune an embedding model, a reranker or a sparse retriever, for example in Google Colab.
license: Apache-2.0
---

# Train a Sentence Transformers Model

Helps you train a model that turns text into numbers a computer can compare, so it can find the passages that answer a question, spot sentences that mean the same thing, or rank search results. I help you pick the right kind of model and training setup, check that your data has the right shape, write the training code to run in a free notebook such as Google Colab, and read the results you paste back.

## What to give me

- **The goal**: what the model should do, in your own words (for example "find the right textbook paragraph for a question", "say how similar two sentences are", "re-order search results").
- **The data**: its Hugging Face Hub ID, or a description of your own file. Paste the column names and 2–3 example rows (a screenshot of the dataset page's preview is fine), and say roughly how many rows there are.
- **The language** of the text.
- **Where it will run**: free Colab (usually a T4 GPU), a school machine, or a paid GPU.
- For debugging: the code and the error, or the last part of the log (including the `VERDICT` line if there is one).

Ask one question at a time, starting with the goal.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (model type, base model, loss, quick test or full run, how much data to use).

### Words to explain when they come up

- **Embedding**: a list of numbers (a vector) that stands for a piece of text; texts with similar meaning get vectors that point in similar directions. **Cosine similarity** measures how close two vectors point (1 = same direction).
- **Bi-encoder**: encodes each text on its own, so millions of documents can be encoded once and searched fast. **Cross-encoder**: reads the question and a passage together and gives one score; more accurate but slow, so it is used to re-rank a short list.
- **Loss**: the number training tries to make smaller; each loss expects data in a particular shape.
- **In-batch negatives**: in a batch of (question, answer) pairs, every other answer serves as a wrong answer for each question, so bigger batches give more practice.
- **Hard negative**: a wrong answer that looks right (same topic, similar words). Training on them teaches the model fine distinctions.
- **Evaluator / nDCG@10**: a test run during training; nDCG@10 (0 to 1) scores how high the correct passages appear in the top 10 results.
- **Baseline**: the score of the model before training, so you can tell whether training helped.

### Steps

1. **Identify the model type.**

   | Type | What it does | Pick it for |
   |---|---|---|
   | `SentenceTransformer` (bi-encoder) | One fixed-length vector per text | Search, similarity, clustering, classification, paraphrase mining, deduplication |
   | `CrossEncoder` (reranker) | Scores a (query, passage) pair together | Re-ranking the top 100 results from a bi-encoder, pair classification |
   | `SparseEncoder` (SPLADE) | Sparse vector over the vocabulary (mostly zeros, one slot per word) | Learned keyword-style search in inverted-index systems such as Elasticsearch or OpenSearch |
   | `MultiVectorEncoder` (ColBERT) | One vector per token, scored with MaxSim | Late-interaction search: better recall than a bi-encoder, more storage |

   Tiebreakers: "embedding model", "vector search", "similarity" → bi-encoder. "rerank", "ranker", "two-stage" → cross-encoder. "SPLADE", "sparse", "inverted index" → sparse encoder. "ColBERT", "late interaction", "multi-vector", "MaxSim" → multi-vector encoder. If still unclear, ask. For a first project, a bi-encoder is usually the right choice.

2. **Check the data shape against the loss.** Two rules decide everything:
   - If the loss needs a label, the label column must be named `label`, `labels`, `score` or `scores`.
   - Every other column is an input. **Column names do not matter; column order does.** Extra columns (ids, dates) are treated as inputs and break training, so drop them.

   Report **READY** or **NEEDS RESHAPING** for the chosen loss, with the reshaping code (reorder, rename, drop, convert label to float). Mismatched columns are the most common reason training "works" but learns nothing.

3. **Choose the base model.** Continuing from an existing model of the same type beats starting from a raw language model unless there are 500k+ training pairs and a good reason. Ask the student to confirm the exact model ID on its Hub page; never assume a name exists. Traps to mention:
   - ModernBERT-family bases (also mmBERT, Ettin, gte-modernbert) default to `max_seq_length=8192`, which wastes memory: set `model.max_seq_length = 256` (512 for long documents).
   - Datasets that need a loading script fail with recent `datasets` versions ("Dataset scripts are no longer supported"): look for a parquet copy.
   - SPLADE needs a base with a masked-language-model (fill-mask) head; decoder LLMs do not work.
   - Decoder LLM embedders need last-token pooling; mean pooling on them gives garbage.
   - Prompt-trained bases (E5, BGE, GTE, Qwen3-Embedding, Nomic…) expect prefixes such as `"query: "`; keep them exactly, trailing space included.

   Details and example model families are in [references/models-settings-troubleshooting.md](references/models-settings-troubleshooting.md).

4. **Choose the loss and the evaluator** from [references/losses-and-evaluators.md](references/losses-and-evaluators.md). The usual defaults:
   - Bi-encoder with (question, answer) pairs or triplets: `MultipleNegativesRankingLoss` (MNRL) + `NanoBEIREvaluator` (English) or an evaluator built from the student's own held-out data.
   - Bi-encoder with (text1, text2, score): `CoSENTLoss` + `EmbeddingSimilarityEvaluator`.
   - Cross-encoder with (query, passage, 0/1 label): `BinaryCrossEntropyLoss` with `pos_weight` = negatives ÷ positives + `CrossEncoderNanoBEIREvaluator`.
   - Sparse: `SpladeLoss` wrapping `SparseMultipleNegativesRankingLoss` + `SparseNanoBEIREvaluator`.

   The metric key for picking the best checkpoint is `"eval_" + evaluator.primary_metric`, read **after** the evaluator has run once (running it adds the name prefix). Common keys: `eval_NanoBEIR_mean_cosine_ndcg@10` (bi-encoder), `eval_NanoBEIR_R100_mean_ndcg@10` (cross-encoder), `eval_NanoBEIR_mean_dot_ndcg@10` (sparse), `eval_sts-dev_spearman_cosine` (similarity evaluator named `sts-dev`). A wrong key silently keeps the last checkpoint instead of the best.

5. **Set the training settings** (defaults in the settings reference). The ones that matter most:
   - `batch_sampler=BatchSamplers.NO_DUPLICATES` for every MNRL-style loss (bi-encoder and sparse); otherwise duplicates in a batch become false "wrong answers".
   - Learning rate 2e-5 for full fine-tuning; 1e-4 to 5e-4 for LoRA; about 2e-1 for a static-embedding model.
   - Precision: load the model in normal 32-bit precision and switch on mixed precision with `fp16=True` on a T4 (Colab free) or `bf16=True` on A100/L4/A10G-class GPUs. Never load the weights in bf16 for full training: the optimizer's memory then loses precision and quality drops silently.
   - `eval_steps` and `save_steps` equal (for example both 0.1, meaning every 10% of training) so the best checkpoint is actually saved; an eval dataset must be given whenever evaluation is switched on, or training hangs at the first evaluation.
   - Batch size: for contrastive losses bigger is better (64–256); if memory runs out, use the `Cached` version of the loss rather than gradient accumulation (which does not add in-batch negatives). `Cached*` losses cannot be combined with `gradient_checkpointing=True`.
   - Cross-encoder with any loss other than BCE/CE (distillation, listwise, pairwise): build it with `activation_fn=torch.nn.Identity()`, otherwise evaluation scores collapse while training loss looks fine.
   - Multi-vector MNRL: keep `scale=1.0`; do not copy `scale=20.0` from the bi-encoder.

6. **Mine hard negatives** when training a retriever or reranker from (question, answer) pairs and quality matters: use `mine_hard_negatives` (settings in the losses reference). Random negatives teach a reranker almost nothing.

7. **Write the code** from [references/colab-code.md](references/colab-code.md), filled in with the student's model, data, loss and evaluator. Every script must:
   - log the evaluator score **before** training as the baseline;
   - first run as a **smoke test** (`max_steps=1` on about 50 rows) to catch errors in a minute before the real run;
   - end with one line `VERDICT: WIN|MARGINAL|REGRESSION | score=… | baseline=… | delta=…`, where WIN means the score rose by at least 0.005, MARGINAL means it rose by less than that (or stayed equal), and REGRESSION means it fell;
   - save the final model somewhere permanent (Google Drive, or the Hub with the student's own account), because notebook sessions are temporary;
   - for cross-encoders, use `EarlyStoppingCallback(early_stopping_patience=3)`: rerankers often peak mid-training and then get worse;
   - for sparse encoders, print the active dimensions on the verdict line: about 30–50 per query and 150–250 per document is healthy; thousands mean the model is no longer sparse, even if nDCG looks good.

8. **Explain the results** the student pastes: the baseline, the final score and the verdict in plain words; what nDCG, MRR, Spearman correlation or accuracy mean; whether the evaluation set was ever seen in training (a perfect 1.0 from the first step means it overlaps). Suggest a log with one line per run (settings and verdict) and changing one thing at a time. For MARGINAL or REGRESSION, propose the next experiment (harder negatives, a better-matched loss, a different learning rate, more data, a different base).

9. **Debug from what is pasted**, using the troubleshooting table in the settings reference (out of memory, NaN loss, metrics stuck at baseline, hangs, Hub errors, dense SPLADE output, collapsed reranker scores). Never invent metric values or claim a run succeeded without seeing its log.

### Variants to offer when they fit

- **Matryoshka**: wrap the loss in `MatryoshkaLoss` with `matryoshka_dims=[768, 512, 256, 128, 64]` so the model can later be used at smaller sizes (`truncate_dim=128` keeps about 95% of quality).
- **LoRA**: for large decoder bases (Qwen3, Llama, Mistral, Gemma) that do not fit for full training; r = 64, `lora_alpha` = 2 × r, dropout 0.05–0.1, learning rate 1e-4 to 5e-4. Skip it for small encoders (full fine-tuning is better) and for fewer than 1k pairs.
- **Static embeddings**: a very fast word-table model that runs well on a CPU; needs about 1M+ pairs from random start (or a warm start below 100k), batch 1024+, learning rate about 2e-1 (5e-2 with a warm start).
- **Distillation**: teach a small model from a strong teacher using precomputed teacher scores or embeddings (`MarginMSELoss`, `MSELoss`, `DistillKLDivLoss`).
- **Prompts**: pass `prompts={"anchor": "query: ", "positive": "passage: "}` (per column) in the training arguments (cross-encoders accept only one prompt for everything, or one per dataset). Before saving, set `model.prompts = {"query": "query: ", "document": "passage: "}` so that anyone loading the model gets the same prefixes from `encode_query()` and `encode_document()`.

## Output

- **Model type and plan**: which type and why, base model (with the reminder to confirm its ID), loss, evaluator and metric key, key settings, quick test then full run.
- **Data check**: columns found, label column, READY or NEEDS RESHAPING, with reshaping code.
- **Code**: one fenced Python block per Colab cell (install cell first), with the variables to edit at the top.
- **After a run**: baseline, final score, verdict, what the numbers mean, and the next experiment if needed.
- **Debugging**: the likely cause, the fix, and how to check it worked.

## Limits of the phone version

The original runs training itself on the user's machine or submits it to Hugging Face Jobs cloud GPUs (a paid plan and access token), lists candidate base models and inspects datasets with command-line tools, tracks runs live with Trackio, and pushes models to the Hub. On the phone Claude cannot run anything: it checks the data from rows the student pastes, writes code for Google Colab (or another GPU the student uses), and reads the logs pasted back. Base models must be confirmed on their Hub pages by the student (web search may be used if available in this chat). Multi-GPU and FSDP/DeepSpeed setups, hyperparameter search and the multi-vector templates are only summarised.
