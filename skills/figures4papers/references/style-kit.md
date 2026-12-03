# Style kit: constants, style and helper functions

A self-contained implementation of the house-style API. Paste it as the first code cell (Google Colab, Jupyter, or any Python with matplotlib and numpy), then use the helpers in the tutorials. When writing code for the student, include only the helpers the figure needs.

```python
from dataclasses import dataclass
from pathlib import Path

import numpy as np
import matplotlib.pyplot as plt

# ---------------------------------------------------------------- constants
PALETTE = {
    "blue_main": "#0F4D92", "blue_secondary": "#3775BA",
    "green_1": "#DDF3DE", "green_2": "#AADCA9", "green_3": "#8BCF8B",
    "red_1": "#F6CFCB", "red_2": "#E9A6A1", "red_strong": "#B64342",
    "neutral": "#CFCECE", "highlight": "#FFD700",
    "teal": "#42949E", "violet": "#9A4D8E",
}
# Extra neutrals and accents seen in the source figures:
GREYS = {"grey_mid": "#767676", "grey_dark": "#4D4D4D", "grey_black": "#272727"}
ACCENTS = {"magenta": "#EA84DD"}

DEFAULT_COLORS = [PALETTE[k] for k in
                  ("blue_main", "green_3", "red_strong", "teal", "violet", "neutral")]

SUPPORTED_FORMATS = {"pdf", "svg", "eps", "png", "jpg", "jpeg", "tif", "tiff"}

# ---------------------------------------------------------------- style
@dataclass(frozen=True)
class FigureStyle:
    font_size: int = 16            # 24 for large bar panels, 15-16 for compact plots
    axes_linewidth: float = 2.5    # 3 for big bars, 2 for compact
    use_tex: bool = False          # True only if LaTeX is installed and math labels need it
    font_family: tuple = ("Arial", "Helvetica", "DejaVu Sans", "sans-serif")


def apply_publication_style(style=None):
    """Top/right spines off, frameless legend, sans fonts, editable vector text."""
    style = style or FigureStyle()
    plt.rcParams.update({
        "font.family": "sans-serif",
        "font.sans-serif": list(style.font_family),
        "font.size": style.font_size,
        "axes.spines.right": False,
        "axes.spines.top": False,
        "axes.linewidth": style.axes_linewidth,
        "legend.frameon": False,
        "svg.fonttype": "none",    # keep text editable in SVG
        "pdf.fonttype": 42,        # embed TrueType so text stays editable in PDF
        "ps.fonttype": 42,
        "text.usetex": style.use_tex,
    })


def create_subplots(nrows=1, ncols=1, figsize=None, **kwargs):
    """Return (fig, axes) with axes always a flat 1-D array."""
    fig, axes = plt.subplots(nrows, ncols, figsize=figsize, squeeze=False, **kwargs)
    return fig, axes.ravel()


def finalize_figure(fig, out_path, formats=None, dpi=300, close=True, pad=0.05,
                    layout_pad=2, show=False, **kwargs):
    """tight_layout, then save to one or more formats. Returns the saved paths.

    formats=None -> use the extension of out_path, or pdf/svg/eps if it has none.
    dpi: 300 standard, 600 for very dense bar panels.
    show=True displays the figure (e.g. in Colab) before it is closed.
    """
    out = Path(out_path)
    if formats is None:
        formats = [out.suffix.lstrip(".")] if out.suffix else ["pdf", "svg", "eps"]
    formats = [f.lower().lstrip(".") for f in formats]
    bad = [f for f in formats if f not in SUPPORTED_FORMATS]
    if bad:
        raise ValueError(f"Unsupported format(s) {bad}; use {sorted(SUPPORTED_FORMATS)}")
    stem = out.with_suffix("") if out.suffix else out
    stem.parent.mkdir(parents=True, exist_ok=True)
    fig.tight_layout(pad=layout_pad)
    saved = []
    for fmt in formats:
        path = stem.with_suffix("." + fmt)
        fig.savefig(path, dpi=dpi, bbox_inches="tight", pad_inches=pad,
                    facecolor="white", **kwargs)
        saved.append(path)
    if show:
        plt.show()
    elif close:
        plt.close(fig)
    return saved

# ---------------------------------------------------------------- helpers
def _as_2d(series):
    arr = np.asarray(series, dtype=float)
    if arr.ndim == 1:
        arr = arr[None, :]
    if arr.ndim != 2:
        raise ValueError("series must be a list of 1-D sequences")
    return arr


def annotate_bars(ax, bars, fmt="{:.2f}", fontsize=None, padding=3):
    """Print each bar's value above it (default size: 60% of the base font)."""
    if fontsize is None:
        fontsize = 0.6 * plt.rcParams["font.size"]
    ax.bar_label(bars, labels=[fmt.format(v) for v in bars.datavalues],
                 fontsize=fontsize, padding=padding)


def make_grouped_bar(ax, categories, series, labels, ylabel="Value", colors=None,
                     annotate=False, hatches=None, edgecolor="black", linewidth=1.5,
                     legend_outside=True):
    """Grouped bars: one group per category, one bar per series.
    series: list of arrays, one per series, each the same length as categories.
    Returns the last BarContainer."""
    data = _as_2d(series)
    n_series, n_cat = data.shape
    if n_cat != len(categories):
        raise ValueError(f"len(categories)={len(categories)} but series have {n_cat} columns")
    if len(labels) != n_series:
        raise ValueError(f"{len(labels)} labels for {n_series} series")
    colors = colors or DEFAULT_COLORS
    x = np.arange(n_cat)
    width = 0.8 / n_series
    bars = None
    for i, (row, lab) in enumerate(zip(data, labels)):
        offset = (i - (n_series - 1) / 2) * width
        bars = ax.bar(x + offset, row, width, label=lab,
                      color=colors[i % len(colors)], edgecolor=edgecolor,
                      linewidth=linewidth,
                      hatch=(hatches[i] if hatches else None))
        if annotate:
            annotate_bars(ax, bars)
    ax.set_xticks(x)
    ax.set_xticklabels(categories)
    ax.set_ylabel(ylabel)
    if legend_outside:   # keep the legend off the data
        ax.legend(loc="upper left", bbox_to_anchor=(1.01, 1.0))
    else:
        ax.legend()
    return bars


def make_trend(ax, x, y_series, labels, colors=None, ylabel=None, xlabel=None,
               show_shadow=True, y_err=None, linewidth=2.5, alpha=0.9):
    """Several lines on one axis (keep to 2-4). If show_shadow and y_err are given,
    draws a shaded band of +/- y_err around each line."""
    x = np.asarray(x, dtype=float)
    colors = colors or DEFAULT_COLORS
    for i, (y, lab) in enumerate(zip(y_series, labels)):
        y = np.asarray(y, dtype=float)
        if y.shape != x.shape:
            raise ValueError(f"series {lab!r} has length {len(y)}, x has {len(x)}")
        c = colors[i % len(colors)]
        ax.plot(x, y, label=lab, color=c, linewidth=linewidth, alpha=alpha)
        if show_shadow and y_err is not None:
            e = np.asarray(y_err[i], dtype=float)
            ax.fill_between(x, y - e, y + e, color=c, alpha=0.2, linewidth=0)
    if ylabel:
        ax.set_ylabel(ylabel)
    if xlabel:
        ax.set_xlabel(xlabel)


def make_heatmap(ax, matrix, x_labels=None, y_labels=None, cmap="magma",
                 cbar_label=None, annotate=False, fmt="{:.2f}"):
    """2-D heatmap with optional labels, colourbar label and cell values."""
    m = np.asarray(matrix, dtype=float)
    if m.ndim != 2:
        raise ValueError("matrix must be 2-D")
    im = ax.imshow(m, cmap=cmap, aspect="auto")
    cbar = ax.figure.colorbar(im, ax=ax)
    if cbar_label:
        cbar.set_label(cbar_label)
    if x_labels is not None:
        ax.set_xticks(range(m.shape[1]))
        ax.set_xticklabels(x_labels, rotation=45, ha="right")
    if y_labels is not None:
        ax.set_yticks(range(m.shape[0]))
        ax.set_yticklabels(y_labels)
    if annotate:
        mid = (np.nanmax(m) + np.nanmin(m)) / 2
        for r in range(m.shape[0]):
            for c in range(m.shape[1]):
                ax.text(c, r, fmt.format(m[r, c]), ha="center", va="center",
                        color="white" if m[r, c] < mid else "black", fontsize=9)
    return im


def make_scatter(ax, x, y, label=None, color=None, size=50, alpha=0.7):
    """Single-series scatter."""
    x = np.asarray(x, dtype=float)
    y = np.asarray(y, dtype=float)
    if x.ndim != 1 or x.shape != y.shape:
        raise ValueError("x and y must be 1-D arrays of the same length")
    return ax.scatter(x, y, s=size, alpha=alpha, label=label,
                      color=color or PALETTE["blue_main"], edgecolors="none")


def make_sphere_illustration(ax, light_dir=(-0.5, 0.5, 0.8), resolution=128,
                             alpha=0.6, cmap="Blues_r"):
    """A shaded 2-D disk that reads as a 3-D sphere, for conceptual diagrams."""
    t = np.linspace(-1, 1, resolution)
    xx, yy = np.meshgrid(t, t)
    rr = xx**2 + yy**2
    zz = np.sqrt(np.clip(1 - rr, 0, None))
    l = np.asarray(light_dir, dtype=float)
    l = l / np.linalg.norm(l)
    shade = np.clip(xx * l[0] + yy * l[1] + zz * l[2], 0, 1)
    shade = np.ma.masked_where(rr > 1, shade)
    ax.imshow(shade, cmap=cmap, alpha=alpha, extent=(-1, 1, -1, 1), origin="lower")
    ax.set_aspect("equal")
    ax.set_axis_off()
```

## Validation rules (built into the helpers)

- Numeric inputs are converted to numpy arrays; 1-D/2-D shape and length checks are enforced.
- `make_grouped_bar`: `len(categories)` must equal the number of columns in `series`, and there must be one label per series.
- `make_trend`: each series must have the same length as `x`.
- `finalize_figure`: formats must be one of pdf, svg, eps, png, jpg, jpeg, tif, tiff.

## Conventions

- Save outputs under a `figures/` folder (or the path the student gives) with stable file names.
- For scripts run without a screen (batch jobs), set `matplotlib.use("Agg")` before importing `pyplot`. In Colab, skip this and pass `show=True` to `finalize_figure` to see the figure.
- Helvetica and Arial are often not installed (e.g. in Colab); the style falls back to DejaVu Sans automatically.
