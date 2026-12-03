# Python templates (matplotlib, seaborn, Plotly) for Google Colab

Google Colab runs Python in a phone or tablet browser with nothing installed; matplotlib, seaborn, Plotly, pandas and NumPy are already there. Give the student **one complete cell**: the style setup, the helpers they need, and the chart with their data. The example numbers below are made up; replace them with the student's data.

To use the student's spreadsheet in Colab: export it as CSV, then

```python
from google.colab import files
import pandas as pd, io
up = files.upload()                                  # pick the CSV file
df = pd.read_csv(io.BytesIO(next(iter(up.values()))))
df.head()
```

To save a chart: `plt.savefig("chart.png", dpi=200)` then `files.download("chart.png")`.

## matplotlib: style setup (put at the top of every cell)

```python
import matplotlib.pyplot as plt
import numpy as np

TUFTE_RC = {
    "font.family": "serif",
    "font.serif": ["Palatino", "Palatino Linotype", "Georgia", "DejaVu Serif"],
    "font.size": 12,
    "figure.facecolor": "#fffff8",
    "figure.figsize": (9, 6),        # 1.5:1 aspect ratio
    "figure.dpi": 150,
    "axes.facecolor": "#fffff8",
    "axes.edgecolor": "#cccccc",
    "axes.linewidth": 0.5,
    "axes.labelcolor": "#666666",
    "axes.labelsize": 12,
    "axes.titlesize": 18,
    "axes.titleweight": "normal",
    "axes.titlepad": 16,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "axes.grid": False,
    "xtick.color": "#999999", "ytick.color": "#999999",
    "xtick.labelsize": 11, "ytick.labelsize": 11,
    "xtick.direction": "in", "ytick.direction": "in",
    "xtick.major.size": 3, "ytick.major.size": 3,
    "xtick.major.width": 0.5, "ytick.major.width": 0.5,
    "lines.linewidth": 1.5,
    "lines.markersize": 3,
    "legend.frameon": False,
    "grid.color": "#eeeeee", "grid.linewidth": 0.5, "grid.alpha": 0.5,
    "savefig.facecolor": "#fffff8",
    "savefig.bbox": "tight",
    "savefig.pad_inches": 0.2,
}
plt.rcParams.update(TUFTE_RC)

TUFTE_COLORS = {
    "bg": "#fffff8", "text": "#111111", "text_secondary": "#666666",
    "text_tertiary": "#999999", "axis": "#cccccc", "grid": "#eeeeee",
    "series_default": "#666666", "highlight": "#e41a1c",
    "categorical": ["#4e79a7", "#f28e2b", "#e15759", "#76b7b2"],
}
```

Colab's fonts: Palatino may be missing, in which case matplotlib falls back to DejaVu Serif. That is fine.

## matplotlib: helpers

