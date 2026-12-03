# Notice

This skill is adapted from **Daily Papers** (`daily-papers`) by huangkiki — https://github.com/huangkiki/dailypaper-skills/tree/HEAD/skills/daily-papers
Source path `skills/daily-papers` at commit `39cb775faed95d30b5df2972f75bd30bd4712a9c`.
Original license: Apache-2.0, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `dailypaper-daily-papers` and rewritten for the Claude app with no installed tools; this file states that the work was modified.
- Translated from Chinese (with the English `SKILL.en.md`) into English.
- The original is an entry point that chains three stage skills (fetch, review, notes) not included in the source folder. Their behaviour was rebuilt from the folder's scripts and the repository README: the scoring, merging, history-dedup and back-fill rules of `fetch_and_score.py`; the enrichment fields of `enrich_papers.py` and `extract_affiliations.py`; the arXiv parsing of `parse_arxiv.py`; and the image-URL rule used by `download_note_images.py`. These are now in-chat steps and `references/selection-rules.md`.
- The recommendation tiers and review content follow the repository README; the priority-note method is condensed from the same repository's `paper-reader` skill.
- Removed: API calls by script, the saved history file, the optional paid ranking service (and its API key), figure downloads, Obsidian saving, index refresh and scheduling. Paper discovery uses web search when available, otherwise pasted listings.
- The default minimum score of 2 is set by this version, because the original's configuration file was not in the source folder.
