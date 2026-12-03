# Notice

This skill is adapted from **SAELens: Sparse Autoencoders for Mechanistic Interpretability** by NousResearch — https://github.com/NousResearch/hermes-agent/tree/HEAD/optional-skills/mlops/saelens
Source path `optional-skills/mlops/saelens` at commit `d0883452c6f62f7f80c983303921037cc5a4e364`.
Original license: MIT, declared in the skill's frontmatter (author listed there: Orchestra Research); full text of the repository's MIT license in LICENSE.txt.
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `hermes-saelens` and rewritten for the Claude app with no installed tools: Claude explains, plans, writes notebook code for Google Colab or another machine, and interprets pasted output, instead of running SAELens itself.
- Workflows, checklists, hyperparameter, metric, tuning and architecture tables kept; plain-language explanations of activations, superposition, sparsity, loss and metrics added for secondary school students.
- The three reference files (README, API, tutorials) condensed into one code-recipes file. Their pre-v6 examples (tuple return from `from_pretrained`, flat training config, ghost grads) were updated to the v6 API that the original SKILL.md describes, and the differences listed as version notes.
- Recipes made device-independent (GPU if available); steering uses TransformerLens's `model.hooks(...)` context; the ablation recipe also compares against the SAE reconstruction without ablation; the training demo uses fewer tokens and W&B logging off by default for a free notebook.
- Removed install commands, star counts, and links to GitHub, documentation and external tutorials; papers kept as plain references for the student to look up.
