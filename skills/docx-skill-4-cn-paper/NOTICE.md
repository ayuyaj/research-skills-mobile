# Notice

This skill is adapted from **DOCX Skill for Chinese Papers** (`docx-editor-cn`) by gostyan — https://github.com/gostyan/docx-skill-4-cn-paper/tree/HEAD/docx-editor-cn
Source path `docx-editor-cn` at commit `e3b2f7edd2aa7c6d96c16e594035ebc906c2faf4`.
Original license: MIT, from the skill folder's LICENSE.txt, which the skill's frontmatter names as holding the complete terms (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `docx-skill-4-cn-paper` and rewritten for the Claude app with no installed tools; narrowed to Chinese academic paper formatting.
- Generic Word-building and editing mechanics that the upstream text appears to share with another (proprietary) docx skill were not carried over; only the Chinese academic formatting rules, which are this skill's own contribution, were kept and reworded.
- Removed all script, package and command-line instructions (docx-js template, LaTeX-to-Word-equation converter, table and formula XML inserters, unpack/pack/validate, LibreOffice and Poppler helpers, comment and accept-changes scripts).
- The formatting rules from the SKILL.md and the template script's style constants (fonts, sizes, spacing, numbering, three-line tables, formula layout, citations, page breaks, title/abstract layout) collected in `references/format-spec.md`, with a manual setup guide for Word and WPS.
- The production fixes ("issues") and document-editing rules condensed into `references/build-rules.md`, used only when a code tool is available.
- Added an in-chat formatting checklist and a change-table workflow for editing; translated Chinese terms and the GB/T 7714 table into English.
- Generic Word-document instructions not specific to Chinese papers were summarized in new wording rather than copied.
