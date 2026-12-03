# Notice

This skill is adapted from **Stable Baselines3** (`stable-baselines3`) by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/stable-baselines3

Source path `skills/stable-baselines3` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Renamed to `kdense-stable-baselines3` and rewritten for a student using the Claude app on a phone: training runs in Google Colab; Claude explains, writes cells, debugs and checks pasted logs.
- The scripts `train_rl_agent.py`, `evaluate_agent.py` and `custom_env_template.py` became Colab cells with the same checks (positive-integer arguments, separate evaluation seeds, best-model normalization statistics saved at the same step, missing statistics file is an error, MaskablePPO rejected by the core evaluator, observable goal in the template). Human-mode rendering was replaced by text rendering and recorded video, and the environment is registered with a class entry point so it works inside a notebook.
- Added a multi-seed training and final-test cell and a short guide to reading SB3 training logs.
- The four reference files were condensed into one; install commands, documentation links and the citation request for the skill library were removed.