```python
def tufte_axes(ax, x_data, y_data):
    """Range-frame: axis lines span only the data range."""
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    ax.spines["bottom"].set_bounds(min(x_data), max(x_data))
    ax.spines["left"].set_bounds(min(y_data), max(y_data))
    ax.tick_params(direction="in", length=3, width=0.5)
    return ax

def direct_label(ax, x, y, label, color="#111", offset=(8, 0)):
    """Label a series at its last point (replaces the legend)."""
    ax.annotate(label, xy=(x[-1], y[-1]), xytext=offset, textcoords="offset points",
                fontsize=12, color=color, fontfamily="serif", va="center")

def annotate_point(ax, x, y, text, color="#333"):
    """Annotate a notable point with a thin leader line."""
    ax.annotate(text, xy=(x, y), xytext=(0, 24), textcoords="offset points",
                fontsize=11, fontstyle="italic", color=color, fontfamily="serif",
                ha="center", arrowprops=dict(arrowstyle="-", color="#cccccc", lw=0.5))

def sparkline(ax, data, color="#666"):
    """Word-sized line: no axes; min (coral), max (blue) and end dots."""
    ax.plot(data, color=color, linewidth=1)
    ax.set_xlim(0, len(data) - 1)
    lo, hi = data.index(min(data)), data.index(max(data))
    ax.plot(lo, data[lo], "o", color="#e15759", markersize=2, zorder=5)
    ax.plot(hi, data[hi], "o", color="#4e79a7", markersize=2, zorder=5)
    ax.plot(len(data) - 1, data[-1], "o", color=color, markersize=2, zorder=5)
    ax.set_xticks([]); ax.set_yticks([])
    for s in ax.spines.values():
        s.set_visible(False)

def rug_marks(ax, x_data, y_data, color="#999", size=4, alpha=0.4):
    """Dot-dash plot: tick marks along the axes show each variable's distribution."""
    y_lo, x_lo = ax.get_ylim()[0], ax.get_xlim()[0]
    ax.plot(x_data, [y_lo] * len(x_data), "|", color=color, markersize=size, alpha=alpha, clip_on=False)
    ax.plot([x_lo] * len(y_data), y_data, "_", color=color, markersize=size, alpha=alpha, clip_on=False)
```

## Example: annotated line chart with a comparison line

```python
# (style setup and helpers above)
weeks = np.arange(1, 13)
measured = [42, 48, 51, 49, 56, 62, 58, 65, 71, 68, 75, 82]   # EXAMPLE DATA
predicted = [40, 42, 44, 46, 48, 50, 52, 54, 56, 58, 60, 62]  # EXAMPLE DATA

fig, ax = plt.subplots()
ax.plot(weeks, predicted, color="#999999", linewidth=1, linestyle="--")
ax.plot(weeks, measured, color=TUFTE_COLORS["highlight"], linewidth=2)
tufte_axes(ax, weeks, measured + predicted)
direct_label(ax, weeks, measured, "Measured", color=TUFTE_COLORS["highlight"])
direct_label(ax, weeks, predicted, "Predicted", color="#999999")
peak = measured.index(max(measured))
annotate_point(ax, weeks[peak], measured[peak], f"Peak: {measured[peak]}")
ax.set_xticks(weeks)
ax.set_xlabel("Week", color=TUFTE_COLORS["text_secondary"])
ax.set_ylabel("Height (mm)", color=TUFTE_COLORS["text_secondary"])
# Title states the finding; subtitle gives context
fig.text(0.12, 0.95, "Measured growth beat the prediction every week",
         fontsize=18, fontfamily="serif", color=TUFTE_COLORS["text"])
fig.text(0.12, 0.91, "Seedling height vs. predicted, weeks 1–12",
         fontsize=13, fontfamily="serif", color=TUFTE_COLORS["text_secondary"])
plt.tight_layout(); plt.subplots_adjust(top=0.88)
plt.show()
```

## Example: horizontal bar chart, sorted, directly labelled

```python
categories = ["Option A", "Option B", "Option C", "Option D", "Option E"]   # EXAMPLE DATA
values = [42, 38, 27, 19, 12]

pairs = sorted(zip(values, categories))            # ascending, so the largest ends up on top
values, categories = zip(*pairs)
colors = [TUFTE_COLORS["series_default"]] * len(values)
colors[-1] = TUFTE_COLORS["highlight"]             # highlight the leader (optional)

fig, ax = plt.subplots(figsize=(9, 5))
bars = ax.barh(categories, values, color=colors, height=0.6)
for bar, v in zip(bars, values):
    ax.text(bar.get_width() + 0.5, bar.get_y() + bar.get_height() / 2, f"{v}",
            va="center", fontsize=12, color=TUFTE_COLORS["text_secondary"], fontfamily="serif")
for s in ax.spines.values():
    s.set_visible(False)
ax.set_xticks([])            # values are on the bars, so the x-axis is redundant
ax.tick_params(left=False)   # keep labels, drop tick marks
fig.text(0.04, 0.95, "Option E was chosen most often", fontsize=18,
         fontfamily="serif", color=TUFTE_COLORS["text"])
plt.tight_layout(); plt.subplots_adjust(top=0.90)
plt.show()
```

