# Notice

This skill is adapted from **CCF Paper Writer** by mikubaka88 — https://github.com/mikubaka88/CCFA-Skills/tree/HEAD/ccf-paper-writer
Source path `ccf-paper-writer` at commit `1789695887b62e2a04226e26ff5e127ec6212625`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; works on pasted or attached text instead of project files.
- Scripts `check_prose_quality.py` (phrase, punctuation and defensive-pattern checks) turned into the scan list in `references/prose-checklist.md`; `manuscript_patch.py`, `writing_context.py`, `writing_runtime.py`, `writing_review_cache.py`, `convert_pdf_to_card.py` and their tests dropped (file patching and caching are not needed in a chat).
- LaTeX compilation removed; the student compiles in a browser editor and pastes errors back.
- The bundled exemplar library (paper cards, full-text paper copies and PDFs) and the 90+ per-venue guides were not carried over; venue advice is summarised by family, and style learning uses papers the student supplies.
- References condensed and merged: `materials-to-manuscript.md`, `output-style-policy.md`, `citation-workflow.md`, `review-driven-revision.md` folded into SKILL.md; `storyline-blueprint.md`, `section-modules.md`, `research-writing-patterns.md`, `exemplar-style-analysis.md` → `references/section-guide.md`; `prose-quality-guardrails.md` and `writing-checklists.md` → `references/prose-checklist.md`; `compression-rules.md` and `length-budget-policy.md` → `references/compression-and-length.md`; `venue-adapters.md`, `ccf-a-venue-map.md` and `table-style-guide.md` → `references/venues-and-tables.md`.
- Removed shared `ccf-common`/`ccf-humanization` preflight, handoff modes, saved preferences (`reference_style_search`, `results_pending_draft` became an explicit student request), custom-format files, figure-generation routing and `agents/openai.yaml`; sibling-skill handoffs become notes to the student.
- Added plain-language explanations for secondary school students.
