# Notice

This skill is adapted from **Skill Deslop** by stephenturner — https://github.com/stephenturner/skill-deslop
Source path (repository root) at commit `a906154bef375d9d49ed2ad7da13b2db16f0d3d2`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The upstream skill credits two sources it synthesized: the AI writing tropes catalog at tropes.fyi by Ossama Hassanein (adapted in its `references/tropes.md`), and stop-slop by Hardik Pandya (https://github.com/hardikpandya/stop-slop), from which its phrase lists, structural patterns, examples, scoring rubric and quick checks draw.

## Changes
- Renamed to `skill-deslop` and rewritten for the Claude app on a phone; no installation steps.
- Added a step-by-step workflow and a fixed output format (revised text, change table, before/after score, items needing the student's input).
- Added a guardrail: never invent numbers, names, studies or citations when making text "specific"; use placeholders and ask the student.
- Noted that passive voice is a normal convention in methods sections.
- Merged `phrases.md`, `structures.md` and `tropes.md` into one condensed `references/patterns.md`, removing duplicates and the upstream author's asides.
- Condensed `examples.md`; where an "after" version introduced facts not in the "before", replaced them with placeholders or flagged that they must come from the writer.
- Dropped README installation instructions.
