# Notice

This skill is adapted from **NVIDIA TAO Finetune Hugging Face Model** (`tao-finetune-huggingface-model`) by NVIDIA — https://github.com/NVIDIA/skills/tree/HEAD/skills/tao-finetune-huggingface-model
Source path `skills/tao-finetune-huggingface-model` at commit `64080b8393eae955fd5deba57e37f2d5f18b33c7`.
Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
Original license: Apache-2.0, declared in the skill's frontmatter, the skill card and each reference file's header (full text in LICENSE.txt, copied from the repository's LICENSE-APACHE). The repository README describes a dual licence (CC-BY-4.0 for documentation/skills, Apache-2.0 for source code); this adaptation follows the skill's own Apache-2.0 declaration.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
This is a modified version of the original, as required by section 4(b) of the Apache License 2.0.
- Retitled "Hugging Face Fine-Tuning Planner" and rewritten for the Claude app with no installed tools. Training moves to a Google Colab notebook the student runs; Claude plans, writes the notebook and interprets pasted output.
- Removed: the dedicated-model routing gate (`resolve_tao_model.py`), the `tao-setup` and platform skills, Docker probe containers, NGC image selection, `docker build`/`docker run` catalogues, GPU-host setup scripts, credential presence checks, generated unit tests (`testing.md`), PDF/HTML reports (`reporting.md`), PROGRESS.md tracking, deliverables/README/run.sh templates, the emitted rerun skill (`pipeline-skill-template.md`), the NVIDIA copyright-header requirement for generated scripts, `evals/`, `BENCHMARK.md`, `eval.config`, the security baseline and the signature file.
- Kept and condensed into `references/finetune-reference.md`: core rules, the research priority ladder, task detection and rejection criteria, dataset column requirements, hardware sizing, the error playbook, the compatibility-workarounds registry (rewritten as a checklist), dataset recommendations and expected baselines.
- `references/colab-notebook.md` is new: an image-classification notebook following the original's CV scaffold and smoke-test, baseline, evaluation and inference steps, adapted to Colab (fp16 on GPUs without bf16, no extra packages), plus notes for other tasks and a run record that replaces the emitted rerun skill.
- Added plain-language explanations for secondary school students and a rule never to share access tokens in the chat.
