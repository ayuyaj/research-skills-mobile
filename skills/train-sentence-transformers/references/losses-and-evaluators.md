# Losses, evaluators and hard negatives

The first rule: **pick the loss that matches the data you have**, not the other way round. Then pick the evaluator that measures what the model will be used for, and copy its exact metric key.

Column rules (all model types): a label column must be named `label`, `labels`, `score` or `scores`; every other column is an input, matched **by order, not by name**. Example: `CoSENTLoss` wants 2 inputs then a float label, so `["premise", "hypothesis", "score"]` works and `["score", "premise", "hypothesis"]` does not.

## 1. Bi-encoder (`SentenceTransformer`) losses

| You have | Use |
|---|---|
| (anchor, positive) pairs | `MultipleNegativesRankingLoss` (MNRL), or the Cached version for big batches |
| (anchor, positive, negative) triplets, or more negatives per row | MNRL (handles extra negative columns natively) |
| (text1, text2, score) with score in [0, 1] or [-1, 1] | `CoSENTLoss` (strongly recommended) |
| (text1, text2, label) with label 0 or 1 | `OnlineContrastiveLoss` |
| (text, class id) single text column with an integer class | `BatchAllTripletLoss` (needs `batch_sampler=BatchSamplers.GROUP_BY_LABEL`) |
| (query, positive, negative, score difference from a teacher) | `MarginMSELoss` (distillation) |
| (text, teacher embedding) | `MSELoss` (embedding distillation) |
| (query, list of passages, list of teacher scores) | `DistillKLDivLoss` (listwise distillation) |
| Want several output sizes from one training | Wrap any of the above in `MatryoshkaLoss` |
| Only unlabelled sentences | `DenoisingAutoEncoderLoss` (TSDAE) or `ContrastiveTensionLossInBatchNegatives` |

Notes on the main ones:
- **MNRL** uses in-batch negatives. Default `scale=20.0` (temperature 0.05). Always set `batch_sampler=BatchSamplers.NO_DUPLICATES`. Batch size matters a lot: more in-batch negatives give better learning.
- **CachedMultipleNegativesRankingLoss(model, mini_batch_size=32)** computes the same loss over a large batch while only processing 32 at a time; set `per_device_train_batch_size` to the effective batch you want (256+). Incompatible with `gradient_checkpointing=True`.
- **MultipleNegativesSymmetricRankingLoss**: MNRL in both directions; slightly better when the two sides are interchangeable (paraphrases, deduplication).
- **GISTEmbedLoss(model, guide=…)**: uses a second pretrained model to remove in-batch negatives that are actually correct answers; slower, strong when the corpus has many near-duplicates.
- **TripletLoss**: fixed-margin loss on given triplets; simpler than MNRL; with easy negatives the loss hits zero and learning stops, so mine hard negatives first.
- **Batch-triplet losses** (`BatchAllTripletLoss`, `BatchHardTripletLoss`, `BatchSemiHardTripletLoss`, `BatchHardSoftMarginTripletLoss`): for classification-style data where samples of the same class should end up close.
- **CoSENTLoss** trains on the ranking of pairs (if pair A scores higher than pair B, the model should too); works with small datasets (about 5k pairs). `AnglELoss` is an alternative. `CosineSimilarityLoss` (squared error, wants scores in [0, 1]) is usually worse. CoSENT and AnglE ignore the absolute scale, so 0–5 scores need dividing by 5 only for `CosineSimilarityLoss`.
- **OnlineContrastiveLoss** ignores pairs that are already easy, so it copes better with noisy labels than `ContrastiveLoss`. `SoftmaxLoss` (NLI-style 3-class labels) is historically important but usually beaten by MNRL.
- **Distillation labels**: `MSELoss` needs the teacher's full embedding vector per row; `MarginMSELoss` needs `teacher(q, pos) - teacher(q, neg)` precomputed per row (the loss does not run the teacher).
- **MatryoshkaLoss(model, base_loss, matryoshka_dims=[768, 512, 256, 128, 64])**; `Matryoshka2dLoss` also lets you drop layers; `AdaptiveLayerLoss` trains every layer as a possible early exit.

## 2. Cross-encoder (reranker) losses

