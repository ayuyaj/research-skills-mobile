# Notice

This skill is adapted from **PyTorch Lightning** (`pytorch-lightning`) by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/pytorch-lightning

Source path `skills/pytorch-lightning` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: Apache-2.0, declared in the skill's frontmatter ("Apache-2.0 license"); the repository's top-level LICENSE.md is MIT (Copyright (c) 2025 K-Dense Inc.). The Apache-2.0 text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Renamed to `kdense-pytorch-lightning` and rewritten for a student using the Claude app on a phone: training runs in Google Colab; Claude explains, writes cells, debugs and checks pasted logs and curves.
- The scripts `template_lightning_module.py`, `template_datamodule.py` and `quick_trainer_setup.py` became Colab cells. The module now takes `input_dim` and `num_classes` arguments (defaults 784 and 10 as in the original) and shares one step helper; the single-device trainer chooses mixed precision only when a GPU is present. Multi-GPU, FSDP, DeepSpeed, SLURM and reproducible-GPU presets are described in a reference instead of being runnable.
- Added a small real-data example (scikit-learn handwritten digits) with a train-only normalization fit, a curve-plotting cell and a cross-validation skeleton that follows the original's fold rules.
- The seven reference files were condensed into two; the scientific validation checklist and reporting fields are kept in SKILL.md.
- Removed local install commands, source links and the citation request for the skill library.
- Changes are made by the adapter and are distributed under the same Apache-2.0 license.
