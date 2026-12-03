# Notice

This skill is adapted from **Hypothesis Generation** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/hypothesis-generation
Source path `skills/hypothesis-generation` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE.md (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools, in plain language for secondary school students.
- The seven bundled command-line tools (`validate_hypothesis_schema.py`, `check_operationalization.py`, `validate_prediction_matrix.py`, `lint_causal_claims.py`, `check_falsification_controls.py`, `audit_evidence_ledger.py`, `generate_preregistration_scaffold.py`) are replaced by in-chat checklists that keep their allowed values, cross-link rules, error and warning conditions and the causal and associational word lists.
- JSON and CSV templates (hypothesis record, operationalization, falsification controls, prediction/rival matrix, evidence ledger, search boundary) are turned into markdown tables; the preregistration template became a section list.
- Ten references condensed into three; the dated source ledger and the security-validation record for the scripts were dropped; US-specific policy detail (IRB, IACUC, NIH, July 2026 policy notes) was generalized to school and ethics-committee approval routes.
- Added how to supply sources on a phone (web search if available, otherwise pasting from Google Scholar).
- Removed install notes, CLI usage and the citation request for the skill library.
