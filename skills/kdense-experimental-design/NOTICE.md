# Notice

This skill is adapted from **Experimental Design** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/experimental-design
Source path `skills/experimental-design` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE.md (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `kdense-experimental-design` and rewritten for the Claude app with no installed tools.
- The bundled scripts `randomization.py` and `doe_designs.py` (which needed Python with pydoe) are replaced by a layout checklist, by-hand randomization procedures, and self-contained Python code the student can run in Google Colab.
- Their input validation rules (unique IDs, ratio and block-size rules, low < high ranges, CCD range warnings, partial-block balance) became the in-chat "Layout checks".
- The four references were condensed into three, with plain-language explanations for secondary school students and a few worked examples (Latin square, 2^3 table, design effect).
- Removed installation steps, package version notes, links to external guidance pages and the citation request for the skill library.
