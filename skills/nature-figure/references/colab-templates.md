# Code Templates (Python or R, runnable in Google Colab)

Starting points Claude adapts to the student's data. **Google Colab** (colab.research.google.com) runs Python in a browser, including on a phone, with nothing installed; upload a CSV with the folder icon on the left, then download the outputs the same way. For R, choose Runtime, Change runtime type, R in Colab, or use RStudio on a computer.

Rules for every script Claude writes:

- Use only the chosen backend (Python or R) for all plotting, previews and exports.
- Read the student's real data. Demo data only when asked, and labelled `DEMO DATA - NOT A RESULT` in the code and the figure.
- Keep every observation; any exclusion is explicit and prints counts before and after.
- Set the final size in millimetres, sizes in points, editable text, and export SVG + PDF + 600 dpi TIFF (or PNG).
- Colab usually has no Arial. The fallback (Liberation Sans, metrically the same as Arial, or DejaVu Sans) is fine for drafts; for the final version run it where Arial is installed, or upload an Arial font file the student is licensed to use and register it (shown below).

## Python (matplotlib)

### Cell 1: style and helpers

```python
import numpy as np
import pandas as pd
import matplotlib as mpl
import matplotlib.pyplot as plt
from matplotlib import font_manager

# Optional: register an uploaded font file (only one you are licensed to use)
# font_manager.fontManager.addfont("Arial.ttf")

mpl.rcParams.update({
    "font.family": "sans-serif",
    "font.sans-serif": ["Arial", "Helvetica", "Liberation Sans", "DejaVu Sans"],
    "font.size": 7,               # body text at final size
    "axes.labelsize": 7,
    "xtick.labelsize": 6,
    "ytick.labelsize": 6,
    "legend.fontsize": 6,
    "axes.linewidth": 0.6,
    "xtick.major.width": 0.6,
    "ytick.major.width": 0.6,
    "xtick.major.size": 2.5,
    "ytick.major.size": 2.5,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "legend.frameon": False,
    "svg.fonttype": "none",       # SVG text stays editable text
    "pdf.fonttype": 42,           # TrueType fonts embedded in PDF
})

MM = 1 / 25.4                     # inches per millimetre
SINGLE, DOUBLE = 89, 183          # Nature column widths in mm

def panel_label(ax, letter, dx_pt=-12, dy_pt=4):
    """Bold lowercase 8 pt label at a fixed point offset from the axes' top-left corner."""
    ax.annotate(letter, xy=(0, 1), xycoords="axes fraction",
                xytext=(dx_pt, dy_pt), textcoords="offset points",
                fontsize=8, fontweight="bold", ha="left", va="bottom")

def label_height(centres, spreads, margin_frac=0.05, ax=None):
    """Place annotations above the highest error bar instead of at a hard-coded y."""
    top = np.nanmax(np.asarray(centres) + np.asarray(spreads))
    span = (ax.get_ylim()[1] - ax.get_ylim()[0]) if ax is not None else abs(top)
    return top + margin_frac * span

def interp_increasing(x_new, xp, fp):
    """np.interp silently fails on decreasing xp: sort both arrays together and check."""
    xp, fp = np.asarray(xp, float), np.asarray(fp, float)
    order = np.argsort(xp)
    xp, fp = xp[order], fp[order]
    if np.any(np.diff(xp) <= 0):
        raise ValueError("xp has repeated values; interpolation is ambiguous")
    return np.interp(x_new, xp, fp)

def save_all(fig, stem):
    fig.savefig(f"{stem}.svg", bbox_inches="tight", pad_inches=0.01)
    fig.savefig(f"{stem}.pdf", bbox_inches="tight", pad_inches=0.01)
    fig.savefig(f"{stem}.tiff", dpi=600, bbox_inches="tight", pad_inches=0.01)
    print("Saved", stem + ".svg/.pdf/.tiff")
```

### Cell 2: load data with an explicit integrity record

```python
df = pd.read_csv("data.csv")          # columns, e.g.: group, unit_id, value
n_before = len(df)
missing = df["value"].isna().sum()
# Exclusion must be a stated decision, not a silent default:
df = df.dropna(subset=["value"])
print(f"Rows before: {n_before}, after removing {missing} missing values: {len(df)}")
print(df.groupby("group")["value"].describe())
```

