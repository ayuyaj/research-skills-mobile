# Notice

This skill is adapted from **CCF Experiment Designer** by mikubaka88 — https://github.com/mikubaka88/CCFA-Skills/tree/HEAD/ccf-experiment-designer
Source path `ccf-experiment-designer` at commit `1789695887b62e2a04226e26ff5e127ec6212625`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; experiments run elsewhere and results are pasted back.
- Removed shared work-folder, `ccf-common`/`ccf-humanization` preflight, handoff modes, smoke-test scoping and `agents/openai.yaml`.
- Delegation to sibling skills (research engineer, visual composer, literature searcher, reviewer, integrity auditor, pipeline orchestrator) replaced by in-chat checks or flags for the student.
- `references/evidence-design.md` condensed (venue-family list turned into a table; autonomous-research protocol shortened to a run-specification table); `references/result-templates.md` kept, with a LaTeX table skeleton added.
- Added plain-language explanations (CCF, baseline, ablation, leakage) for secondary school students.
