# Notice

This skill is adapted from **Hugging Face Vision Trainer** by huggingface — https://github.com/huggingface/skills/tree/HEAD/skills/huggingface-vision-trainer
Source path `skills/huggingface-vision-trainer` at commit `b76dfd959d2b2efdd4ccd385df702a962b659cf2`.
Original license: Apache-2.0, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `hf-vision-trainer` and rewritten for the Claude app with no installed tools: Claude plans, writes code for Google Colab (or a job the student submits), and reads pasted logs instead of submitting Hugging Face Jobs.
- `scripts/dataset_inspector.py` turned into a dataset-format checklist (columns per task, box-format detection, box sanitisation, prompt checks, mapping code).
- `scripts/estimate_cost.py` turned into a worked formula with its calibration constants, hardware multipliers, prices and model sizes, plus a worked example.
- `scripts/image_classification_training.py`, `object_detection_training.py` and `sam_segmentation_training.py` condensed into single-cell Colab scripts in references/colab-code.md (same transforms, augmentations, sanitisation, metrics and DiceCE loss; command-line parsing, Trackio and job-specific token handling removed).
- `references/reliability_principles.md` summarised; the notebook, timm, SAM2 and Hub-saving references condensed into the steps, settings and troubleshooting table.
- Removed Jobs submission APIs, tool-call syntax, plan/pricing links and documentation links. Plain-language explanations for secondary school students.
- Modified from the original by the adapter, as required by section 4(b) of the Apache License 2.0.
