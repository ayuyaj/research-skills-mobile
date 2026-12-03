This skill is adapted from **pptx-posters** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/pptx-posters

Source path `skills/pptx-posters` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Rewrote SKILL.md for a phone and Claude chat: requirement gathering one item at a time, the eight hard gates, an eleven-step method, a no-Colab manual build path, an output record, and a limits section.
- Replaced the seven local Python command-line tools with self-contained Google Colab cells written for this version: manifest 2.0 validation with content hash, palette contrast, image inventory with effective DPI and metadata refusal, export plan, python-pptx generator, ZIP/XML package inspector and layout checker. They keep the original rules and limits; minor hardening details are simplified as listed in SKILL.md. The generator cell was not executed for this version.
- Merged the reference files into `planning_and_content.md` (requirements, size and scale, layout, source-bound content, approval, manifest fields) and `design_and_release.md` (design, accessibility, package safety, manual gate, export, release checklist).
- Added a worked scaling example, a metadata-stripping helper, an overlap check before generation, and a labelled demo manifest.
- Removed local install and command instructions, web links, the source ledger, the security validation record and the citation block.
