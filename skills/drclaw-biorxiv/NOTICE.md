# Notice

This skill is adapted from **bioRxiv Database Search** by OpenLAIR — https://github.com/OpenLAIR/dr-claw/tree/HEAD/skills/biorxiv-database
Source path `skills/biorxiv-database` at commit `37493cd93b12fbf34bed68c6c6402b6e19aaf6d2`.
Original license: AGPL-3.0 for Dr. Claw contributors' additions, as explained in the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `drclaw-biorxiv` and rewritten for the Claude app with no installed tools.
- The `biorxiv_search.py` script (keyword, author, date-range, category and DOI search; any-keyword matching in chosen fields; default date windows; result formatting with PDF and page links; PDF download) is replaced by in-chat steps: optional web search, browser links the student opens and pastes back, or a Python program written in the chat for Google Colab.
- API reference condensed into the steps; the test suite, JSON file output and pandas examples removed. Added handling of preprint versions, pagination and the `published` field.
- Added a never-fabricate rule and plain-language explanations for secondary school students.
- This adapted skill is distributed under the same license as the original.
