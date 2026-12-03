# Notice

This skill is adapted from **ML Experiment Results Analysis** by OpenLAIR — https://github.com/OpenLAIR/dr-claw/tree/HEAD/skills/inno-experiment-analysis
Source path `skills/inno-experiment-analysis` at commit `37493cd93b12fbf34bed68c6c6402b6e19aaf6d2`.
Original license: AGPL-3.0 for Dr. Claw contributors' additions, as explained in the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `drclaw-experiment-analysis` and rewritten for the Claude app with no installed tools.
- The four reference guides (statistical methods, common pitfalls, Results writing, visualisation), written mostly in Chinese, were translated and condensed into two English references; the examples and USAGE guide (also in Chinese) were folded into the output template.
- Added hand-calculation formulas, a t critical-value table, small-sample limits of rank tests and a consistency check for reported statistics, so the skill works without a code tool.
- File loading (CSV, JSON, TensorBoard, pickle), the `/analyze-results` command and agent pipeline, and direct PDF figure output removed; figures become specifications plus matplotlib code for Google Colab.
- Added a never-fabricate rule and plain-language explanations for secondary school students; removed links to external checklists.
- This adapted skill is distributed under the same license as the original.
