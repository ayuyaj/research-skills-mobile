# Notice

This skill is adapted from **PaperOrchestra: Agent Research Aggregator** by Ar9av — https://github.com/Ar9av/PaperOrchestra/tree/HEAD/skills/agent-research-aggregator
Source path `skills/agent-research-aggregator` at commit `bd37acd31b96be75df0ac93f97070aa80c354c2c`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

It prepares inputs for the method of Song et al., "PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing", arXiv:2604.05018, 2026.

## Changes
- Renamed to `paperorchestra-research-aggregator` and rewritten for the Claude app with no installed tools.
- Automatic scanning of AI coding-agent cache folders (`discover_logs.py`, `log-formats.md`) replaced by the student pasting, attaching or photographing their material; the file-priority ranking and skip rules kept as guidance.
- `extract_experiments.py` (batching and validation) and its test replaced by in-chat batching guidance and an error and warning checklist with the same rules, including "summary evidence must be low confidence".
- `format_po_inputs.py` replaced by markdown templates for the idea summary, experiment log and audit report, keeping the original's placeholders and confidence notes.
- Extraction and synthesis prompts condensed into `references/extraction-and-synthesis.md`.
- Conflicting numbers without timestamps: instead of taking the higher value, both values are shown, flagged, and the student decides.
- Workspace file paths and pipeline hand-off commands replaced by chat output; added plain-language explanations for secondary school students.
