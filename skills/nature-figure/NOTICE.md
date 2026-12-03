# Notice

This skill is adapted from **Nature Figure** by Yuan1z0825 — https://github.com/Yuan1z0825/nature-skills/tree/HEAD/skills/nature-figure
Source path `skills/nature-figure` at commit `3f036d8db022eadd1efb3058a432d69a3f3debad`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; the router, manifest, stance and contract files merged into one SKILL.md with the same routes, five-point figure contract, archetypes, backend-exclusivity rule and data-integrity gate.
- The source validator, PDF glyph audit, panel-alignment gate, rendered collision audit, SVG schematic audit and figure-safety helpers replaced by in-chat checklists with the same check IDs, thresholds (5 pt floor, 1.5 pt alignment tolerance, 89/183 mm widths, 300/600 dpi) and verdicts; an optional self-check cell written from scratch for Colab.
- Saved backend preference replaced by asking once per conversation.
- Validated plot templates, R template index, API reference, tutorials and common patterns replaced by short original Python and R templates for Google Colab.
- Figure contract, multi-panel evidence architecture and 2026 Nature observations merged into `references/figure-contract-and-multipanel.md`; design theory and QA contract condensed into `references/design-and-qa.md` (slide-sized font advice dropped); legend conventions and flagship Nature requirements merged into `references/legends-and-journals.md`; vector-schematic workflow, style rules and the AI graphical-abstract workflow merged into `references/schematics.md`.
- The OpenRouter image-generation route (paid API key) dropped; the provider-neutral graphical-abstract workflow kept.
- The third-party figures4papers demo assets and demo map were not included (no reuse licence); the Chinese legend summary dropped as a duplicate of the English text.
- Plain-language explanations added for secondary school students.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
