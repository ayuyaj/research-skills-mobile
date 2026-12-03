# Notice

This skill is adapted from **RDKit Cheminformatics Toolkit** (`rdkit`) by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/rdkit

Source path `skills/rdkit` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: BSD-3-Clause, declared in the skill's frontmatter ("BSD-3-Clause license"); the repository's top-level LICENSE.md is MIT (Copyright (c) 2025 K-Dense Inc.). The BSD-3-Clause text is in LICENSE.txt. (RDKit itself is a separate project and is not included here.)

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Renamed to `kdense-rdkit` and rewritten for a student using the Claude app on a phone: code runs in Google Colab; Claude explains, writes cells and interprets pasted output.
- The three scripts (`molecular_properties.py`, `similarity_search.py`, `substructure_filter.py`) and the shared reader became Colab cells with the same checks: one-based source IDs kept, invalid and empty molecules rejected, threshold range, chirality limits per fingerprint, invalid patterns stop the run, enhanced stereo kept as CXSMILES. The legacy `pains` motif set is relabelled "illustrative alerts" and the real PAINS catalogue cell is added from the original's SMARTS reference. A Lipinski violation count column was added.
- The core capabilities, API reference, descriptor reference, SMARTS reference, workflow notes and review record were condensed into three references; the tested identity and standardization example is kept verbatim in substance.
- Removed: install commands for local environments, multithreaded and large-file processing details, the citation request for the skill library and external documentation link lists. Added a note on PubChem computed properties as a phone-browser alternative.
