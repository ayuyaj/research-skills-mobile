# Notice

This skill is adapted from **PaperOrchestra: Outline Agent** by Ar9av — https://github.com/Ar9av/PaperOrchestra/tree/HEAD/skills/outline-agent
Source path `skills/outline-agent` at commit `bd37acd31b96be75df0ac93f97070aa80c354c2c`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The method and the outline schema follow Song et al., "PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing", arXiv:2604.05018, 2026 (App. F.1). Please cite the paper when using this method.

## Changes
- Renamed to `paperorchestra-outline-agent` and rewritten for the Claude app with no installed tools.
- Inputs (idea, experiment log, template, guidelines) are pasted, attached or photographed instead of read from a workspace folder; a default section list is offered when there is no template.
- `scripts/validate_outline.py` and `references/outline_schema.json` replaced by an in-chat error and warning checklist and a markdown schema table.
- The verbatim Outline Agent prompt (`references/prompt.md`) and `allowed-values.md` folded into the SKILL.md steps rather than reproduced word for word; the paper's example output replaced by an original school-experiment example in `references/outline-schema.md`.
- Output given as a fenced JSON block plus the §1 research brief in the chat, instead of files on disk.
- Added plain-language explanations (JSON, baselines, ablations, SOTA, cutoff date) and a school-project example for secondary school students.
- Dropped pipeline orchestration, the anti-leakage prompt reference, and file-path instructions.