## Small multiples (same scale on every panel)

```python
x = np.arange(1, 11)
all_data = {                                        # EXAMPLE DATA
    "Group A": [3, 4, 4, 5, 6, 6, 7, 8, 8, 9],
    "Group B": [2, 2, 3, 3, 4, 4, 4, 5, 5, 6],
    "Group C": [5, 5, 6, 7, 7, 8, 9, 9, 10, 11],
    "Group D": [4, 4, 4, 5, 5, 5, 6, 6, 6, 7],
}
fig, axes = plt.subplots(2, 2, figsize=(12, 8), sharex=True, sharey=True)
gmin = min(min(d) for d in all_data.values()); gmax = max(max(d) for d in all_data.values())
for ax, (name, d) in zip(axes.flat, all_data.items()):
    ax.plot(x, d, color="#666", linewidth=1.5)
    ax.set_title(name, fontsize=14, fontfamily="serif", fontweight="normal", loc="left")
    ax.set_ylim(gmin * 0.95, gmax * 1.05)          # shared scale: never auto-scale panels
    ax.tick_params(labelsize=10)
for ax in axes[0, :]:
    ax.tick_params(labelbottom=False)               # x labels on bottom row only
for ax in axes[:, 1]:
    ax.tick_params(labelleft=False)                 # y labels on left column only
plt.tight_layout(); plt.show()
```

Use small multiples instead of dual y-axes (stack two panels, `sharex=True`) and instead of more than 4 coloured series.

## Sparklines in a row

```python
series = {"Mon–Fri temp": [15, 12, 8, 14, 6, 10, 3, 9, 5]}   # EXAMPLE DATA
fig, ax = plt.subplots(figsize=(1.6, 0.4))
sparkline(ax, series["Mon–Fri temp"])
plt.show()
```

## seaborn

```python
import seaborn as sns
sns.set_theme(style="ticks", rc=TUFTE_RC)
# ... draw the seaborn plot, then clean up:
sns.despine()                         # removes top and right spines
ax = plt.gca()
if ax.get_legend() is not None:       # seaborn adds a legend when hue= is used
    ax.get_legend().remove()          # then add direct_label(...) for each group
# tufte_axes(ax, x_data, y_data)      # optional range-frame
```

## Dark mode

```python
TUFTE_DARK = {"figure.facecolor": "#151515", "axes.facecolor": "#151515",
              "savefig.facecolor": "#151515", "text.color": "#ddd",
              "axes.edgecolor": "#444", "axes.labelcolor": "#999",
              "xtick.color": "#999", "ytick.color": "#999"}
with plt.rc_context(TUFTE_DARK):
    fig, ax = plt.subplots(figsize=(9, 6))
    # default series #999, highlight #fc8d62
```

Alt text: when the image goes into a document or web page, add alt text stating the finding.

## Plotly: template

```python
import plotly.graph_objects as go
import plotly.io as pio

pio.templates["tufte"] = go.layout.Template(layout=go.Layout(
    font=dict(family='"Palatino Linotype", Palatino, Georgia, serif', size=13, color="#111"),
    paper_bgcolor="#fffff8", plot_bgcolor="#fffff8",
    title=dict(font=dict(size=20, color="#111"), x=0.0, xanchor="left"),
    showlegend=False,
    xaxis=dict(showgrid=False, zeroline=False, showline=True, linewidth=0.5, linecolor="#ccc",
               tickfont=dict(family="system-ui, sans-serif", size=11, color="#999"),
               ticks="inside", ticklen=3, tickwidth=0.5),
    yaxis=dict(showgrid=False, zeroline=False, showline=False,
               tickfont=dict(family="system-ui, sans-serif", size=11, color="#999"),
               ticks="inside", ticklen=3, tickwidth=0.5),
    margin=dict(l=60, r=100, t=80, b=50),
    hoverlabel=dict(bgcolor="rgba(255,255,248,0.9)", bordercolor="rgba(0,0,0,0)",
                    font=dict(family="system-ui, sans-serif", size=12, color="#333")),
))
pio.templates.default = "tufte"
TUFTE = {"series_default": "#666", "highlight": "#e41a1c", "text": "#111", "text_secondary": "#666"}
```

