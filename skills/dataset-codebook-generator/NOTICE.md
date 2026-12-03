# Notice

This skill is adapted from **Dataset Codebook Generator** (`generate-codebook`) by Aperivue — https://github.com/Aperivue/medsci-skills/tree/HEAD/skills/generate-codebook
Source path `skills/generate-codebook` at commit `b336bb82fc32052c690b5124eeb7134d0b097bbd`.
Original license: MIT, from the repository LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `dataset-codebook-generator` and rewritten for the Claude app with no installed tools.
- The bundled profiler `generate_codebook.py` is no longer run: its role-inference rules, NEEDS DICTIONARY rule and per-role notes are written out as steps Claude applies in the chat, and a condensed version of the profiler is given as a code block (references/profiling_code.md) for a code tool or Google Colab.
- Kept the review gates (role approval, dictionary-only labels with citations, no unresolved flags before hand-off) and the known blind spots.
- codebook.json output and the hand-offs to other skills in the original collection (define-variables, deidentify, clean-data) were dropped; the markdown codebook is produced in the chat.
- Added plain-language explanations (quartiles, SD, roles) for secondary school students and a reminder to remove personal information.