| You have | Use | Family |
|---|---|---|
| (query, passage, label) with label 0/1 or in [0, 1] | `BinaryCrossEntropyLoss` (default) | Pointwise |
| (query, passage, class id), several classes | `CrossEntropyLoss` with `num_labels` = number of classes | Pointwise |
| (query, positive) only, want contrastive | `CachedMultipleNegativesRankingLoss` | Contrastive |
| (query, list of passages, list of relevance labels) | `LambdaLoss` (strongest), or `ListNetLoss`, `ListMLELoss`, `PListMLELoss` | Listwise |
| (query, positive, negative) | `RankNetLoss` (fine for short lists, under about 20) | Pairwise |
| (query, passage, teacher score) | `MSELoss`; with (query, pos, neg, score difference) `MarginMSELoss` | Distillation |

- **BCE** `pos_weight`: when each positive comes with several negatives, set `pos_weight = number of negatives / number of positives` (for 1 positive + 5 hard negatives, 5.0), passed as `torch.tensor(value)`. Without it the positives are under-weighted.
- `num_labels=1` goes with BCE; `num_labels` 2 or more goes with `CrossEntropyLoss`.
- **Identity activation is mandatory for every loss except BCE and CE**: build the model with `CrossEncoder(name, num_labels=1, activation_fn=torch.nn.Identity())`. The default sigmoid squashes large scores to about 1.0 at evaluation, so the ranking collapses (for example nDCG falling from 0.59 to 0.14) while training loss looks healthy.
- **LambdaLoss**: data is one row per query with a list of candidates and a parallel list of scores (`mine_hard_negatives(..., output_format="labeled-list")` builds it). Its training loss can be tiny (around 1e-4) with long lists; that is normal, watch the evaluation metric instead. If memory runs out: lower the loss's `mini_batch_size` first, then the batch size with gradient accumulation, and shorten the candidate list only as a last resort (that changes the experiment).
- A custom scoring head must write `features["scores"]`; a head class defined inside the training notebook may not load from another script, so prefer stock modules (`Dense`, `LayerNorm`).

## 3. Sparse encoder (SPLADE) losses

Always wrap the base loss in `SpladeLoss`, which adds the FLOPS regulariser that keeps vectors sparse:

```python
loss = SpladeLoss(
    model=model,
    loss=SparseMultipleNegativesRankingLoss(model=model),
    query_regularizer_weight=5e-5,      # queries should be sparser, so larger weight
    document_regularizer_weight=3e-5,
)
```

| You have | Use (inside `SpladeLoss`) |
|---|---|
| (anchor, positive) or triplets | `SparseMultipleNegativesRankingLoss` (set `NO_DUPLICATES`); `CachedSpladeLoss` for big batches |
| (text1, text2, score) | `SparseCoSENTLoss` (or `SparseAnglELoss`, `SparseCosineSimilarityLoss`) |
| (query, pos, neg, teacher score difference) | `SparseMarginMSELoss` |
| Listwise teacher scores | `SparseDistillKLDivLoss` |
| Explicit triplets | `SparseTripletLoss` |

- Typical weights 1e-5 to 1e-4: higher gives sparser vectors and lower recall. The trainer automatically ramps the weights up from 0 over the first third of training (starting at full strength makes the model output all zeros). On very short runs the ramp never finishes; train longer or raise the weights.
- The base must have a fill-mask (masked language model) head, such as `distilbert/distilbert-base-uncased`.

## 4. Multi-vector (ColBERT) losses, summary

- `MultiVectorMultipleNegativesRankingLoss` for pairs/triplets (first column is the query); `CachedMultiVectorMultipleNegativesRankingLoss` for big batches; `MultiVectorMarginMSELoss` and `MultiVectorDistillKLDivLoss` for distillation from a cross-encoder teacher.
- Keep `scale=1.0` for normal MaxSim scoring (MaxSim = for each query token take its best-matching document token, then add these up). With length-normalised MeanMaxSim, use roughly the average query length. Do not copy `scale=20.0` from the bi-encoder.
- For KL distillation start both temperatures at 1.0. XTR scoring is training-only; evaluation always uses MaxSim. Hard negatives matter a lot for these models.
- Evaluator: `MultiVectorNanoBEIREvaluator`, key `eval_NanoBEIR_mean_maxsim_ndcg@10`.

## 5. Evaluators and metric keys

The trainer picks the best checkpoint by `metric_for_best_model`, which must equal `"eval_" + evaluator.primary_metric`. Read `primary_metric` **after** running the evaluator once (the baseline run adds the name prefix). Keep `greater_is_better=True` for nDCG, MRR, accuracy and correlations.

