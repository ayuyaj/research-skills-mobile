# Notice

This skill is adapted from **Medical Statistical Analysis** (`analyze-stats`) by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/analyze-stats
Source path `skills/analyze-stats` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `medsci-analyze-stats` and rewritten for the Claude app with no installed tools: code runs in the chat only if a code tool is available, otherwise Claude writes scripts for a free browser notebook (Google Colab) and works from output the student pastes back.
- The privacy (PHI) check now asks the student to de-identify data before pasting or attaching it; hand-offs to companion skills (de-identification, variable definitions, literature search, figure making, self-review) replaced by questions to the student or optional web search.
- Bundled checker programs (generated-code linter, separation detector, rating-encoding monotonicity check, hashed execution-record runner with audit/compare) replaced by in-chat checklists and short code snippets in `references/code-and-quality-checklists.md`.
- About 15 Python/R analysis templates, the R ggplot theme, the matplotlib style file, test suites and fixtures removed; the style file is reproduced as an rcParams block and key code patterns kept in the reference files.
- Nineteen analysis guides, the table-standards knowledge base, six journal YAML profiles and nine table-type templates condensed into six markdown references (core methods; diagnostic and prediction; agreement and survival; causal and survey; synthesis and specialised; tables and figures).
- Plain-language explanations of technical terms added for secondary school students; inputs requested one at a time; student makes the key choices.
- Added a hand formula for the Wilson interval, the E-value formula and the net-benefit formula so simple checks can be worked in the chat.
