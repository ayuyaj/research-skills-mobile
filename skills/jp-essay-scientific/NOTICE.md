# Notice

This skill is adapted from **JP Essay Scientific** by lucasbabur — https://github.com/lucasbabur/jp-essay/tree/HEAD/scientific
Source path `scientific` at commit `8bd308579621cf814ad490e9c0e77e05f4c9558d`.
Original license: MIT, from the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The upstream skill follows Jordan B. Peterson's essay-writing guide, adapted for AI models. The upstream project states it is independent and not affiliated with or endorsed by Jordan B. Peterson; neither is this adaptation.

## Changes
- Retitled "Cited Scientific Essay Writer" and rewritten for the Claude app with no installed tools.
- The upstream scientific skill only lists changes to the base `jp-essay` skill; the nine steps and the gates were reconstructed from the repository README (same repository, same MIT license) and merged with the scientific changes into one self-contained skill.
- The `check.py` gate script replaced by in-chat gate checklists in `references/gates.md`; the essay folder of files replaced by labelled blocks in the chat (optional downloads).
- Sub-agents (research, critic, cold reader, editor, fact-checker) replaced by Claude switching roles, with the student or a friend preferred as the cold reader.
- Added a coach mode in which the student writes the drafts, and research from student-supplied sources when web search is off.
- Example words for the "AI vocabulary" and "filler" tells added for clarity; removed install, website, tracking and promotion material.
