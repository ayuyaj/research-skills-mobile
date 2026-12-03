# Notice

This skill is adapted from **Replication Package** by pedrohcgs — https://github.com/pedrohcgs/claude-code-my-workflow/tree/HEAD/.claude/skills/replication-package
Source path `.claude/skills/replication-package` at commit `fe7077463c06e6d1572bb6c13d1b00525a4ff28e`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `pedrohcgs-replication-package` and rewritten for the Claude app with no installed tools.
- Scanning the repository, writing the package tree to disk and the exit codes replaced by in-chat steps: the student pastes file lists, code and outputs; README, manifest, map and checklist are returned as markdown.
- The repository's data-inventory script (not part of the skill folder) replaced by an in-chat personal-data check on column names and a short script template for the student to run where the data live.
- The separate reproducibility-audit and environment-capture skills replaced by in-chat comparison of re-run outputs and per-language capture instructions.
- Added `references/templates.md` (README, restricted-data note, inventory script, master scripts).
- Cross-references to other skills and rule files removed; plain-language definitions added.
