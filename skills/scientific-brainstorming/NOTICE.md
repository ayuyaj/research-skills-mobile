# Notice

This skill is adapted from **Scientific Brainstorming** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/scientific-brainstorming
Source path `skills/scientific-brainstorming` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE.md (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools, for secondary school students working alone or in a project group.
- The optional command-line tools `session_scaffold.py`, `validate_register.py` and `evaluate_matrix.py` are replaced by a markdown session register, an in-chat register checklist (same allowed values, link and provenance rules), and the weighted-matrix formula with score ranges and one-at-a-time weight sensitivity done by hand or with an optional code tool, plus a worked example.
- JSON record templates turned into markdown tables.
- References condensed into three files; the dated bibliography (`sources.md`) was reduced to a short evidence-basis paragraph; US and NIH policy detail shortened to general safety and ethics gates that point to the teacher or school.
- Claude's own role adjusted: humans generate first, Claude's ideas are labelled AI-assisted, and Claude never picks the winner.
- Removed install notes, CLI usage and the citation request for the skill library.
