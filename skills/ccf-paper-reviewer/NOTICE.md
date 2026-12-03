# Notice

This skill is adapted from **CCF Paper Reviewer** by mikubaka88 — https://github.com/mikubaka88/CCFA-Skills/tree/HEAD/ccf-paper-reviewer
Source path `ccf-paper-reviewer` at commit `1789695887b62e2a04226e26ff5e127ec6212625`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; related-work search uses web search only if it is on, otherwise pasted sources.
- Scripts `validate_version_comparison.py` (report structure, scorecard and progress arithmetic checks) and `prepare_expert_review.py` replaced by in-chat checklists; the optional independent "GPT-6 expert" pass was dropped.
- Removed project-folder persistence, shared `ccf-common`/`ccf-humanization` preflight, handoff modes, source registry and `agents/openai.yaml`; sibling-skill handoffs become notes to the student.
- References condensed and merged: `fixed-output-format.md` → `references/output-sections.md`; `calibration-and-rank.md` and `writing-review-rubric.md` → `references/rubrics.md`; `review-workflow.md`, `universal-review-rubric.md`, `reviewer-panel.md`, `desk-checks.md` folded into SKILL.md; `writing-review/*` → `references/writing-review.md`; `venue-review-styles.md` → a table in `references/venue-styles.md` (year-specific venue notes generalised); `version-comparison.md` condensed.
- Bilingual Chinese/English section headings reduced to English.
- Added plain-language explanations for secondary school students.
