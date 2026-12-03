# Notice

This skill is adapted from **Qualitative Analysis** by MattArtzAnthro (Matt Artz, AI Anthropology Toolkit) — https://github.com/MattArtzAnthro/AI-Anthropology-Toolkit/tree/HEAD/skills/qualitative-analysis
Source path `skills/qualitative-analysis` at commit `0972985b47819f33f0a7b6af97ed30749090fae8`.
Original license: PolyForm-Noncommercial-1.0.0, declared in the skill's frontmatter and in the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

The licensor's LICENSE file contains no `Required Notice:` lines of its own (the only such line is the license's built-in example, kept unchanged in LICENSE.txt). The repository README asks for attribution to Matt Artz; the original's network maps carried the credit "AI Anthropology Toolkit by Matt Artz".

## Changes
- Renamed to `anthro-qualitative-analysis` and rewritten for the Claude app on a phone, with no installed tools.
- Removed the toolkit server tools, the Python package route and the Colab notebook pipeline (which needs an API key); `mcp-workflow-guide.md` and `notebook-pipeline-guide.md` were dropped. Their method steps (segmentation, ratification gate, rulings on coder disagreements, standing checks, status tracking, cross-lens comparison) are carried out in the chat instead.
- The automatic "standing checks" (linters) became written checklists Claude runs and reports.
- `networks-of-codes.md` merged into a new `counting-and-networks.md`, with networks drawn as Mermaid or tables; added worked methods for code frequencies, co-occurrence matrices, percent agreement and Cohen's kappa (with Landis and Koch 1977 as a rule of thumb), since intercoder reliability was named but not specified in the source.
- QDPX and Gephi export replaced by a codebook table plus CSV block (the original's own fallback "manual import guide").
- The shared list of 42 lenses (in a separate design file not included in the source) replaced by a few example lenses; the student names the lens.
- Added plain-language explanations, a school-level code example, a privacy step (de-identify and check consent before pasting data into a chat), batch working for larger data, and a theme report template.

Use of this skill is limited to non-commercial purposes under its license.
