# Notice

This skill is adapted from **CCF Literature Monitor** by mikubaka88 — https://github.com/mikubaka88/CCFA-Skills/tree/HEAD/ccf-literature-monitor
Source path `ccf-literature-monitor` at commit `1789695887b62e2a04226e26ff5e127ec6212625`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; web search is optional and pasted paper lists are the fallback.
- Merged `references/monitoring-workflow.md` and `references/report-template.md` into SKILL.md.
- Removed project-state file (`ccfa.yaml`), work-folder persistence, shared `ccf-common`/`ccf-humanization` preflight, handoff modes and `agents/openai.yaml`.
- Handoffs to sibling CCF skills replaced by a "Next steps to consider" section; monitoring history kept by pasting the previous report.
- Added plain-language explanations (CCF ranking, arXiv categories) and one-question-at-a-time intake for secondary school students.
