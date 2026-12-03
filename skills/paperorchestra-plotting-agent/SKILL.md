---
name: paperorchestra-plotting-agent
description: Plans and produces publication-quality figures for a research paper or report from a figure plan and the student's experiment data, writing ready-to-run matplotlib code for each chart or concept diagram, critiquing rendered figures against a quality checklist, writing context-aware captions, and checking that every figure has a sound caption. Use when the student asks to make the figures or plots for a paper, turn an experiment log or results table into charts, draw a method overview diagram, or improve or caption figures they already have.
license: MIT
---

# Paper Figure Maker

Helps you turn your results and method into clean, honest figures for a paper or report: it plans each figure, writes the plotting code, checks the result against a quality checklist, and writes a caption for it.

This is Step 2 of a five-step paper-writing method (outline, figures, literature review, section writing, refinement) from the PaperOrchestra paper (Song et al., 2026, arXiv:2604.05018).

## What to give me

1. **The figure plan.** Ideally the `plotting_plan` from a paper outline: for each figure a `figure_id`, `title`, `plot_type` (`plot` or `diagram`), `data_source`, `objective` and `aspect_ratio`. If there is no plan, describe the figures you want and we will write the six fields together.
2. **The data.** The experiment log or results tables (pasted, attached as a file, or a photo of a table), and for diagrams the method description (the idea).
3. **Optional:** the section text or outline bullets where each figure will appear (for captions), and any figures you already have (attach images) that only need checking and captioning.

Ask for missing inputs one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (chart type, which numbers to show, colours, wording of the caption).

Work through the figures one at a time. For each `figure_id`:

### 1. Read the figure spec

