# Notice

This skill is adapted from **Google Scholar Skills** (`gs-search`) by cookjohn — https://github.com/cookjohn/gs-skills/tree/HEAD/skills/gs-search
Source path `skills/gs-search` at commit `df03c99f1a741ff816e6f0e12c13308279bcd730`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools. The original drove Chrome through the Chrome DevTools MCP server (`navigate_page` + `evaluate_script`) and scraped the results page with JavaScript; this version builds Google Scholar search links for the student to open and reads results that are pasted, screenshotted, or found with optional web search.
- The JavaScript DOM-scraping script replaced by a field-by-field reading checklist with the same output fields (title, authors, venue/year, cited-by count, full-text link, snippet, related and versions links); the hidden `data-cid` cluster ID was dropped because it is not visible on a phone.
- Follow-ups that relied on companion skills (`gs-navigate-pages`, `gs-cited-by`, `gs-export` to Zotero) replaced by in-page steps (next-page links, the "Cited by" link, the "Cite" button).
- Added a table of search operators and URL parameters, a no-fabrication rule for results and counts, and plain-language guidance for secondary school students.
