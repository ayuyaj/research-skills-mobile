# Notice

This skill is adapted from **PyMC Bayesian Modeling** (`pymc`) by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/pymc
Source path `skills/pymc` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.
Original license: Apache-2.0, declared in the skill's frontmatter ("Apache License, Version 2.0"); the repository's top-level LICENSE.md is MIT. The Apache-2.0 text is in LICENSE.txt.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `kdense-pymc` and rewritten for the Claude app with no installed tools: Claude explains, writes Colab code, and interprets output the student pastes back.
- The runnable templates `assets/linear_regression_template.py` and `assets/hierarchical_model_template.py` became Colab notebook cells (including the new-group prediction function).
- The helper `scripts/model_diagnostics.py` became an in-chat diagnostic checklist (at least 2 chains, R-hat 1.01, ESS 400, divergences, tree depth, BFMI 0.3, NaN treated as failure) and a short Colab function with the same rules; its plot-report generator was dropped.
- The helper `scripts/model_comparison.py` became written comparison rules (identical outcomes, Pareto-k good_k, stacking weights are not probabilities, mixture-based averaging).
- Added ArviZ 0.x / 1.x version switching, since the Colab environment may differ from the versions the original targeted.
- Five references condensed into two; install commands, local platform notes, API source links and the citation request for the skill library removed.
- Changes are made by the adapter and are distributed under the same Apache-2.0 license.
