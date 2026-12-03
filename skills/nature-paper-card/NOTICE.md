# Notice

This skill is adapted from **Nature Paper Card** by Yuan1z0825 — https://github.com/Yuan1z0825/nature-skills/tree/HEAD/skills/nature-paper-card
Source path `skills/nature-paper-card` at commit `3f036d8db022eadd1efb3058a432d69a3f3debad`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the router, manifest and core files (principles, workflow, output contract) merged into one SKILL.md.
- The PDF preparation script (page extraction and figure/table inventory) replaced by Claude reading the attached PDF and building the inventory in the chat; the card auditor script replaced by an in-chat groundedness checklist covering the same errors and warnings.
- Locator modes kept; page-grounded mode now requires clear page boundaries in the attached PDF instead of a script's validation.
- Card schema, provenance rules and research-idea gates merged into `references/card-schema.md`; the six paper-type fragments merged into `references/paper-types.md`.
- Web search made optional for field history and novelty checks.
- Dropped references to companion skills, tests, evals and the agent configuration file; plain-language explanations added for secondary school students.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
