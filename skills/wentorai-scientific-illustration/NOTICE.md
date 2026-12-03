# Notice

This skill is adapted from **Scientific Illustration Guide** by wentorai — https://github.com/wentorai/research-plugins/tree/HEAD/skills/tools/diagram/scientific-illustration-guide
Source path `skills/tools/diagram/scientific-illustration-guide` at commit `bf44b3cd617fa94c8a1b254c5d1987142ca3d631`.
Original license: MIT (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `wentorai-scientific-illustration` and rewritten for the Claude app with no installed tools; added a step-by-step workflow, input and output sections.
- Diagrams are drafted in the chat as Mermaid or text layouts; draw.io XML comes with instructions for pasting it into diagrams.net in a browser; Python code is meant for Google Colab.
- The two matplotlib functions moved to `references/matplotlib-templates.md`, with two fixes: the workflow arrows now point forward (the original drew them backwards), and the architecture example now imports `matplotlib.patches`. Example labels replaced by placeholders so no invented numbers appear in figures; example colours switched to the Okabe–Ito colour-blind-safe palette.
- Added a note on which tools in the tool table are paid or desktop-only, a rule never to invent data in figures, and optional web search for journal guidelines.
- Removed the openclaw metadata block.
- Plain-language explanations of graphical abstract, Mermaid, vector vs raster, DPI and contrast ratio for secondary school students.
