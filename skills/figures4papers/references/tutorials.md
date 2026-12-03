# Tutorials: end-to-end publication figures

Each tutorial assumes the [style kit](style-kit.md) cell has been run first. Data values below are illustrative placeholders; replace them with the student's real numbers. Never present placeholder numbers as results.

If the venue, approximate size or export formats are missing and would change the layout or DPI, ask before locking them in.

---

## Tutorial 1: Grouped bar chart

**Goal:** several series compared on the same categories (metrics, conditions, tasks), optional value labels, exported to PNG and PDF.

Checklist:
- [ ] Data: one shared category list; one numeric list per series, each aligned with the categories; one legend label per series.
- [ ] Style: `FigureStyle(font_size=24, axes_linewidth=3)` for a large panel.
- [ ] Widen `figsize` when there are many categories.
- [ ] Colours by role: blue = the student's method, green = improvements, red = baselines.
- [ ] Tighten y-limits to the data range.
- [ ] Export with `finalize_figure(..., formats=["png", "pdf"], dpi=300)`.

```python
apply_publication_style(FigureStyle(font_size=24, axes_linewidth=3))
fig, ax = plt.subplots(figsize=(16, 5))

categories = ["Metric A", "Metric B", "Metric C", "Metric D"]   # length K
series = [                                                       # one list per series
    [0.92, 0.88, 0.85, 0.90],
    [0.85, 0.82, 0.88, 0.84],
    [0.78, 0.80, 0.82, 0.79],
]
labels = ["Ours", "Baseline X", "Baseline Y"]
make_grouped_bar(ax, categories, series, labels, ylabel="Score",
                 colors=[PALETTE["blue_main"], PALETTE["green_3"], PALETTE["red_strong"]],
                 annotate=True)
ax.set_ylim(0.7, 1.0)
finalize_figure(fig, "figures/method_comparison", formats=["png", "pdf"], dpi=300, show=True)
```

---

## Tutorial 2: Multi-panel trends with a legend-only panel

**Goal:** two trend panels (e.g. training and validation curves) and a third panel used only for the legend, so no legend covers data.

Checklist:
- [ ] Apply style; create 1×3 subplots (or 2×2 with the last axis for the legend).
- [ ] Plot trends on the data panels; collect handles and labels from one of them.
- [ ] Turn the last axis off and draw the legend there.
- [ ] Set y-limits and titles on data panels; keep fonts and line widths identical across panels.

```python
apply_publication_style(FigureStyle(font_size=14, axes_linewidth=2))
fig, axes = create_subplots(1, 3, figsize=(14, 4))

x = np.linspace(0, 10, 50)
y1 = 0.5 + 0.4 * (1 - np.exp(-x / 3))
y2 = 0.45 + 0.35 * (1 - np.exp(-x / 4))
make_trend(axes[0], x, [y1, y2], ["Model A", "Model B"], ylabel="Accuracy", xlabel="Step")
axes[0].set_title("Training")
make_trend(axes[1], x, [y1 * 1.02, y2 * 1.01], ["Model A", "Model B"], ylabel="Accuracy", xlabel="Step")
axes[1].set_title("Validation")

handles, leg_labels = axes[0].get_legend_handles_labels()
axes[2].set_axis_off()
axes[2].legend(handles, leg_labels, loc="center")

finalize_figure(fig, "figures/trends", formats=["png", "pdf"], dpi=300, layout_pad=1, show=True)
```

For an uncertainty band, pass `y_err=[err1, err2]` (e.g. standard deviation over runs) to `make_trend`.

---

## Tutorial 3: Heatmap with labels and colourbar

**Goal:** a correlation or score matrix with row and column labels and a labelled colourbar.

```python
apply_publication_style(FigureStyle(font_size=12, axes_linewidth=2))
fig, ax = plt.subplots(figsize=(8, 6))
rng = np.random.default_rng(42)
matrix = rng.random((5, 5))
matrix = (matrix + matrix.T) / 2            # symmetric placeholder
names = [f"F{i+1}" for i in range(5)]
make_heatmap(ax, matrix, x_labels=names, y_labels=names, cmap="magma",
             cbar_label="Correlation", annotate=True)
finalize_figure(fig, "figures/heatmap", formats=["png", "pdf"], dpi=300, show=True)
```

For correlations, which run from −1 to 1, a diverging colour map centred on 0 (e.g. `cmap="RdBu_r"` with `im.set_clim(-1, 1)`) is easier to read than magma.

---

## Other chart types

- **Ablation bars**: one colour (e.g. `blue_secondary`) with alpha rising from 0.2 to 1.0 as the method becomes more complete; or the same colour with different hatches (`'/'`, `'\\'`, `'.'`).
- **Radar / polar comparisons**: `fig.add_subplot(projection="polar")`; keep the number of series readable at print size and use the same line widths and label discipline as line charts.
- **Scatter-heavy or schematic panels**: lower alpha and muted fills for dense points; saturated warm accents with arrows for the relationships that matter; remove ticks on conceptual diagrams; `make_sphere_illustration` for a 3-D-looking sphere.
- **Ultra-wide multi-metric rows**: `figsize=(28, 6)` up to `(45, 12)`, one panel per metric, x-tick labels hidden and methods identified by the legend, plus a legend-only panel.
