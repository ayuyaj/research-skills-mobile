# Notice

This skill is adapted from **Complex Survey Analysis (Python)** (the `svy` skill of DAAF, the Data Analyst Augmentation Framework) by DAAF-Contribution-Community — https://github.com/DAAF-Contribution-Community/daaf/tree/HEAD/.claude/skills/svy
Source path `.claude/skills/svy` at commit `99ac264e893419a8ea8202bd1c70fa3b456d44b0`.
Original license: LGPL-3.0-or-later (repository files `COPYING.LESSER` and `LICENSE`; full texts of the LGPL v3 and the GPL v3 it incorporates are in LICENSE.txt). DAAF is authored by Brian Heseung Kim and contributors.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `daaf-svy` and rewritten for the Claude app with no installed tools: Claude plans, writes code for Google Colab or another Python environment, reviews code and interprets pasted output, instead of executing scripts.
- Removed DAAF framework instructions: file-first script execution, script paths, smoke-test and cross-validation evidence paths, related-skill routing, revision scripts and Dockerfile pins.
- The inline audit trail comments (INTENT / REASONING / ASSUMES) are kept as a recommended commenting style.
- The three reference files were condensed into two (design and weights; estimation and regression). API signatures, result schemas, pitfalls, verification caveats, the federal survey table and the survey-vs-WLS comparison are kept.
- Added a pitfall checklist, a step-by-step method, plain-language explanations of survey terms for secondary school students, and output templates.
- This adapted skill is distributed under the same license as the original.
