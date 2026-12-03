# Notice

This skill is adapted from **CCF-Figure** by Deepshare-Official — https://github.com/Deepshare-Official/CCF-Figure
Source path: repository root (`SKILL.md`, `figure-types.md`, `prompt-template.md`) at commit `37f46a77ba620b2c1e7b722f41b80809f8d958ff`.
Original license: MIT (full text in LICENSE.txt). The prompt template first appeared in an article by DeepShare (深度之眼, "Deep Eye"), the same organization that publishes this repository under MIT.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `ccf-figure`, retitled "Scientific Figure Planner", and rewritten for the Claude app with no installed tools.
- The original hands the assembled prompt to an image generator. This version outputs a Mermaid or text layout, an element list, a caption and the full prompt, with an optional SVG when the app can create files.
- Translated the Chinese base prompt (Section A) and the paper-type blocks (Section B) into English; kept the original English short version (Section C). Added a survey (type G) block built from the original's type table.
- Kept the paper-type classifier, type-to-structure mapping, the 11 diagram specifications, visual specification, five failure modes with capacity limits, and the 3-round iteration protocol.
- Added a rule against inventing modules, numbers or formulas, and notes for school projects.
- Removed source article links, author/platform metadata, installation instructions and badges.
