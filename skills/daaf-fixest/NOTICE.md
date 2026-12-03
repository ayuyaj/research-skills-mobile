# Notice

This skill is adapted from **Fixest** (the `fixest` skill of DAAF, the Data Analyst Augmentation Framework) by DAAF-Contribution-Community — https://github.com/DAAF-Contribution-Community/daaf/tree/HEAD/.claude/skills/fixest
Source path `.claude/skills/fixest` at commit `99ac264e893419a8ea8202bd1c70fa3b456d44b0`.
Original license: LGPL-3.0-or-later (repository files `COPYING.LESSER` and `LICENSE`; full texts of the LGPL v3 and the GPL v3 it incorporates are in LICENSE.txt). DAAF is authored by Brian Heseung Kim and contributors.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `daaf-fixest` and rewritten for the Claude app with no installed tools: Claude plans, writes R code for Google Colab's R runtime, posit.cloud or another R session, reviews code and interprets pasted output, instead of executing scripts.
- Removed DAAF framework instructions: file-first script execution, pipeline folders and figure naming conventions, container package notes, related-skill routing, documentation links.
- The inline audit trail comments (INTENT / REASONING / ASSUMES) are kept as a recommended commenting style.
- The eight reference files were condensed into three (syntax, fixed effects and SEs; IV and DiD; other models and reporting). The gotchas became a table in SKILL.md. Version notes, argument-name corrections, Stock-Yogo values, cluster-level guidance, pyfixest and Stata comparisons are kept.
- Added a step-by-step method, plain-language explanations of econometric terms for secondary school students, interpretation guardrails and output templates.
- This adapted skill is distributed under the same license as the original.
