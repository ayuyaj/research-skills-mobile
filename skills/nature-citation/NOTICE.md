# Notice

This skill is adapted from **Nature Citation** by Yuan1z0825 — https://github.com/Yuan1z0825/nature-skills/tree/HEAD/skills/nature-citation
Source path `skills/nature-citation` at commit `3f036d8db022eadd1efb3058a432d69a3f3debad`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; router, manifest and core files merged into one SKILL.md.
- The `nature_citation.py` script (Crossref/PubMed search, journal and year filtering, author checks, RIS/ENW/Zotero RDF export, HTML browser) replaced by in-chat steps: optional web search, or candidates pasted by the student; the export is written as a text code block. The HTML review browser and batch command-line flags were dropped.
- The journal whitelists from the script and `data/npj-journals.json` converted into `references/journal-scope.md`.
- RIS/EndNote/Zotero guidance and the ENW and Zotero RDF record layouts (from the script) combined in `references/export-formats.md`.
- Dropped the Chinese-mode file as a separate mode (its support-grade wording and "search in English" rule are kept in English), the optional paid page-scraping services, tests and evals.
- Plain-language explanations added for secondary school students.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
