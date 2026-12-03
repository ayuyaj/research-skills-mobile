# Notice

This skill is adapted from **Numerical Check** (`numerical-check`) by flonat — https://github.com/flonat/flonat-research/tree/HEAD/skills/numerical-check
Source path `skills/numerical-check` at commit `fbb0d35d3dd66a1d3022d873665f97fbe67414c3`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `flonat-numerical-check` and rewritten for the Claude app with no installed tools.
- `uv run` Python execution replaced by the chat's optional code tool, a shown-working hand sweep, or a ready-to-run Google Colab script the student runs and pastes back.
- Removed writing reports to `reviews/`, scripts to `experiments/`, LaTeX macro-file wiring and references to the author's other rules and skills (`mark-unverified`, `lean-check`, `cross-language-check`, `domain-reviewer`).
- Script skeleton completed into a runnable template (instance generator with varied shapes, interior grid, seeded sweep).
- Added hand-sweep guidance, exact re-computation of counterexamples, and plain-language explanations for secondary school students.
