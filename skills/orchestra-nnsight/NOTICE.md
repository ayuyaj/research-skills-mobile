# Notice

This skill is adapted from **nnsight** by Orchestra-Research — https://github.com/Orchestra-Research/AI-Research-SKILLs/tree/HEAD/04-mechanistic-interpretability/nnsight
Source path `04-mechanistic-interpretability/nnsight` at commit `773a52944ba4747a18bd4ae9ade53fff041adcbc`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `orchestra-nnsight` and rewritten for the Claude app with nothing installed: Claude explains concepts, checks the experiment design, writes Google Colab cells and interprets pasted output.
- Workflows and tutorials merged into `references/recipes.md` as Colab cells (the patching sweep now collects clean states first and includes a layer × position grid); API reference condensed into `references/api.md`.
- NDIF remote execution, API-key setup, vLLM and gated models moved to "Limits of the phone version"; the remote pattern is described but not set up.
- Added a design checklist, a normalised patching score, and version notes for generation and gradient access.
- Local installation, star counts and external link lists removed; the paper is cited by title.
