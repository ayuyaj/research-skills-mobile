# Notice

This skill is adapted from **torch-geometric** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/torch-geometric

Source path `skills/torch-geometric` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter as "MIT license" and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Rewrote SKILL.md for a secondary school student using the Claude app on a phone: plain-language explanations, a "What to give me" section, a workflow that fixes the task level and split before modelling, a code-review pitfall list and a results record.
- Replaced the local uv installation and platform-specific extension wheel commands with Colab cells that check the preinstalled PyTorch version, install the reviewed PyG release and locate a matching extension wheel page.
- Added a Colab quick start with a structural-checks cell (isolated node, empty edge set, batching offsets), Cora node classification with validation-based selection over five seeds and an edge-free MLP baseline, and ENZYMES graph classification with a train/validation/test split.
- Merged the seven reference files into six (message passing and custom datasets; heterogeneous graphs and explanations; link prediction; scaling; verification notes; Colab quick start). Reference text is kept largely as in the original; documentation links and source lists were removed, the Captum install line became a Colab cell, and notes were added that multi-GPU material cannot run on free Colab and that the original's executed checks were not run in Colab.
- Dropped the citation request block.
