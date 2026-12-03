# Notice

This skill is adapted from **TRL Training** by huggingface — https://github.com/huggingface/skills/tree/HEAD/skills/trl-training
Source path `skills/trl-training` at commit `b76dfd959d2b2efdd4ccd385df702a962b659cf2`.
Original license: Apache-2.0, declared in the skill's frontmatter and in the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: Claude plans, writes code for Google Colab or another GPU machine, and reads pasted logs, instead of running training.
- Kept the trainer/dataset table, SFT and GRPO code patterns, config fields, reward-function rules, generation-batch divisibility rule, vLLM options and CLI usage.
- Added a dataset-format checklist, a worked batch-arithmetic example, notes for free Colab GPUs, and a common-problems table.
- Plain-language explanations of SFT, DPO, GRPO, LoRA and chat templates for secondary school students.
- Removed documentation links and author metadata.
- Modified from the original by the adapter, as required by section 4(b) of the Apache License 2.0.
