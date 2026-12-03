# Notice

This skill is adapted from **PaperFit: Overflow Repair** by openraiser — https://github.com/openraiser/paperfit/tree/HEAD/skills/overflow-repair
Source path `skills/overflow-repair` at commit `dc6b8cf03ed6dafd246b6788355703add8c2e1bb`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Translated from Chinese and renamed to `paperfit-overflow-repair`; rewritten for the Claude app with no installed tools.
- Removed the multi-agent routing (code-surgeon, orchestrator, semantic-polish, gatekeeper agents), `--apply` / `--max-rounds` write-back gates and automatic recompiling; the student compiles (e.g. in Overleaf) and pastes the log lines or page images.
- Kept the D1/D2/D3 defect types, the least-invasive-first strategy order, the LaTeX examples, verification steps and cautions.
- Replaced the JSON result object with a markdown change report table, and added short explanations of LaTeX terms for secondary school students.
