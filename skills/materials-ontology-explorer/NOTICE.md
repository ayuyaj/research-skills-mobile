# Notice

This skill is adapted from **Materials Ontology Explorer** (ontology-explorer) by HeshamFS — https://github.com/HeshamFS/materials-simulation-skills/tree/HEAD/skills/ontology/ontology-explorer
Source path `skills/ontology/ontology-explorer` at commit `a4bd93c4224fadcb27495eb7b9c9e13bc02b9417`.
Original license: Apache-2.0 (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The bundled term tables are derived from the upstream pre-processed summaries of the CMSO and ASMO ontologies (OCDO, https://github.com/OCDO), which their documentation describes as licensed CC-BY-4.0.

## Changes
- Renamed to `materials-ontology-explorer` and rewritten for the Claude app with no installed tools.
- The four scripts (`owl_parser.py`, `ontology_summarizer.py`, `class_browser.py`, `property_lookup.py`) replaced by in-chat operations that read bundled tables, with the same label-matching rules, union-domain handling, search relevance scores (1.0 label, 0.5 description) and OWL/XML extraction rules.
- `cmso_summary.json` and `asmo_summary.json` converted to markdown tables (`references/cmso-terms.md`, `references/asmo-terms.md`); long descriptions truncated.
- The OWL primer and the CMSO and ASMO guides merged into `references/owl-primer-and-guides.md`; relationship diagrams and usage patterns corrected where they contradicted the declared domains and ranges in the summaries.
- Verification checklist and pitfalls table kept; script security notes, CLI examples, version history, changelog, evals and the registry JSON dropped.
- Plain-language explanations added for secondary school students.
- This modified version is distributed under the Apache License 2.0; changes are listed here as required by section 4(b).
