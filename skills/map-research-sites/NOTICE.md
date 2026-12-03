# Notice

This skill is adapted from **Map Research Sites** by Revonia-gh — https://github.com/Revonia-gh/evidence-first-research-skills/tree/HEAD/.agents/skills/map-research-sites
Source path `.agents/skills/map-research-sites` at commit `d0d46c8c17e3474565d1fc645739a91c2967dd61`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools.
- The bundled `site_map.py` script replaced by an in-chat validation checklist, visibility policy and a written SVG map specification (canvas, padding, projection, colours, grid, legend, note) taken from the script, so Claude can draw the same map by hand or with an optional code tool.
- The provenance JSON file replaced by a markdown provenance record; SHA-256 checksums included only when a code tool is available.
- Input contract and the synthetic example data merged into `references/input-and-map-spec.md`; the example GeoJSON file and `agents/openai.yaml` dropped.
- Added plain-language explanations (WGS84, GeoJSON, GIS) and examples of sensitive locations for secondary school students.
