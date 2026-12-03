# Notice

This skill is adapted from **Journal Adapt Writing Skill** by wantongc — https://github.com/wantongc/journal-adapt-writing-skill/tree/HEAD/skill
Source path `skill` at commit `cc79265b0acc21bc488c4c3004d89113cf19335a`.
Original license: MIT (full text in LICENSE.txt; the repository's LICENSE gives the copyright line as "Copyright (c) 2026" without naming a holder, and is reproduced unchanged).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `journal-adapt-writing-skill` and rewritten for the Claude app with no installed tools.
- Removed the MinerU PDF-to-Markdown conversion and all file-saving steps: the student attaches PDFs or pastes text, readability is checked in the chat, and outputs are delivered in the chat (or as downloadable files if the app supports it).
- The five external writing skills recommended in the original's base-guide menu were folded into one "custom guide the student pastes" option; the reference to an unbundled recommendations document was removed.
- Style Card, Style Profile and writing-guide formats moved to `references/style-formats.md`; the four bundled base rule sets (`base_rules/*.md`) merged into `references/base-rules.md` with light edits.
- Hard rules, the human confirmation gate, the three-round section revision and the log format are kept.
- Plain-language framing (corpus, exemplar, rhetorical structure, AI-taste) for secondary school students, and the destination widened to student journals and competitions.
