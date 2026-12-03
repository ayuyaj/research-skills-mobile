# Notice

This skill is adapted from **Paper Proof** by zch6a — https://github.com/zch6a/paper-proof/tree/HEAD/plugin/skills/paper-proof
Source path `plugin/skills/paper-proof` at commit `e9e89fc2db547fa7ed59d89348c845004f24faa7`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: the `paper-proof` command-line tool (run with uvx) is replaced by the same checks carried out by Claude on pasted LaTeX, Word or PDF text.
- The detailed check list (bold-not-best, claimed changes, abstract numbers, averages, text against tables, labels, citations, acronyms, spellings, symbols, style notes, reference verdicts) is taken from the skill and the repository README.
- Reference lookups use web search only when it is available in the chat; otherwise references are marked UNCHECKED with links for the student to check. The `--fix` corrected-bib file becomes corrected entries in the chat.
- Review mode kept as guardrails (no review writing, no sending the submission's text anywhere).
- Plain-language explanations added for secondary school students; removed homepage metadata and install instructions.
