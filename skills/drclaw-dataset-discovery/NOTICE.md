# Notice

This skill is adapted from **Dataset Discovery** by OpenLAIR — https://github.com/OpenLAIR/dr-claw/tree/HEAD/skills/dataset-discovery
Source path `skills/dataset-discovery` at commit `37493cd93b12fbf34bed68c6c6402b6e19aaf6d2`.
Original license: AGPL-3.0 for Dr. Claw contributors' additions, as explained in the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `drclaw-dataset-discovery` and rewritten for the Claude app with no installed tools.
- The `search_ml_datasets.py` script (search, detail and pull subcommands) is replaced by in-chat phases: optional web search or browser links the student opens, then the script's exact de-duplication aliases and 0–100 ranking rubric applied by Claude and shown to the student.
- Hugging Face MCP search, the `gh` CLI, workspace files (JSON, README, JSONL) and full downloads removed; previews come from the dataset viewer or a Google Colab snippet.
- Added licence and data-card checks, a never-fabricate rule, and plain-language explanations for secondary school students.
- This adapted skill is distributed under the same license as the original.
