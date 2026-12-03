# Notice

This skill is adapted from **Symbolic Check** (`symbolic-check`) by flonat — https://github.com/flonat/flonat-research/tree/HEAD/skills/symbolic-check
Source path `skills/symbolic-check` at commit `fbb0d35d3dd66a1d3022d873665f97fbe67414c3`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Renamed to `flonat-symbolic-check` and rewritten for the Claude app with no installed tools.
- `uv run` SymPy execution replaced by the chat's optional code tool, or a fully shown hand derivation with numerical spot checks plus a SymPy script for Google Colab.
- Added rules for when a hand derivation may be reported as VERIFIED and how the method line must say so.
- Removed writing reports to `reviews/`, LaTeX macro wiring and references to the author's other rules and skills (`mark-unverified`, `lean-check`, `numerical-check`, `cross-language-check`, `domain-reviewer`).
- Added plain-language explanations (comparative static, closed form, domain assumptions) for secondary school students.
