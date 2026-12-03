# Notice

This skill is adapted from **pufferlib** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/pufferlib

Source path `skills/pufferlib` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: MIT (declared in the skill's frontmatter and in the repository's LICENSE.md, Copyright (c) 2025 K-Dense Inc.). The full text is in LICENSE.txt.

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Rewrote for a secondary school student using the Claude app on a phone: plain-language explanations, a "What to give me" section, a way to tell the version from pasted code, and plan and result templates.
- Turned the bundled command-line tools into pure-Python Colab cells with the same rules and limits: the synthetic environment, the environment contract validator (extended to accept any single-agent Gymnasium environment), the plan validator and default plans, the reproducibility seed planner, the checkpoint hasher and the synthetic vectorization benchmark (using `fork` in notebooks). The training-plan dry-run generator became the plan-check table and the translation notes.
- Replaced local uv and native build instructions for the phone with explanations; kept the original install and build commands as labelled, illustrative text for use on a computer, and added an optional, untested, hash-verified attempt to install PufferLib 3.0.0 in Colab.
- Merged the six reference files into three (versions and safety; environments, vectorization and policies; training, evaluation and checkpoints) and dropped the dated source-link lists and citation block.
- Kept the three version profiles with their pinned commits and hash, the ten safe defaults, the environment contract and shape checklists, autoreset rules, C environment rules, testing ladder, multiprocessing rules, benchmark methodology, policy checks, 3.0 learner limitations, held-out evaluation steps, checkpoint rules and logging and credential rules.
