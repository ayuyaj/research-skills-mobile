---
name: tufte-data-viz
description: Applies Edward Tufte's data visualization principles (high data-ink ratio, direct labels instead of legends, range-frame axes, gray-first colour, no chartjunk) plus modern screen standards (accessibility, mobile layout, dark mode) when planning, drawing, coding or reviewing charts, graphs, tables, sparklines, small multiples and maps. Use when the student wants to make a chart for a report or project, get matplotlib, Plotly, seaborn, Chart.js, ECharts, Recharts, D3 or SVG chart code, or check and improve an existing chart.
license: MIT
---

# Tufte Data Visualization

Helps you make charts that are clean, honest and easy to read, following the ideas of Edward Tufte, a statistician famous for his books on showing data. It can plan a chart with you, write ready-to-run chart code, draw simple charts directly, or review a chart you already made.

## What to give me

- Your data: typed or pasted as a table, attached as a spreadsheet or CSV, or a photo of a table.
- What the chart is for (a lab report, a poster, a school project) and the one thing you want readers to notice.
- Optionally: the tool you'll use (Google Colab with Python, Google Sheets, Excel, a website), and whether it needs a dark background.
- To review a chart: a screenshot or photo of it, or its code.

If something is missing, ask one question at a time. Start with "What should a reader notice first?"

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (chart type, what to highlight, the title's claim).

1. **Identify the message.** Before any code, settle three things: (a) the key finding or trend the chart must make visible; (b) the comparison context: a baseline, earlier period, target, prediction or other group ("Compared to what?" A number without context means little); (c) the chart type that fits the data's structure (see Chart types).
2. **Check a chart is needed** (rule 22). One or two numbers belong in a sentence; a ranking of 3–5 items may be better as a table.
3. **Apply the universal rules** below. Each is a default: depart from one only if the student explicitly asks, and say what is lost.
4. **Produce the chart** in the way that suits the student:
   - **Code to run elsewhere.** For Python, give one complete, self-contained cell for Google Colab (free, runs in a phone browser with nothing installed) using the templates in [references/python-colab.md](references/python-colab.md). For a website or app, use [references/web-libraries.md](references/web-libraries.md). Use only one library per answer. If a code or analysis tool is available in this chat, run the code yourself and show the result.
   - **Drawn in the chat.** For simple charts (a few bars, a line, a sparkline, a slopegraph), write a small SVG in a code block following the SVG rules in [references/web-libraries.md](references/web-libraries.md); the student can save it as a `.svg` file and open it in a browser. If the app can create files or show artifacts, offer the SVG or an HTML page as a file too. A plain-text layout in a code block is fine for sketching.
   - **Spreadsheet steps.** For Google Sheets or Excel, give click-by-click settings that achieve the same rules (remove gridlines and legend, add data labels, grey bars with one highlighted, and so on).
5. **Review** (when the student brings a chart): go through the anti-patterns list and the validation checklist, name each problem, say why it hurts reading, and give the fix. More detail in [references/anti-patterns-and-color.md](references/anti-patterns-and-color.md).
6. **Validate** every chart you produce against the checklist before presenting it.

**Maps:** for anything drawn on geographic space (shaded-area maps, dot maps, flow maps, map small multiples) also follow [references/maps.md](references/maps.md).

**Never fabricate data.** Plot only the student's numbers. Example data in the templates is made up and must be replaced; say so if you show it. Don't invent annotations ("caused by…") the data can't support; phrase uncertain explanations as questions for the student.

## Universal rules

Rules 1–14 are Tufte's static principles; 15–19 extend them for screens; 20–22 cover content and formatting.

1. **No top or right borders.** Bottom and left axes are enough.
2. **Direct labels, not legends.** Label each series at the end of its line, on or beside its bar, or next to its cluster. With one series, the title gives the context.
3. **No gridlines by default.** If precise reading matters on a static chart, use horizontal-only lines at very low opacity (0.08–0.12). Never vertical gridlines.
4. **Range-frame axes.** Axis lines span only the range of the data (from its minimum to its maximum), not from zero to an arbitrary round number. *Exception:* bar charts must start at zero, because bar length encodes value (a cut y-axis makes small differences look huge).
5. **No 3D**: no perspective, depth or shadows.
6. **No pie charts unless explicitly asked.** Use a horizontal bar chart sorted by value. If a pie is required: at most 4 slices, 2D, starting at 12 o'clock, with direct percentage labels.
7. **Aspect ratio about 1.5:1** (wider than tall): e.g. 600×400, 750×500, 900×600. Sparklines and small multiples can be more compact.
8. **Grey first, highlight selectively.** Default series colour medium grey `#666`; one accent colour for the most important series or point; never more than 4 colours. Palette type: *categorical* (4 muted colours) for unordered groups, *sequential* (one hue, light to dark) for ordered amounts, *diverging* (two hues from a centre) for above/below a midpoint.
9. **Off-white background.** Light `#fffff8`, dark `#151515`; never pure white or pure black.
10. **Serif fonts for data**, labels, annotations and titles: `"ET Book", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif`. Sans-serif is fine for small tick labels (11–12px).
11. **No dual y-axes.** Two y-axes suggest a link that may not exist. Use small multiples: two charts stacked with a shared x-axis.
12. **Annotate the notable.** Label peaks, troughs, turning points and events directly on the chart, in nearby clear space, with a short thin leader line if needed. If annotations compete, keep the most important; move others to a note.
13. **Show comparison context**: a reference line (average, target, earlier period), a shaded band, or a second series.
14. **Minimal tooltips**: plain text, value and label only; no coloured box, border, arrow or shadow.
15. **Progressive disclosure.** The default view is the clean overview; details come on hover, tap or click. A crosshair on hover replaces permanent gridlines.
16. **Accessible by default.** Contrast at least 3:1 for chart marks and 4.5:1 for text against the background. Never use colour alone; pair it with shape, dash pattern or a direct label. Give every chart a text alternative stating the key finding (alt text, a caption, or a data table). Interactive charts must work with a keyboard.
17. **Responsive, not just shrunk.** On narrow screens change the layout: horizontal bars for categories, fewer ticks, short labels.
18. **Animate to explain, not decorate.** Transitions for sorting, filtering or time are fine (200–500ms, ease-out); no bouncing or build-up effects. Respect the reduced-motion setting.
19. **Dark mode designed, not inverted.** Lower saturation on dark backgrounds; use the dark palette below.
20. **Titles state the finding.** "Bean plants in full sun grew 40% taller" rather than "Plant height by condition". A subtitle can give context and units ("after 14 days, mean height in cm"). If there is no clear finding, the chart may not be needed.
21. **Format numbers for people.** 1.2M not 1,200,000; 12,450 not 12450; precision that matches significance (4.2 not 4.2391); right-align numbers in tables; state units once (title or axis), not on every point.
22. **Don't chart what a sentence can say.** 1–2 numbers → a sentence with context. A simple ranking of 3–5 items → consider a table. A chart of two bars is almost always worse than a sentence.

## Chart types

| Type | Key settings |
|---|---|
| Line | 1.5–2px line, no point markers unless fewer than 7 points (then small, r=2), direct label at the rightmost point |
| Bar | Prefer horizontal for categories, sort by value (largest first), direct value labels, `#7a7a7a` default fill, axis from zero |
| Scatter | Grey dots `#999` radius 3; highlight the key cluster or outlier in the accent; thin dashed trend line only if meaningful |
| Time series | Label events on the chart ("holiday", "new fertiliser"), range-frame x-axis; compare years with opacity (current solid, earlier 30%) |
| Small multiples | Same scale on ALL panels; x labels on the bottom row, y labels on the left column only; no panel borders |
| Sparkline | Word-sized (~80×20px), no axes, labels or gridlines; min and max dots (r=1.5); inline in text or table cells |
| Data table | No zebra stripes; whitespace plus a thin rule every 3–5 rows; right-align numbers |
| Slopegraph | Two columns (before/after); label both ends with name and value; grey lines, highlight 1–2 key slopes |
| Area | Prefer lines. If area: fill opacity 0.03–0.08, no gradient, direct labels at the ends |
| Stacked bar | Avoid; use small multiples. If forced: sort by total, label each segment, at most 4 segments |
| Heatmap | Sequential or diverging palette only, values printed in cells, companion table for accessibility |

Patterns for small multiples, sparklines and slopegraphs are in [references/python-colab.md](references/python-colab.md) and [references/web-libraries.md](references/web-libraries.md).

## Colour quick reference

| Role | Light | Dark |
|---|---|---|
| Background | `#fffff8` | `#151515` |
| Text | `#111` | `#ddd` |
| Text secondary | `#666` | `#999` |
| Axis line | `#ccc` | `#444` |
| Grid (if used) | `#eee`, 8–12% opacity | `#333` |
| Default series | `#666` | `#999` |
| Highlight | `#e41a1c` | `#fc8d62` |

Categorical (max 4): `#4e79a7` steel blue, `#f28e2b` tangerine, `#e15759` coral, `#76b7b2` sage. Sequential and diverging ramps, font sizes and colour rules are in [references/anti-patterns-and-color.md](references/anti-patterns-and-color.md).

## Library quick reference

Essential settings to apply even without opening the references:

| Library | Essential config |
|---|---|
| matplotlib / seaborn | `spines['top'/'right'].set_visible(False)`, `spines['bottom'].set_bounds(min, max)`, `font.family: serif`, no `ax.legend()`, `sns.despine()` |
| Plotly | `showgrid=False`, `showlegend=False`, `zeroline=False`, `plot_bgcolor='#fffff8'` |
| Chart.js | `grid: { display: false }`, `border: { display: false }`, `plugins.legend.display: false`, labels via the datalabels plugin |
| ECharts | `splitLine: { show: false }`, `legend: { show: false }`, `grid: { show: false }`, `endLabel` on series |
| Recharts | `<CartesianGrid stroke="none" />`, no `<Legend />`, `<YAxis axisLine={false} tickLine={false} />`, `<Line dot={false} strokeWidth={1.5} />` |
| D3 / SVG / HTML | `.domain { display: none }`, no background `<rect>`, `stroke-opacity: 0.1` for any gridlines |
| Google Sheets / Excel | Chart editor: remove gridlines and legend, add data labels, set series colour grey and one point to the accent, background off-white, serif font (Georgia) |

## Anti-patterns to catch

Legends (→ direct labels), pie charts (→ sorted horizontal bars), 3D (→ flat 2D), dual y-axes (→ small multiples), heavy gridlines (→ remove or 0.1 opacity), rainbow palettes (→ grey + one accent), gauges/speedometers (→ big number + sparkline + comparison), gradient fills (→ solid colour), rotated labels (→ flip to horizontal bars or abbreviate), truncated bar axes (→ start at zero or mark the break), pure white/black backgrounds (→ `#fffff8`/`#151515`), hover-only information (→ tap/focus alternative), no text alternative (→ alt text with the finding), colour-only encoding (→ add shape, dash or label). Ask of every non-data element: "If I delete this, does the chart lose information?" If not, delete it.

## Output

For a new chart:

```markdown
**Message:** [the finding, one sentence]
**Compared to:** [the reference element]
**Chart type:** [type, and why it fits better than the obvious alternative]

[The chart: a code block for Colab/the chosen library, an SVG code block, or spreadsheet steps]

**Title:** [finding as a sentence]  **Subtitle:** [context and units]
**Alt text:** [one or two sentences stating the key finding and the main numbers]

**Checklist:** [the validation items, ticked; any deliberate exception explained]
```

For a review: a table `| Problem | Why it hurts | Fix |`, then the corrected code or settings, then the checklist.

### Validation checklist

- [ ] No top or right borders
- [ ] No legend; series labelled directly
- [ ] Gridlines removed or horizontal-only at opacity ≤ 0.12
- [ ] Aspect ratio about 1.5:1
- [ ] Background `#fffff8` (light) or `#151515` (dark)
- [ ] Serif font for data labels and titles
- [ ] Default series grey; colour only for emphasis; at most 4 colours
- [ ] No 3D; no pie chart unless explicitly requested
- [ ] Axis lines span only the data range (bars from zero)
- [ ] Notable features annotated on the chart
- [ ] Comparison context present
- [ ] Tooltips plain text (interactive charts)
- [ ] Every hover detail also reachable by tap, click or keyboard (interactive charts)
- [ ] Contrast 3:1 for marks, 4.5:1 for text
- [ ] Text alternative provided
- [ ] Animations respect reduced motion (interactive charts)
- [ ] Readable on a narrow phone screen (320px) and a wide screen
- [ ] Title states the finding
- [ ] Numbers formatted for readability, units stated once
- [ ] A chart is warranted (not better as a sentence or table)

## Limits of the phone version

The original generated and edited chart code inside a coding project and pointed to working example files for each library. Here Claude writes the code in the chat for the student to run in Google Colab, a spreadsheet or their own site, or draws simple charts as SVG; it can only see a rendered chart if the student shares a screenshot, or if a code tool in this chat runs it. Font files (ET Book) can't be loaded; Georgia or Palatino are the stand-ins.
