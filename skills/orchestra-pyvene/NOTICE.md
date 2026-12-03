# Notice

This skill is adapted from **pyvene** by Orchestra-Research — https://github.com/Orchestra-Research/AI-Research-SKILLs/tree/HEAD/04-mechanistic-interpretability/pyvene
Source path `04-mechanistic-interpretability/pyvene` at commit `773a52944ba4747a18bd4ae9ade53fff041adcbc`.
Original license: MIT, declared in the skill's frontmatter and the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `orchestra-pyvene` and rewritten for the Claude app with nothing installed: Claude explains concepts, checks the experiment design, writes Google Colab cells and interprets pasted output.
- Workflows and tutorials merged into `references/recipes.md` as Colab cells; API reference condensed into `references/api.md`.
- The causal tracing sweep uses a same-length counterfactual prompt on GPT-2 small; noise-based ROME tracing kept as a marked outline to check against the library's tutorial.
- The DAS training example rewritten around (base, source, counterfactual label) triples and held-out interchange accuracy, replacing a self-intervention toy loop; steering-with-generation marked as a version-dependent outline.
- Large and gated models (gpt2-xl, Llama-2-7B "honest LLaMA") and Hugging Face Hub sharing moved to "Limits of the phone version".
- Local installation, star counts and external link lists removed; papers cited by title.