### Cell 3: example two-panel figure (single column)

Panel a: mean ± SD with every replicate shown. Panel b: paired change per unit (use when the same units were measured in both conditions).

```python
order = ["Control", "Treated"]                     # use the student's exact labels
colors = {"Control": "#767676", "Treated": "#0F4D92"}

fig, axes = plt.subplots(1, 2, figsize=(SINGLE * MM, 45 * MM), layout="constrained")

# a: group means with replicates
ax = axes[0]
stats = df.groupby("group")["value"].agg(["mean", "std", "count"]).reindex(order)
x = np.arange(len(order))
ax.bar(x, stats["mean"], yerr=stats["std"], width=0.6, capsize=2,
       color=[colors[g] for g in order], edgecolor="black", linewidth=0.5,
       error_kw={"elinewidth": 0.6, "capthick": 0.6})
rng = np.random.default_rng(0)                    # jitter only, not data
for i, g in enumerate(order):
    v = df.loc[df["group"] == g, "value"]
    ax.scatter(i + rng.uniform(-0.12, 0.12, len(v)), v, s=6, color="black",
               linewidths=0, zorder=3)
ax.set_xticks(x, order)
ax.set_ylabel("Response (units)")
panel_label(ax, "a")

# b: paired differences (only if units are matched)
ax = axes[1]
wide = df.pivot(index="unit_id", columns="group", values="value").dropna()
for _, row in wide.iterrows():
    ax.plot([0, 1], [row[order[0]], row[order[1]]], color="#CFCECE", linewidth=0.6)
ax.plot([0, 1], wide[order].mean(), color="#0F4D92", linewidth=1.2, marker="o", markersize=3)
ax.set_xticks([0, 1], order)
ax.set_xlim(-0.3, 1.3)
ax.set_ylabel("Response (units)")
panel_label(ax, "b")
print("Paired units used:", len(wide))

save_all(fig, "figure1")
```

Legend facts to report from this code: centre = mean, error bars = SD, n = number of units per group (printed above), and the test the student chose (this template computes none).

### Cell 4 (optional): self-check of the rendered figure

Measures what the checklist asks for: text sizes, panel rectangles in points, and overlapping text. It cannot see maths-mode superscripts separately (check those by eye).

```python
from itertools import combinations
from matplotlib.text import Text

def audit(fig, tol_pt=1.5, floor_pt=5):
    fig.canvas.draw()
    r = fig.canvas.get_renderer()
    W, H = fig.get_size_inches() * 72
    print(f"Figure width: {W / 72 * 25.4:.1f} mm (target 89 or 183)")

    texts = [t for t in fig.findobj(Text) if t.get_visible() and t.get_text().strip()]
    small = [(t.get_text(), t.get_fontsize()) for t in texts if t.get_fontsize() < floor_pt]
    print("Text below floor:", small or "none")

    boxes = [(t.get_text(), t.get_window_extent(r)) for t in texts]
    hits = [(a, b) for (a, ba), (b, bb) in combinations(boxes, 2) if ba.overlaps(bb)]
    print("Overlapping text pairs:", hits or "none")

    fw, fh = fig.bbox.width, fig.bbox.height
    rects = []
    for i, ax in enumerate(fig.axes):
        bb = ax.get_window_extent(r)
        rects.append((i, bb.x0 / fw * W, (fh - bb.y1) / fh * H, bb.width / fw * W, bb.height / fh * H))
        print(f"axes {i}: left {rects[-1][1]:.1f} top {rects[-1][2]:.1f} "
              f"width {rects[-1][3]:.1f} height {rects[-1][4]:.1f} pt")

    # Same-row check: axes whose tops are within 20 pt are treated as one row
    rows = {}
    for rec in rects:
        rows.setdefault(round(rec[2] / 20), []).append(rec)
    for row in rows.values():
        if len(row) > 1:
            tops = [x[2] for x in row]; hs = [x[4] for x in row]
            ok = max(tops) - min(tops) <= tol_pt and max(hs) - min(hs) <= tol_pt
            print("Row", [x[0] for x in row], "top/height spread",
                  f"{max(tops)-min(tops):.2f}/{max(hs)-min(hs):.2f} pt", "PASS" if ok else "FIX")

audit(fig)
```

