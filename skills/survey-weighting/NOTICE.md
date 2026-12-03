# Notice

This skill is adapted from **Survey Weighting** by questionpunk — https://github.com/questionpunk/research-skills/tree/HEAD/skills/survey-weighting
Source path `skills/survey-weighting` at commit `668a5d0755adac02ef01c31d306c47b6d3d08f8f`.
Original license: MIT, declared in the skill's frontmatter and its LICENSE.txt (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools. The original says to run its bundled script rather than compute weights in the conversation; here the script's logic (input checks and refusals, raking, cell weighting, trimming with re-raking, Kish diagnostics, Wilson intervals on the effective n, warnings) is a step-by-step in-chat procedure on a table of cell counts.
- Added a short pandas implementation of the same rules for Google Colab (references/colab-code.md), written for this adaptation; it is not the original script.
- `references/sources.md` and the fixture notes condensed into references/method.md, including the hand-checked worked examples; added a new 2 × 2 raking walk-through.
- Kept the output report, common mistakes and pre-answer checks.
- Dropped the command-line options, file-format handling, the survey-platform connection, and hand-offs to companion skills.
- Plain-language explanations for secondary school students.