| Model | Task | Evaluator | Key |
|---|---|---|---|
| Bi-encoder | English retrieval, fast default | `NanoBEIREvaluator(dataset_names=["msmarco", "nfcorpus", "nq"])` | `eval_NanoBEIR_mean_cosine_ndcg@10` |
| Bi-encoder | Retrieval on own data | `InformationRetrievalEvaluator(queries, corpus, relevant_docs, name=…)` | `eval_{name}_cosine_ndcg@10` |
| Bi-encoder | Similarity scores | `EmbeddingSimilarityEvaluator(…, name="sts-dev")` | `eval_sts-dev_spearman_cosine` |
| Bi-encoder | Pair classification / triplets | `BinaryClassificationEvaluator` / `TripletEvaluator` | accuracy-type keys |
| Cross-encoder | Rerank BM25 top 100, default | `CrossEncoderNanoBEIREvaluator` | `eval_NanoBEIR_R100_mean_ndcg@10` |
| Cross-encoder | Own candidates | `CrossEncoderRerankingEvaluator(samples, name=…)` | `eval_{name}_ndcg@10` |
| Cross-encoder | Pair classification | `CrossEncoderClassificationEvaluator` | average precision (binary) or macro F1 (multi-class) |
| Sparse | English retrieval | `SparseNanoBEIREvaluator` | `eval_NanoBEIR_mean_dot_ndcg@10` |

- NanoBEIR has 13 small English datasets: `msmarco`, `nq`, `fiqa2018`, `hotpotqa`, `nfcorpus`, `arguana`, `scidocs`, `climatefever`, `dbpedia`, `fever`, `quoraretrieval`, `scifact`, `touche2020`. Use a subset of 3 during training. For other languages, build an evaluator from your own held-out data.
- `InformationRetrievalEvaluator` takes `queries` (id → text), `corpus` (id → text) and `relevant_docs` (query id → set of document ids). It encodes the whole corpus each time, so avoid running it often on corpora over 100k documents.
- `CrossEncoderRerankingEvaluator` samples look like `{"query": …, "positive": [gold answers], "documents": [candidates]}`. `always_rerank_positives=True` (default) measures the reranker alone; `False` measures retriever plus reranker.
- Several evaluators can be combined with `SequentialEvaluator([...])`.
- Sparse evaluators also report `query_active_dims` and `corpus_active_dims` (non-zero entries per vector): healthy is about 30–50 per query and 150–250 per document.
- For Matryoshka models, make one evaluator per dimension with `truncate_dim=dim` and combine them; the first one drives checkpoint selection.

**Metrics in plain words**: nDCG@10 = how high the correct passages appear in the top 10 (1.0 = perfect order); MRR@10 = on average, 1 ÷ the position of the first correct result; Recall@k = share of correct passages found in the top k; Spearman correlation = how well the model's similarity order matches the human scores (1.0 = same order).

## 6. Hard-negative mining

`mine_hard_negatives` (in `sentence_transformers.util`) uses an existing retriever to find, for each question, passages that rank high but are not the answer.

```python
from sentence_transformers.util import mine_hard_negatives

mined = mine_hard_negatives(
    dataset=train_pairs,          # (anchor, positive) columns
    model=retriever,              # an existing SentenceTransformer
    num_negatives=5,
    range_min=10, range_max=100,  # skip the top 10 (often true answers), sample up to rank 100
    sampling_strategy="top",      # "top" = hardest; "random" = random within the range
    output_format="n-tuple",      # or "triplet", "labeled-pair", "labeled-list"
    use_faiss=False,              # True needs the faiss package; faster for big data
)
```

- Output formats: `"triplet"` (one row per negative), `"n-tuple"` (anchor, positive, negative_1 … negative_N; for MNRL), `"labeled-pair"` (anchor, text, label 1/0; for cross-encoder BCE), `"labeled-list"` (one row per query with lists; for listwise losses).
- Range: `range_min=0, range_max=100` is the general default; `range_min=10` is safer without a cross-encoder to filter false negatives; `range_max=1000` gives more variety but is slower.
- Filtering false negatives (passages that are actually correct): pass `cross_encoder=…` plus `max_score=0.9` (drop candidates scoring above 0.9) and either `relative_margin=0.05` or `absolute_margin=0.2` (usually not both).
- Leave `include_positives=False` for training data.
- Mining once and saving the result (`mined.save_to_disk(…)`, or to Google Drive) avoids repeating it after a disconnect.
