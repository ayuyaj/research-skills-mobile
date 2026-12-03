# Notice

This skill is adapted from **Meta-Analysis & Systematic Review** by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/meta-analysis
Source path `skills/meta-analysis` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `medsci-meta-analysis` and rewritten for the Claude app with no installed tools; aimed at secondary school students, with technical terms explained.
- Bundled Python and shell checkers (screening reconciliation, pool-lock consistency, exclusion-code validity, PRISMA five-way consistency, DTA 2x2 QC, cohort overlap, ratio-CI symmetry, extraction suggestions, consensus-log initialiser, tag clean-up gate, AI pre-screening template) replaced by in-chat checklists and formulas applied to pasted tables.
- R code kept as templates the student runs in a browser (e.g. Google Colab with the R runtime) or that a code tool runs if available; added a bivariate GLMM, robvis and subgroup snippets.
- Project-folder paths, file outputs, slash-command hand-offs to other skills, test fixtures and challenge cards removed.
- References condensed and merged into six files: protocol and search, screening and pool checks, extraction checks, synthesis R code, risk-of-bias tools, certainty and write-up. The FINAL_POOL_LOCK YAML template and extraction form v2 became markdown tables.
- Dropped: co-author email circulation mechanics, journal-folder build script and drift control, Zenodo release operations, ICMJE COI form generation, submission-portal tips. Their integrity rules (single source of truth, no stale numbers, honest correction) are kept.
- Added guidance for unregistered student reviews and for using web search only when available.
