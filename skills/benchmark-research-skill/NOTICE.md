# Notice

This skill is adapted from **Benchmark Research Skill** by eternalwavee — https://github.com/eternalwavee/benchmark-research-skill
Source path: repository root at commit `b620e27108a43f33c0a0554a55b9381a58344720`.
Original license: MIT, from the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; retitled "Benchmark Surveyor".
- Scripts replaced by in-chat steps: `fetch_context.py` (arXiv source/PDF/abstract retrieval, experiment-section and table extraction, page and figure recovery) by the retrieval order, fast-first rule and "where benchmark facts live" reading guide; `search_papers.py` by a search plan and its ranking heuristic applied by hand; `collect_links.py` by optional web search for links after extraction; `generate_report.py` by markdown report templates, including its aggregation by dataset and discovery-path fallback; `config_utils.py` and the YAML config dropped.
- The JSON extraction schema turned into markdown tables in `references/schema-and-reports.md`.
- Obsidian vault folders, JSON files and image embeds replaced by reports in the chat, with an optional downloadable .md file.
- Added plain-language definitions of benchmark, dataset, metric, protocol and baseline, and a fallback for working from a pasted or attached PDF when web access is off.
