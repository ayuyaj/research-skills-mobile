# Notice

This skill is adapted from **Daily Paper Reader** (`paper-reader`) by huangkiki — https://github.com/huangkiki/dailypaper-skills/tree/HEAD/skills/paper-reader
Source path `skills/paper-reader` at commit `39cb775faed95d30b5df2972f75bd30bd4712a9c`.
Original license: Apache-2.0, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `dailypaper-paper-reader` and rewritten for the Claude app with no installed tools; this file states that the work was modified.
- Built from both the Chinese `SKILL.md` and the English `SKILL.en.md`; Chinese references (quality standards, concept categories, image troubleshooting, Zotero guide) translated into English and condensed.
- Removed: shared configuration loading, saving to an Obsidian vault, Zotero database queries and re-filing, `pdfimages`/`curl` figure extraction, the image-download and note-reorganization scripts, the background batch daemon, index-page refresh and Git commit/push. Notes are returned in the chat or as an optional download.
- Fetching arXiv HTML/PDF and figure links is optional and depends on web access in the chat; otherwise the student attaches the PDF.
- The Chinese–English CV/DL terminology glossary was dropped; terms are explained inline for secondary school students.
- Kept: reading modes, critical-verdict-first rule and its evidence guardrails, zero-omission rule for figures/equations/tables, five-error equation check, arXiv image URL rule, note and concept templates, concept categories.