Confirm the six fields. If `aspect_ratio` is not one of `1:1`, `1:4`, `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, ask the student to pick one. If a `plot` objective does not name a chart type, agree one.

### 2. Pick a pattern (few-shot planning)

Choose the matching recipe from [references/chart-patterns.md](references/chart-patterns.md):
- plots: line chart (training curves, change over time), grouped bar (methods across metrics), radar (several scores at once), stacked bar (win/tie/loss shares), heatmap (ablation grid: a table of results for combinations of settings), multi-panel, scatter;
- diagrams: block diagram (boxes and arrows), pipeline or flowchart, algorithm-as-graph.

Explain why that chart type fits the objective.

### 3. Extract the data

Take numbers only from the source named in `data_source` (`experimental_log.md` = the experiment log, `idea.md` = the method description, `both`). Show the exact data table you will plot and ask the student to confirm it. **Never invent, round away, or "fill in" values, axes, baselines or trends.** If a number is missing, leave it out and say so.

### 4. Visual planning

Decide axes, units, series, colours, legend position and title. Convert the aspect ratio to a figure size with the table in [references/chart-patterns.md](references/chart-patterns.md) (always 300 DPI, meaning 300 dots per inch, the usual print-quality minimum).

### 5. Render

Write one complete, self-contained Python script using matplotlib (a standard plotting library) that:
- applies the global academic style and the muted palette from the reference;
- puts the confirmed data directly in the script;
- uses the exact figure size for the aspect ratio and saves `<figure_id>.png` at 300 DPI with `bbox_inches='tight'`;
- hides the top and right spines (the frame lines) for plots, and uses `axis('off')` for diagrams;
- calls `plt.close()` after saving.

If a code or analysis tool is available in this chat, run the script and show the image. Otherwise give the script in a fenced `python` block and tell the student they can run it free in a phone browser with Google Colab (new notebook, paste, run; the PNG appears in the Files panel). For diagrams, you may also give a quick Mermaid sketch (a text diagram format many apps preview) to agree the layout before the final matplotlib version.

### 6. Critique loop (only when the image can be seen)

If the rendered image is visible (from the code tool, or the student uploads a screenshot or photo), check it against the objective and this list:

| Issue | Signal |
|---|---|
| Mislabelled or missing axes | Numeric ticks with no axis label |
| Illegible text | Font under about 6 pt; overlapping tick labels |
| Colour clash | Two neighbouring series hard to tell apart in print |
| Missing legend | More than one series and no legend |
| Overlapping legend | Legend covers data |
| Misleading scaling | Bar chart y-axis not starting at 0; log scale not stated |
| Cropped content | Title or labels cut off |
| Missing units | Numeric axis label without units |
| Decorative noise | Shadows, gradients, 3D effects |
| Unsupported claim | The figure shows a trend that is not in the source data |

If anything fires, fix the script and render again. Stop after 3 rounds per figure. If nothing can be seen, skip this step and say so.

### 7. Caption

Write the caption from four inputs: the **section** it belongs to (e.g. Methods, Results), the **section text** or outline bullets around it, the **figure intent** (the `objective`), and a **1–2 sentence factual description** of what the finished figure actually shows (from the critique, or from the script if the image was not seen). Rules:
- concise and informative, usable directly in an academic paper;
- **no "Figure X:" or "Caption X:" prefix** (the document numbers figures itself);
- plain text, no markdown (no bold or italics);
- states what is plotted, on what axes or measures, and what the reader should conclude, only as far as the data supports.

### Hard rules

- 300 DPI and the exact aspect ratio for every figure.
- Muted academic colours only, never the bright library defaults; never colour as the only signal in a diagram (add a label or shape).
- No 3D charts, no pie charts, no decorative visuals, no clip-art or emoji.
- Every figure gets a caption; no caption invented for a figure that does not exist.
- Never describe data you did not plot.

### Existing figures

If the student already has a figure for a `figure_id`, keep it as it is, run the critique on it if they attach it, and still write a caption. Only generate figures that have no existing version.

### 8. Final figure check (before the student writes the paper)

Apply this checklist to the whole set (it replaces the original figure linter):

Errors (must fix):
- [ ] Every figure has a caption, and every caption belongs to a figure that exists.
- [ ] No caption is empty.
- [ ] No figure is narrower than 600 pixels (too small to print). Width in pixels = figure width in inches × DPI.

Warnings (tell the student):
- [ ] Width under 1000 pixels (below about 300 DPI at single-column width).
- [ ] Aspect ratio more extreme than 4:1 either way (illegible once scaled to column width).
- [ ] A caption that starts with "Figure N" or "Fig."
- [ ] A caption under 8 words.
- [ ] No figure in the set is an architecture, pipeline, overview, framework, system, workflow or schematic figure (readers then have to rebuild the method from prose).

If the student pastes their draft paper, also check that every figure is used in it (for LaTeX, an `\includegraphics{...}` per `figure_id`) and that it references no figure file that does not exist.

## Output

For each figure:

```markdown
### fig_example_id: Title
**Spec:** plot | experimental_log.md | 5:4 | Grouped Bar Chart
**Data used:** (small markdown table of the exact values)
**Code:** (fenced python block, or "rendered above")
**Critique:** issues found and fixed, or "not seen, skipped"
**Caption:** plain-text caption
```

Then all captions as one JSON block keyed by `figure_id`:

```json
{
  "fig_main_results": "Comparison of three temporal-attention variants on the Ref-AVS Seen split. Bars show Jaccard index; error bars are 95% confidence intervals over five seeds.",
  "fig_framework_overview": "Overview of the proposed pipeline. Raw video frames flow into the frozen encoder; aligned audio cues are projected through the fusion layer before being injected into the mask decoder."
}
```

End with the final figure check: "N captions, N errors, N warnings" and one line per finding as `ERROR|WARN [code] figure_id: message`, using codes such as `missing-caption`, `orphan-caption`, `empty-caption`, `unusable-resolution`, `low-resolution`, `extreme-aspect`, `self-numbered-caption`, `thin-caption`, `no-pipeline-figure`, `unused-figure`, `missing-file`.

If the app can create files, offer the PNGs or a captions file as downloads; the chat version is always enough.

## Limits of the phone version

The original ran matplotlib and graphviz locally, optionally called the PaperBanana image-generation pipeline (needing a cloned repo and a Gemini or OpenRouter API key), re-read its own PNGs with a vision model, and ran a Python linter that read PNG headers and the LaTeX draft from disk. Here Claude writes the code for the student to run (or runs it if a code tool is on), critiques images the student shares, and applies the linter's checks as a checklist. PaperBanana is not available.
