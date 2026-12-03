# Notice

This skill is adapted from **Network Meta-Analysis Pipeline (nma-research)** by xinglongMedical — https://github.com/xinglongMedical/nma-research-skill
Source path: repository root, at commit `92346e06061d653f95ccbf7b78e2d9ef4b4c3ca0`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Translated from Chinese to English (SKILL.md, references and templates).
- Rewritten for the Claude app with no installed tools. Python scripts replaced: automatic database searching (`m1_search.py`, `adapters.py`) by search strings the student runs in a browser; full-text fetching (`ft_fetch.py`) by an open-access-first checklist; contract validation (`validate_contracts.py`) by in-chat validation checklists; κ calculator (`kappa.py`) by a worked formula; audit log (`audit_log.py`) and status report (`status_report.py`) by markdown logs and a progress check.
- The R scripts (`00`–`06`, `nmalib.R`) condensed into one script for a browser-based R environment (Colab or Posit Cloud), with an output-reading guide; the ranking direction setting was unified into one `LOWER_BETTER` switch; the funnel-plot Egger test uses the `funnel()` legend.
- Dual-model AI screening replaced by AI + an independent human rater; browser automation for subscription databases, Quarto rendering and renv locking dropped.
- References condensed into five files (gates and feasibility; search, screening and extraction; RoB, transitivity and GRADE; R analysis; manuscript and submission); validation reports, changelog, README, setup guide and the Quarto manuscript template dropped (key lessons kept as notes).
- Added plain-language explanations for secondary school students and a recommendation to work with a supervisor.
