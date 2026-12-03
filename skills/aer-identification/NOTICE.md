# Notice

This skill is adapted from **AER Identification** (`aer-identification`) by brycewang-stanford — https://github.com/brycewang-stanford/AER-Skills/tree/HEAD/skills/aer-identification
Source path `skills/aer-identification` at commit `5b9afa88c89cd61a73d0fff880b8b68916192b2d`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Retitled "Causal Identification Strategy Check" and rewritten for the Claude app with no installed tools.
- Removed the StatsPAI MCP tool-binding table; its "do not hand-roll" guidance was folded into the red-flag list. Estimation now happens in code the student runs in Stata or on Google Colab, and Claude interprets pasted output.
- `references/estimator-playbook.md` condensed; package installation commands replaced by a general note; pointers to repository files (`docs/methods-reference.md`, `templates/`, `examples/`) removed.
- Handoff record gained an identifying-assumption line; the next step names robustness checks instead of the companion `aer-robustness` skill; the routing back to `aer-topic-selection` became a plain instruction to rethink the question.
- Added plain-language explanations of each design for secondary school students, and no-fabrication rules for results and citations.
- Removed the `agents/openai.yaml` interface file.
