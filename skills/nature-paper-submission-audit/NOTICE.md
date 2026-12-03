# Notice

This skill is adapted from **Nature Paper Skills: Submission Audit** by boom5426 — https://github.com/boom5426/nature-paper-skills/tree/HEAD/skills/core/submission-audit
Source path `skills/core/submission-audit` at commit `c5cfe029b0453f687e5d81a92c4c36fe720118d0`.
Original license: MIT, from the repository LICENSE (full text in LICENSE.txt). The repository states that original content is MIT and that only components carrying Apache-2.0 material also ship that license; this skill folder carries no Apache-2.0 notice.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `nature-paper-submission-audit` and rewritten for the Claude app with no installed tools.
- The script `check_figure_refs.py` replaced by an in-chat "figure reference inventory" procedure that keeps its parsing rules (reference kinds, panel and figure ranges, article "a" and quantity exclusions, unparsable-range warnings) and adds the cross-check against figures and legends.
- References to companion skills in the original collection (posture, statistics and layout passes) folded in as short inline checks; installer and file-path instructions removed.
- Added a school, university or competition venue profile, an "Unchecked" section, a full report template, and the rule to check venue guidelines with web search if available or ask the student to paste them.
