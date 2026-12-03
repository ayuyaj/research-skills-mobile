# Anti-patterns, typography and colour

## Anti-patterns: why they fail and the fix

| Anti-pattern | Why it fails | Fix |
|---|---|---|
| Pie chart | People compare angles and areas badly; slices of 28% and 32% look the same | Horizontal bar chart sorted by value |
| 3D effects | Perspective distorts sizes; back bars look smaller than equal front bars | Flat 2D only |
| Dual y-axes | Implies a link between two series; scales can be tuned to make any two lines look related | Two stacked charts sharing the x-axis (small multiples) |
| Legend box | Eyes shuttle between legend and data | Direct labels at the end of each line or on the bar |
| Heavy gridlines | Compete with the data; a "cage" around it | Remove, or horizontal-only at opacity 0.08–0.12 |
| Rainbow palette | No natural order; false boundaries; hard for colour-blind readers (about 8% of males) | Grey + one accent, or the 4-colour muted palette |
| Gauge / speedometer | Huge area for one number; no trend or comparison | One large number + sparkline + comparison text |
| Zebra-striped table | Stripes vibrate and become louder than the data | Whitespace + thin rules every 3–5 rows |
| Gradient fills | No information; harder to read heights | Solid flat colour |
| Rotated axis labels | Hard to read | Horizontal bars (flip axes) or abbreviate |
| Truncated y-axis on bars | A 2% change looks like a 50% swing | Start at zero, or show a clear axis break and say so |
| Decorative border | Pure chartjunk | Remove; let whitespace frame the chart |
| High-opacity area chart | Hides overlapping series, adds weight | Lines, or area at opacity 0.03–0.08 |
| Exploded pie slices | Even harder to compare | Bar chart |
| Markers on every point | Confetti on 50+ points hides the trend | No markers, or only at min, max, end |
| Thick axis lines | Draw attention from the data | 0.5–1px, or remove if ticks are enough |
| Hover-only information | Touch and keyboard users never see it | Tap, click or focus alternative |
| Missing text alternative | Invisible to screen-reader users | Alt text with the finding, or a data table |
| Colour as the only difference | Series indistinguishable for colour-blind readers | Add shape, dash pattern or direct label |
| Entrance animation | Delays reading; chartjunk in motion | Remove, or disable for reduced motion |
| Fixed pixel width | Overflows on phones | Percentage/viewBox width or breakpoints |

## What to look for in code

| Library | Pattern | Fix |
|---|---|---|
| matplotlib | `plt.pie(...)` | `plt.barh(...)` sorted |
| | `ax.legend()` | `ax.annotate()` at each line end |
| | `ax.grid(True)` | `ax.grid(False)` or `ax.grid(axis='y', alpha=0.1)` |
| | `facecolor('white')` | `'#fffff8'` |
| | `plt.xticks(rotation=45)` | `plt.barh()` or shorter labels |
| | default frame | remove top/right spines + range-frame |
| Plotly | `go.Pie` | `go.Bar(orientation='h')` |
| | `showlegend=True` | `False` + annotations at ends |
| | `showgrid=True` | `False` |
| | `plot_bgcolor='white'`, `template='plotly'` | `'#fffff8'`, the Tufte template |
| Chart.js | `type: 'pie'` / `'doughnut'` | `type: 'bar'`, `indexAxis: 'y'` |
| | `grid: { display: true }`, `border: { display: true }` | `false` |
| | `legend.display: true` | `false` + datalabels |
| | bright semi-transparent fills | `'rgba(102,102,102,0.8)'` grey |
| ECharts | `type: 'pie'` | horizontal `'bar'` |
| | `splitLine.show: true`, `legend.show: true`, `grid.borderWidth` | `false`, `false` + series labels, `grid: { show: false }` |
| | `areaStyle.opacity ≥ 0.3`, rainbow `visualMap` | remove or 0.05; single-hue ramp |
| Recharts | `<Legend />`, `<CartesianGrid />` | remove; `stroke="none"` |
| | `<PieChart>` | `<BarChart layout="vertical">` |
| | gradient `fill="url(#…)"`, loud `stroke` | `fill="#666"`; grey unless highlighted |
| | `yAxisId="right"` | two charts in a column |
| | `<Area fillOpacity={0.3+}>` | `<Line>` or `fillOpacity={0.05}` |
| Spreadsheet | default chart style | remove gridlines, legend, border; add data labels; grey fill + one accent |

## The "Can I remove it?" test

For each non-data element ask: "If I delete this, does the chart lose information?"
- Gridlines: usually no. Legend: no, if labelled directly. Axis title: sometimes no, if the title gives the units. Top/right borders: always no. Coloured background: always no. Tick marks: maybe; keep if needed for precise reading. Tooltip border/background: always no.
If the answer is no, remove it. If maybe, try without it.

## Typography

| Element | Font | Size | Colour (light / dark) |
|---|---|---|---|
| Chart title | ET Book, Palatino, Georgia, serif | 18–22px, weight 400 | `#111` / `#ddd` |
| Subtitle, caption | serif | 14–16px | `#666` / `#999` |
| Axis tick label | system-ui, sans-serif | 11–12px | `#999` / `#666` |
| Data label | serif | 12–14px | `#333` / `#bbb` |
| Annotation | serif italic | 12–13px | `#333` / `#bbb` |
| Tooltip | system-ui, sans-serif | 12–13px | `#333` / `#ccc` |
| Source note | system-ui, sans-serif | 10–11px | `#aaa` / `#555` |

Data labels must be at least as large as tick labels: the data comes first. ET Book is Tufte's own typeface; free stand-ins are EB Garamond, Palatino and Georgia. In tables, old-style figures (numbers with descenders, CSS `font-variant-numeric: oldstyle-nums`) are easier to scan.

## Full palettes

**Light:** background `#fffff8`; text `#111111`, `#666666`, `#999999`; axis `#cccccc`; grid `#eeeeee`; default series `#666666`; highlight `#e41a1c`.
**Dark:** background `#151515`; text `#dddddd`, `#999999`, `#666666`; axis `#444444`; grid `#333333`; default series `#999999`; highlight `#fc8d62`.
**Categorical (max 4):** `#4e79a7` steel blue, `#f28e2b` tangerine, `#e15759` coral, `#76b7b2` sage. More than 4 groups → small multiples, or group the smallest into "Other".
**Sequential (low → high):** `#f7fbff → #deebf7 → #c6dbef → #9ecae1 → #6baed6 → #3182bd → #08519c`
**Diverging:** negative `#e15759 → #f7c4c4 →` centre `#f0f0f0` `→ #c0ddd6 → #76b7b2` positive.

## Colour rules

1. Grey is the main colour; add colour only when it carries meaning.
2. At most 4 categorical colours.
3. Ghosting: fade secondary data to opacity 0.2–0.3; keep the main series at full opacity.
4. No rainbow or spectral palettes.
5. Smallest effective difference: make two things just distinguishable (dark grey vs mid grey), not screaming (red vs blue).
6. Greyscale test: the chart must still read when printed in black and white; direct labels make sure of it.
7. No loud colours over large areas; muted tones for fills, saturated colour only for small points of emphasis.