Colour bars and insets are also axes: leave them out of the row comparison when reading the output. Ask the student to paste the printed lines back for review.

### Other Python patterns

- **Heatmap cell text colour:** `lum = 0.299*r + 0.587*g + 0.114*b` from `cmap(norm(v))`; white text if `lum < 0.5`.
- **Z-score deviation heatmap:** `z = (t - t.mean(0)) / t.std(0)`, `imshow(z, cmap="RdBu_r", vmin=-2.5, vmax=2.5)`, colour-bar label "Z-score vs overall mean".
- **Rotated tick labels:** `plt.setp(ax.get_xticklabels(), rotation=45, ha="right", rotation_mode="anchor")`.
- **Log axis guard:** `n_bad = (v <= 0).sum()`; if `n_bad`, stop and decide with the student (report it, use a symlog axis, or a stated offset), never drop silently.
- **Ablation colours:** one RGB colour with alpha `np.linspace(0.2, 1.0, n)`.
- **Hero panel spanning two rows:** `fig.subplot_mosaic([["a", "b"], ["a", "c"]], width_ratios=[1.4, 1])`.

## R (ggplot2 + patchwork)

```r
# In Colab's R runtime, add any missing package once per session:
# install.packages(c("ggplot2", "patchwork", "svglite", "ragg"))
library(ggplot2)
library(patchwork)

theme_nature <- function(base_size = 6.5, family = "Arial") {
  theme_classic(base_size = base_size, base_family = family) +
    theme(
      line = element_line(linewidth = 0.35),
      axis.line = element_line(linewidth = 0.35),
      axis.ticks = element_line(linewidth = 0.35),
      axis.text = element_text(colour = "black", size = base_size - 0.5),
      legend.key.size = unit(2.5, "mm"),
      legend.background = element_blank(),
      plot.tag = element_text(size = 8, face = "bold"),
      plot.margin = margin(2, 2, 2, 2, "mm")
    )
}
# If Arial is missing, use family = "sans" for drafts and say so.

df <- read.csv("data.csv")                  # columns: group, unit_id, value
n_before <- nrow(df); df <- df[!is.na(df$value), ]
cat("Rows before:", n_before, "after removing missing values:", nrow(df), "\n")

summ <- aggregate(value ~ group, df, function(v) c(mean = mean(v), sd = sd(v), n = length(v)))
summ <- do.call(data.frame, summ)

p_a <- ggplot(summ, aes(group, value.mean, fill = group)) +
  geom_col(width = 0.6, colour = "black", linewidth = 0.25) +
  geom_errorbar(aes(ymin = value.mean - value.sd, ymax = value.mean + value.sd),
                width = 0.2, linewidth = 0.3) +
  geom_jitter(data = df, aes(group, value), inherit.aes = FALSE,
              width = 0.12, height = 0, size = 0.5) +
  scale_fill_manual(values = c(Control = "#767676", Treated = "#0F4D92"), guide = "none") +
  labs(x = NULL, y = "Response (units)") + theme_nature()

p_b <- ggplot(df, aes(group, value, group = unit_id)) +
  geom_line(colour = "#CFCECE", linewidth = 0.3) +
  labs(x = NULL, y = "Response (units)") + theme_nature()

fig <- (p_a | p_b) + plot_annotation(tag_levels = "a")

w_mm <- 89; h_mm <- 45
svglite::svglite("figure1.svg", width = w_mm / 25.4, height = h_mm / 25.4); print(fig); dev.off()
grDevices::cairo_pdf("figure1.pdf", width = w_mm / 25.4, height = h_mm / 25.4, family = "Arial"); print(fig); dev.off()
ragg::agg_tiff("figure1.tiff", width = w_mm / 25.4, height = h_mm / 25.4, units = "in", res = 600); print(fig); dev.off()
```

R notes: `ggrepel` for direct labels without overlaps; `ComplexHeatmap` for annotated heatmaps; never use `rainbow()` palettes; for rotated axis text use `element_text(angle = 45, hjust = 1, vjust = 1)`; set `breaks` explicitly for round tick steps.

## After running

Ask the student to paste any error message or a screenshot of the figure, and (for Python) the output of the self-check cell. Then run the QA checklist and the panel audit from [design-and-qa.md](design-and-qa.md).
