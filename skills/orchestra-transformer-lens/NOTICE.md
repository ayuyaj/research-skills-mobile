# Notice

This skill is adapted from **TransformerLens** by Orchestra-Research — https://github.com/Orchestra-Research/AI-Research-SKILLs/tree/HEAD/04-mechanistic-interpretability/transformer-lens
Source path `04-mechanistic-interpretability/transformer-lens` at commit `773a52944ba4747a18bd4ae9ade53fff041adcbc`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `orchestra-transformer-lens` and rewritten for the Claude app with nothing installed: Claude explains concepts, checks the experiment design, writes Google Colab cells and interprets pasted output.
- Workflows and tutorials merged into `references/recipes.md` as Colab cells; API reference condensed into `references/api.md`.
- Added a design checklist (equal token counts, single-token answers, baselines) and a normalised patching score for interpretation.
- Fixed the induction-head recipe to score attention to the token after the first occurrence, used `model.hooks()` for steered generation, and noted that the direct logit attribution example ignores the final LayerNorm.
- Gated-model and Hugging Face token steps moved to "Limits of the phone version"; local installation, star counts and external link lists removed; papers cited by title.