## Plotly: helpers

```python
def add_direct_labels(fig, traces):
    """traces: list of dicts with x, y, name, color. Labels at the last point."""
    for t in traces:
        fig.add_annotation(x=t["x"][-1], y=t["y"][-1], text=f"  {t['name']}",
                           showarrow=False, xanchor="left",
                           font=dict(family='"Palatino Linotype", Palatino, Georgia, serif',
                                     size=13, color=t.get("color", TUFTE["text"])))

def annotate_point(fig, x, y, text):
    fig.add_annotation(x=x, y=y, text=text, showarrow=True, arrowhead=0, arrowwidth=0.5,
                       arrowcolor="#ccc", ax=0, ay=-30,
                       font=dict(family='"Palatino Linotype", Palatino, Georgia, serif',
                                 size=12, color="#333"))

def range_frame(fig, x_data, y_data, padding=0.02):
    xr, yr = max(x_data) - min(x_data), max(y_data) - min(y_data)
    fig.update_xaxes(range=[min(x_data) - xr * padding, max(x_data) + xr * padding])
    fig.update_yaxes(range=[min(y_data) - yr * padding, max(y_data) + yr * padding])
```

## Plotly: line chart

```python
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
measured = [42, 48, 51, 49, 56, 62]      # EXAMPLE DATA
target = [40, 42, 44, 46, 48, 50]

fig = go.Figure()
fig.add_trace(go.Scatter(x=months, y=target, mode="lines",
                         line=dict(color=TUFTE["series_default"], width=1, dash="dash"),
                         hovertemplate="%{y}<extra>Target</extra>"))
fig.add_trace(go.Scatter(x=months, y=measured, mode="lines",
                         line=dict(color=TUFTE["highlight"], width=2),
                         hovertemplate="%{y}<extra>Measured</extra>"))
add_direct_labels(fig, [
    {"x": months, "y": measured, "name": f"Measured: {measured[-1]}", "color": TUFTE["highlight"]},
    {"x": months, "y": target, "name": f"Target: {target[-1]}", "color": TUFTE["text_secondary"]},
])
peak = measured.index(max(measured))
annotate_point(fig, months[peak], measured[peak], f"Peak: {measured[peak]}")
fig.update_layout(title="Measured values stayed above target", width=750, height=500)
fig.show()
```

## Plotly: horizontal bar chart

```python
import plotly.express as px
import pandas as pd

df = pd.DataFrame({"item": ["A", "B", "C", "D", "E"],
                   "count": [42, 38, 27, 19, 12]}).sort_values("count")   # EXAMPLE DATA
fig = px.bar(df, x="count", y="item", orientation="h", text="count",
             color_discrete_sequence=[TUFTE["series_default"]])
fig.update_traces(texttemplate="%{text:,.0f}", textposition="outside",
                  textfont=dict(family='"Palatino Linotype", Georgia, serif', size=13,
                                color=TUFTE["text_secondary"]))
fig.update_layout(title="A was the most common response",
                  xaxis=dict(visible=False),          # values are on the bars
                  yaxis=dict(showline=False, tickfont=dict(size=13, color="#111")),
                  width=750, height=350)
fig.show()
```

Plotly dark mode: set `paper_bgcolor` and `plot_bgcolor` to `#151515`, font colour `#ddd`, series `#999`, highlight `#fc8d62`.
