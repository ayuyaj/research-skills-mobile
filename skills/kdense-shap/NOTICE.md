# Notice

This skill is adapted from **shap** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/shap

Source path `skills/shap` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Rewrote for a secondary school student using the Claude app on a phone: added plain-language explanations, a worked two-feature Shapley example, a "What to give me" section and guidance for reading screenshots of SHAP plots.
- Replaced the local install instructions (uv, virtual environment) with Google Colab instructions and a version table.
- Turned the `tabular_report.py` script into a Colab cell with the same model, class selection, explicit background size, finite-value and additivity checks, importance tables, plots and metadata record (files are shown in the notebook instead of written to a folder).
- Merged the eight reference files into three: explainers and maskers; interpretation, theory and workflows; Colab code, version migration and troubleshooting. Production service, monitoring, GPU and deep-learning material was condensed.
- Kept the operating rules, explainer table, additivity tolerances, multi-output rules, reporting minimum, troubleshooting order and all non-causal, non-fairness and non-recourse caveats.
