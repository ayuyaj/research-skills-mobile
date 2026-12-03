# Notice

This skill is adapted from **Data Leakage Audit** by isshikiayane — https://github.com/isshikiayane/research-workflow-skills/tree/HEAD/data-leakage-audit
Source path `data-leakage-audit` at commit `3d3cd18a97c49816adc35002f0f3aa41469a103d`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the pipeline, split lists and code are pasted or attached.
- The script `scripts/check_split_overlap.py` (exact ID, group and rounded-coordinate overlap across train/validation/test CSVs) replaced by the same check carried out in the chat, plus an equivalent read-only pandas snippet for Google Colab.
- Added plain-language explanations of data leakage and related terms for secondary school students, and a rule against invented counts.
- Removed the `agents/openai.yaml` interface file and the `$data-leakage-audit` invocation example.
