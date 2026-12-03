# Notice

This skill is adapted from **Complex Survey Analysis (R)** (the `survey-r` skill of DAAF, the Data Analyst Augmentation Framework) by DAAF-Contribution-Community — https://github.com/DAAF-Contribution-Community/daaf/tree/HEAD/.claude/skills/survey-r
Source path `.claude/skills/survey-r` at commit `99ac264e893419a8ea8202bd1c70fa3b456d44b0`.
Original license: LGPL-3.0-or-later (repository files `COPYING.LESSER` and `LICENSE`; full texts of the LGPL v3 and the GPL v3 it incorporates are in LICENSE.txt). DAAF is authored by Brian Heseung Kim and contributors.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `daaf-survey-r` and rewritten for the Claude app with no installed tools: Claude plans, writes R code for Google Colab's R runtime, posit.cloud or another R session, reviews code and interprets pasted output, instead of executing scripts.
- Removed DAAF framework instructions: file-first script execution, script paths, related-skill routing and environment notes; data loading changed from parquet files in the framework's folders to an uploaded CSV.
- The inline audit trail comments (INTENT / REASONING / ASSUMES) are kept as a recommended commenting style.
- The six reference files were condensed: the gotchas became a checklist in SKILL.md; quickstart and replication merged into a design reference; estimation, domains and regression merged into one reference. Federal survey tables, replicate-weight types, lonely-PSU options, degrees-of-freedom rules and the svyglm-vs-WLS comparison are kept.
- Small code fixes: the predicted-means example reads results with `coef()`/`SE()`, and the cluster-robust example names its packages and model explicitly.
- Added a step-by-step method, plain-language explanations of survey terms for secondary school students, and output templates.
- This adapted skill is distributed under the same license as the original.
