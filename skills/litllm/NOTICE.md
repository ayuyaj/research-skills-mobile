# Notice

This skill is adapted from **LitLLM** by litllm — https://github.com/litllm/litllm/tree/HEAD/skill
Source path `skill` at commit `cda7af755aabd6e0c4f6229d606ff12c3cf97fab`.
Original license: MIT, from the `skill/LICENSE` file (full text in LICENSE.txt). The Awesome Research Skills index lists the repository as Apache-2.0; the MIT file that ships with the skill folder was used.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools: the pip-installed `litllm` command-line tool, install script, API keys and environment variables removed.
- The pipeline's logic (keyword extraction, search with deduplication, batched debate ranking, threshold filtering, BibTeX, summaries, citation-graph expansion, bibliography extraction) rewritten as steps Claude carries out in the chat, using web search when available or abstracts the student pastes.
- The tool's prompt templates (in `litllm/prompts.py`) condensed into `references/pipeline-prompts.md`, with the default thresholds taken from the code (60 for ranking, 70 for deep-research expansion).
- Dropped the embedding (SPECTER/GPU) selection mode, per-step file caching, PDF downloading and the test suite.
- Added no-fabrication rules for metadata and plain-language explanations for secondary school students.
