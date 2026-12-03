# Notice

This skill is adapted from **Power Analysis** by pedrohcgs — https://github.com/pedrohcgs/claude-code-my-workflow/tree/HEAD/.claude/skills/power-analysis
Source path `.claude/skills/power-analysis` at commit `fe7077463c06e6d1572bb6c13d1b00525a4ff28e`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `pedrohcgs-power-analysis` and rewritten for the Claude app with no installed tools.
- Slash-command flags (`--mode`, `--design`, `--input`) replaced by questions asked in the chat, one at a time.
- Writing scripts, result files and PNG power curves to project folders replaced by in-chat tables, optional use of a code tool, and copy-ready R/Python/Stata scripts for a browser notebook.
- Reuse of the separate simulation-study harness replaced by a self-contained simulation template that keeps its rules (seeded DGP, real estimator, size check, Monte Carlo SE).
- Added `references/formulas.md` with formulas, z and normal tables, and worked examples so the calculation can be done by hand.
- Cross-references to other skills in the original workflow removed; plain-language definitions added for secondary school students.
