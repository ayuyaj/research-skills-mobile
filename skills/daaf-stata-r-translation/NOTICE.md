# Notice

This skill is adapted from **Stata-to-R Translation** (the `stata-r-translation` skill of DAAF, the Data Analyst Augmentation Framework) by DAAF-Contribution-Community — https://github.com/DAAF-Contribution-Community/daaf/tree/HEAD/.claude/skills/stata-r-translation
Source path `.claude/skills/stata-r-translation` at commit `99ac264e893419a8ea8202bd1c70fa3b456d44b0`.
Original license: LGPL-3.0-or-later (repository files `COPYING.LESSER` and `LICENSE`; full texts of the LGPL v3 and the GPL v3 it incorporates are in LICENSE.txt). DAAF is authored by Brian Heseung Kim and contributors.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `daaf-stata-r-translation` and rewritten for the Claude app with no installed tools: Claude translates, explains and checks code; the student runs R in Google Colab's R runtime, posit.cloud or elsewhere.
- Removed DAAF framework material: agent annotation triggers and consumer agents, the framework's script execution and folder conventions, parquet-only rule, pre-installed package lists and blocked-install notes, related-skill routing.
- The `# Stata:` annotation format and rules are kept, now applied when the student asks.
- The ten reference files were condensed into two: command mappings (data management, strings, dates, labels, regression, SEs, post-estimation, tables, causal methods, surveys) and paradigm/workflow (concepts, macros, panels, program flow, graphs, spatial, ML). The gotchas, false friends and error-message table moved into SKILL.md. The external-resources catalogue was reduced to a short list of named books and package documentation without links.
- Small additions: data loading via `haven::read_dta()`, notes on NA handling in `drop if` and `case_when`, `lag()` with panel gaps, `haven::as_factor()`, `relationship =` in joins, and lowercase `"hc2"`/`"hc3"` for fixest.
- Added a step-by-step method and plain-language guidance for secondary school students, and output templates.
- This adapted skill is distributed under the same license as the original.
