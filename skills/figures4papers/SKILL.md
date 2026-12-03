---
name: figures4papers
description: Produces publication-ready Matplotlib figures for papers, posters, slides and reports (grouped bars, trend lines, scatter plots, heatmaps and multi-panel layouts) in a fixed minimalist house style with a semantic colour palette and print and vector export settings. Writes ready-to-run Python code (rendered in the chat if a code tool is available, otherwise run free in Google Colab) and reviews existing figure code. Use when the student is creating or finalising Matplotlib figures with a publication target. Not for interactive web charts (Plotly, Altair, Bokeh), quick exploratory plots, 3D or map-making work, or design-tool infographics.
license: CC-BY-NC-4.0
---

# Publication-Style Scientific Figures

Helps make clean, consistent, print-ready figures with Matplotlib (the standard Python plotting library) in one house style: minimal axes, a blue-green-red semantic palette, large readable text, and vector export.

## What to give me

- **The data**: typed or pasted as a table, a CSV attached, or numbers read from a photo of a results table.
- **What the figure must show**: which comparison matters (e.g. "our method versus two baselines on four metrics").
- **Where it is going**: paper, poster, slide or report, and any size or format rules (column width, PDF or PNG, DPI).
- Optionally, existing plotting code to restyle or debug.

If something that would change the figure is missing (which comparison, panel count, colour roles, resolution, data layout), ask before finalising, one question at a time.

## How to work

Explain the reasoning behind each design choice so the student learns why it works, and let the student make the key choices (chart type, which series is "ours", size).

1. **Pick the chart type** from the comparison: grouped bars for metric comparisons, lines for trends over steps or time, scatter for relationships, heatmap for matrices. Suggest one, explain why, and let the student confirm.
2. **Assign colour roles** (see palette). Map each series to a role before writing code.
3. **Write the code** using the [style kit](references/style-kit.md) (constants, `apply_publication_style`, plot helpers, `finalize_figure`) and the closest [tutorial](references/tutorials.md). Include only the helpers the figure needs, so the code is one self-contained block.
4. **Render or hand over.**
   - If a code or analysis tool that can run Python with Matplotlib is available in this chat, run the code and show the figure; check it against the review checklist below and fix problems before showing it.
   - Otherwise, give the complete code for Google Colab (a free notebook that runs in a phone browser; Matplotlib and NumPy are already installed). The student pastes it into a cell, runs it, and downloads the files from the folder panel.
   - If the app can create files, offer the PNG/PDF/SVG as downloads.
5. **Review**: if the student sends a screenshot of the result or an error message, check it against the checklist and fix the code.

Use only the student's data. Never invent, round away or "smooth" values; placeholder data in examples must be labelled as placeholder.

### House style (core rules)

- **Typography**: sans-serif (Arial or Helvetica, falling back to DejaVu Sans). `font.size` 24 with `axes.linewidth` 3 for large bar or comparison panels; 15–16 with linewidth 2 for compact paper subfigures.
- **Axes**: top and right spines off; frameless legends; little or no grid (read values from ticks and labels).
- **LaTeX text** (`text.usetex`) only when LaTeX is installed and labels need real maths; otherwise use Matplotlib's built-in `$...$` mathtext.
- **Vector text**: `svg.fonttype = "none"` so text stays editable in SVG.
- **Export**: `dpi=300` standard, `600` for very dense bar panels; `tight_layout(pad=2)` as the finishing pass (`pad=1` for compact multi-panel); white background; `bbox_inches="tight"` with a small pad for edge-to-edge composites.
- **Consistency over decoration**: all panels in a row share font sizes, line widths and colour meanings.

### Palette and colour roles

| Role | Colours |
|---|---|
| Proposed / key method | blue_main `#0F4D92`, blue_secondary `#3775BA` |
| Improvements, positive variants | green_1 `#DDF3DE`, green_2 `#AADCA9`, green_3 `#8BCF8B` |
| Baselines, alternatives, contrasts | red_1 `#F6CFCB`, red_2 `#E9A6A1`, red_strong `#B64342` |
| Reference, background | neutral `#CFCECE`; greys `#767676`, `#4D4D4D`, `#272727` |
| Single callout only | highlight (gold) `#FFD700` |
| Occasional accents | teal `#42949E`, violet `#9A4D8E`, magenta `#EA84DD` |

Default series order when no roles are given: blue_main, green_3, red_strong, teal, violet, neutral. Avoid unrelated palettes.

### Layout patterns

- **Ultra-wide canvas for multi-metric rows**: with 3–4 metrics or many categories in one row, use width 3–4× height (e.g. `figsize=(28, 6)` or `(45, 12)`) so the reader scans left to right without crowding.
- **Dedicated legend panel**: when the legend is large, add one extra subplot, call `ax.set_axis_off()`, and draw the legend there from the other axes' handles.
- **Hide categorical x-ticks** (`ax.set_xticks([])`) when methods are already named in the legend or panel title.
- **Tight y-limits**: zoom to the relevant range (e.g. `data.min() - data.std()` to `data.max() + margin`). Use 80–100 rather than 0–100 when all values sit between 85 and 95. Because a cropped bar axis exaggerates differences, state the axis range clearly and tell the student when a journal expects bars to start at zero.
- **Line charts**: 2–4 main curves per axis, line width about 2–3, `fill_between` for uncertainty bands.

### Bar encoding

- Values printed above bars (`annotate_bars`), large enough to read without a grid.
- Black bar edges, `linewidth` 1.5–3, for sharp separation.
- Ablations: one colour with alpha from 0.2 to 1.0 showing how complete the method is.
- Hatching (`/`, `\\`, `.`) for subgroups so they stay distinct in greyscale print.
- `matplotlib.ticker.FixedLocator` for precise control of y-tick positions.

### Review checklist (before handing over)

- [ ] Every series has the right colour role; the student's method is blue.
- [ ] Axis labels have units; no clipped labels or overlapping text.
- [ ] Legend does not cover data (move it, or use a legend panel).
- [ ] Y-limits are tight but honest, and the range is visible.
- [ ] Readable in greyscale (edges or hatches where hues are similar).
- [ ] Font sizes match the target (text should be readable at final printed size).
- [ ] Saved in the requested formats at the right DPI; file names are stable.
- [ ] Numbers in the figure match the student's data exactly.

## Output

1. One sentence on the chart type and colour roles chosen, and why.
2. One complete code block (style kit pieces + figure code), ready to paste into Colab.
3. If the code was run in the chat: the figure, plus any fixes made after the review checklist.
4. A short "to adjust" list: the two or three settings the student is most likely to change (figsize, y-limits, font size).

## Limits of the phone version

The original assumed a local Python setup and pointed to the figures4papers repository's example scripts (`figure_*` folders) as reference implementations; its helper functions were specified but not shipped. This version includes a working implementation of those helpers, runs the code only if the chat has a code tool, and otherwise gives Colab-ready code. The repository's demo scripts are not included.
