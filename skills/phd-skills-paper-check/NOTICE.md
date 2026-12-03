# Notice

This skill is adapted from **PhD Skills: Paper Check** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/paper-check
Source path `plugin/skills/paper-check` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-paper-check` and rewritten for the Claude app with no installed tools: the student attaches or pastes the paper, `.bib`, results and code instead of Claude globbing the project folder.
- Citation checks: the paper-search CLI was removed; DBLP/Crossref lookups and reading cited papers use web search only if available, otherwise the student pastes the records. Added a rule never to correct metadata from memory.
- Evaluation reruns and `pdftotext` searches are done by the student or by Claude reading the attached PDFs; subagent parallelism removed.
- Auto-fix step now produces replacement text the student applies.
- `references/code-release.md` kept with minor edits (student-run secret search, placeholders instead of invented links, license compatibility note).
- Plain-language explanations of hyperparameters, DBLP/Crossref, micro/macro averaging and copyleft for secondary school students.
