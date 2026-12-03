# Notice

This skill is adapted from **Train Sentence Transformers** by huggingface — https://github.com/huggingface/skills/tree/HEAD/skills/train-sentence-transformers
Source path `skills/train-sentence-transformers` at commit `b76dfd959d2b2efdd4ccd385df702a962b659cf2`.
Original license: Apache-2.0, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: Claude plans, checks pasted dataset rows, writes code for Google Colab and reads pasted logs, instead of running training or submitting Hugging Face Jobs.
- The router SKILL.md and 16 reference files condensed into SKILL.md plus three references: losses and evaluators (with hard-negative mining), base models/settings/troubleshooting, and Colab code.
- Kept the model-type table and tiebreakers, column rules, loss-to-data tables, evaluator metric keys, precision and sampler rules, cross-encoder Identity-activation and pos_weight rules, SPLADE regulariser settings and sparsity targets, multi-vector scale rule, baseline-then-VERDICT contract, smoke test and early stopping.
- The bi-encoder and cross-encoder production templates adapted for Colab: fp16 on T4 GPUs, no Trackio, optional Hub upload, smaller default data sizes, fallback imports for older releases, a held-out-rows evaluator option. The sparse template is given as changes to the bi-encoder one.
- Dropped: Hugging Face Jobs execution guide and pricing, command-line model and dataset discovery, Trackio, multi-GPU/FSDP/DeepSpeed details, hyperparameter search, the multi-vector, distillation, multilingual, multi-dataset and static-embedding templates (summarised only), and documentation links.
- Plain-language explanations of embeddings, losses, negatives and metrics for secondary school students.
- Modified from the original by the adapter, as required by section 4(b) of the Apache License 2.0.
