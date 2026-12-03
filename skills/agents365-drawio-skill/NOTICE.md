# Notice

This skill is adapted from **Draw.io Diagrams** (drawio-skill) by Agents365-ai — https://github.com/Agents365-ai/drawio-skill/tree/HEAD/skills/drawio-skill
Source path `skills/drawio-skill` at commit `9cc31843b5b7f18c9308bec0c374555c489b39fc`.
Original license: MIT, declared in the skill's frontmatter and in `skills/drawio-skill/LICENSE` (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `agents365-drawio-skill`, retitled "Draw.io Diagram Studio", and rewritten for the Claude app with no installed tools.
- The draw.io desktop CLI export, Graphviz auto-layout and all 46 bundled Python scripts were removed. The student opens the XML in diagrams.net in a phone browser (paste via Extras > Edit Diagram, or a downloaded .drawio file) and exports from there. An "open in editor" link is built only if a code tool is available.
- The structural linter (`validate.py`: reserved/duplicate ids, dangling edges, bad parents, missing geometry, overlaps, decision exits, edge-through-shape and crossing warnings, readability score) became an in-chat checklist.
- Semantic review, query and what-if failure analysis (`diagramctl.py`) became a manual review procedure for pasted XML. Importers for code, SQL and schemas became "read the pasted source and extract parts and links".
- References condensed: XML authoring, diagram-type presets, shape cheatsheet, five built-in style presets (converted from JSON to tables), style learning, image-to-diagram and Mermaid. The 10,000-shape index, AI icon lookup, CI gate, PR bot, MCP server, live-infrastructure, time-lapse, HTML story mode, Databricks and troubleshooting references were dropped; icon lookup now goes through the editor's own shape search.
- Plain-language explanations for secondary school students.
