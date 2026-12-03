# Notice

This skill is adapted from **Figures4Papers** (`scientific-figure-making`) by ChenLiu-1996 — https://github.com/ChenLiu-1996/figures4papers/tree/HEAD/scientific-figure-making
Source path `scientific-figure-making` at commit `daa2833f03878454cb9b6ad3f9ecb68acad36ade`.
Original license: CC-BY-NC-4.0, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Retitled "Publication-Style Scientific Figures" and rewritten for the Claude app with no installed tools: code is run with the chat's code tool if available, otherwise handed over ready for Google Colab.
- `references/api.md` (which specified but did not ship the helper functions) turned into `references/style-kit.md`, a working implementation written for this adaptation. Additions beyond the original specification: a `y_err` band option for `make_trend`, `hatches` and `legend_outside` options for `make_grouped_bar`, a `show` option for `finalize_figure`, a font-size default for `annotate_bars` scaled to the base font, and `pdf.fonttype = 42`.
- `references/design-theory.md` and `references/common-patterns.md` condensed into SKILL.md (house style, palette roles, layout and bar-encoding patterns); `references/tutorials.md` adapted to the style kit; `references/demos.md` (links to the repository's `figure_*` demo folders) removed, with its chart-type guidance kept as text.
- Added a pre-handover review checklist, a note on honest y-axis cropping, a no-invented-data rule and plain-language guidance for secondary school students.

Use of this skill is limited to non-commercial purposes under its license.
