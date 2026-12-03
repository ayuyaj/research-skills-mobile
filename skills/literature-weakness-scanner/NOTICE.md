# Notice

This skill is adapted from **Literature Weakness Scanner** (`weakness-scanner`) by flonat — https://github.com/flonat/flonat-research/tree/HEAD/skills/weakness-scanner
Source path `skills/weakness-scanner` at commit `fbb0d35d3dd66a1d3022d873665f97fbe67414c3`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `literature-weakness-scanner` and rewritten for the Claude app with no installed tools.
- Corpus input changed from a `.bib` file or PDF directory to papers attached or pasted in the chat; added coverage labels (full text, abstract only, not read).
- The contradiction search via the `scholarly` command-line tool and `split-pdf` reading replaced by optional web search, with "not checked" / "[to verify]" markers when search is unavailable.
- Output delivered in the chat instead of written to `WEAKNESS-SCAN.md`; added a coverage-notes section.
- Removed cross-references to companion skills (`devils-advocate`, `method-audit`, `theory-mapper`, `replication-audit`, `referee2-reviewer`) that are not part of this skill.
- Added plain-language explanations of technical terms for secondary school students and an explicit no-fabrication rule for quotes and sources.
