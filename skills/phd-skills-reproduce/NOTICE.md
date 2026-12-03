# Notice

This skill is adapted from **PhD Skills: Reproduce** by fcakyon — https://github.com/fcakyon/phd-skills/tree/HEAD/plugin/skills/reproduce
Source path `plugin/skills/reproduce` at commit `d83dd28b049703108b5a14e98261eb6f8da79ea5`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `phd-skills-reproduce` and rewritten for the Claude app with no installed tools: Claude reads the attached paper and pasted code and writes notes, configs and code; the student runs everything on Colab, Kaggle or their own machine and pastes output back.
- Stage 1: the paper-search CLI, `curl` and `gh` steps replaced by attaching the PDF or optional web search.
- Stage 2: `gh repo view` / `gh search repos` and cloning replaced by browsing GitHub or optional web search; the inventory table is kept.
- Stage 4: `uv` environment setup replaced by Colab notes; commit-per-gap kept, with a change-log alternative for students without Git.
- Stage 5: the Hugging Face MCP search replaced by optional web search or the student searching the Hub; substitution rules and documentation template kept.
- Stages 6–7: smoke-test code, pass criteria, verdict labels and results template kept; slash-command hand-offs replaced by short descriptions of the method (with pointers to sibling skills in this collection, if installed); the hooks reference removed.
- Added honesty rules: never invent values, results, links or dataset IDs; fill results only from pasted output.
- Plain-language explanations of hyperparameters, provenance tags, seeds, ablations and percentage points for secondary school students.
