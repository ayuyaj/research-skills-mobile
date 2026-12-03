# Chart and diagram patterns

Matplotlib recipes for paper figures. Every script should start with the global style, use `fig_size_for(ratio)`, save at 300 DPI and call `plt.close()`. In Google Colab, matplotlib and numpy are already available.

## Aspect ratio to figure size (300 DPI)

| Ratio | Inches (W × H) | Pixels at 300 DPI | Typical use |
|---|---|---|---|
| `1:1`  | 3.4 × 3.4  | 1020 × 1020 | Square radar chart, ablation grid |
| `1:4`  | 1.8 × 7.2  | 540 × 2160  | Tall strip (rare; width is below the 600 px print floor, so consider another ratio) |
| `2:3`  | 3.4 × 5.1  | 1020 × 1530 | Portrait single-column |
| `3:2`  | 5.1 × 3.4  | 1530 × 1020 | Landscape single-column |
| `3:4`  | 3.0 × 4.0  | 900 × 1200  | Tall stacked subplots |
| `4:1`  | 7.0 × 1.75 | 2100 × 525  | Banner, timeline, strip plot |
| `4:3`  | 4.0 × 3.0  | 1200 × 900  | Standard single-column rectangle |
| `4:5`  | 3.2 × 4.0  | 960 × 1200  | Slight portrait, 5-row heatmap |
| `5:4`  | 4.5 × 3.6  | 1350 × 1080 | Wide single-column |
| `9:16` | 2.8 × 4.97 | 840 × 1491  | Tall portrait |
| `16:9` | 5.5 × 3.09 | 1650 × 927  | Wide chart across columns |
| `21:9` | 7.0 × 3.0  | 2100 × 900  | Full-page-width banner |

Width budget: in a two-column template a single column is about 3.3 in and the full width about 7.0 in; a one-column page is about 6.5 in wide. Some of these sizes fall under the 1000 px warning line of the final figure check; mention it, and if the student wants more resolution, raise the DPI rather than the inch size.

## Global style (put at the top of every script)

```python
import matplotlib
matplotlib.use('Agg')            # draw without a screen; remove this line in Colab to see the plot inline
import matplotlib.pyplot as plt
import numpy as np

plt.rcParams.update({
    'font.family': 'serif', 'font.serif': ['Times New Roman', 'DejaVu Serif'],
    'font.size': 8, 'axes.titlesize': 9, 'axes.titleweight': 'bold',
    'axes.labelsize': 8, 'axes.linewidth': 0.6,
    'legend.fontsize': 7, 'legend.framealpha': 0.95, 'legend.edgecolor': '#cccccc',
    'xtick.labelsize': 7, 'ytick.labelsize': 7,
    'figure.dpi': 300, 'savefig.dpi': 300, 'savefig.bbox': 'tight', 'savefig.pad_inches': 0.08,
    'grid.alpha': 0.15, 'grid.linewidth': 0.5, 'lines.linewidth': 1.3,
})

# Muted academic palette (print-safe)
BLUE, RED, GREEN, ORANGE = '#2060cc', '#cc3030', '#208040', '#cc7020'
PURPLE, GOLD, GRAY = '#8040cc', '#b08020', '#666666'
PALETTE = [BLUE, RED, GREEN, ORANGE, PURPLE, GOLD, GRAY]

def fig_size_for(ratio):
    return {
        "1:1": (3.4, 3.4), "1:4": (1.8, 7.2), "2:3": (3.4, 5.1), "3:2": (5.1, 3.4),
        "3:4": (3.0, 4.0), "4:1": (7.0, 1.75), "4:3": (4.0, 3.0), "4:5": (3.2, 4.0),
        "5:4": (4.5, 3.6), "9:16": (2.8, 4.97), "16:9": (5.5, 3.09), "21:9": (7.0, 3.0),
    }[ratio]

out_path = 'fig_example_id.png'   # use the figure_id
```

## Plot recipes

### Line chart (training curves, change over time)

```python
fig, ax = plt.subplots(figsize=fig_size_for("16:9"))
for i, (name, ys) in enumerate(series.items()):     # series = {"Method A": [...], ...}
    ax.plot(xs, ys, color=PALETTE[i], label=name)
ax.set_xlabel('Training step'); ax.set_ylabel('Validation loss')
ax.legend(loc='upper right', frameon=True); ax.grid(True)
ax.spines['top'].set_visible(False); ax.spines['right'].set_visible(False)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

For noisy series, a rolling mean: `np.convolve(y, np.ones(w)/w, mode='valid')` (say in the caption that it is smoothed).

### Grouped bar chart (methods across metrics)

```python
methods = ['Baseline', 'Ours-S', 'Ours-L']
metrics = ['Acc', 'F1', 'AUC']
data = np.array([[78, 79, 83], [82, 84, 87], [85, 87, 91]])   # rows = methods, cols = metrics

fig, ax = plt.subplots(figsize=fig_size_for("5:4"))
x = np.arange(len(metrics)); w = 0.8 / len(methods)
for i, m in enumerate(methods):
    ax.bar(x + (i - (len(methods)-1)/2) * w, data[i], w, color=PALETTE[i], label=m,
           edgecolor='white', linewidth=0.4)
ax.set_xticks(x); ax.set_xticklabels(metrics); ax.set_ylabel('Score (%)')
ax.legend(loc='upper left'); ax.grid(axis='y', alpha=0.2)
ax.spines['top'].set_visible(False); ax.spines['right'].set_visible(False)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

Bar charts start the y-axis at 0. Put metrics on a comparable scale in one chart, or use separate panels.

### Radar chart (several scores at once)

```python
labels = ['Originality', 'Quality', 'Clarity', 'Significance', 'Soundness']
ours, baseline = [3.0, 3.4, 3.6, 3.0, 3.4], [2.5, 2.7, 3.0, 2.3, 2.8]
angles = np.linspace(0, 2*np.pi, len(labels), endpoint=False).tolist(); angles += angles[:1]
ours += ours[:1]; baseline += baseline[:1]

fig, ax = plt.subplots(figsize=fig_size_for("1:1"), subplot_kw=dict(polar=True))
ax.plot(angles, ours, color=BLUE, linewidth=1.5, label='Ours'); ax.fill(angles, ours, color=BLUE, alpha=0.15)
ax.plot(angles, baseline, color=RED, linewidth=1.5, label='Baseline'); ax.fill(angles, baseline, color=RED, alpha=0.10)
ax.set_xticks(angles[:-1]); ax.set_xticklabels(labels, fontsize=7)
ax.set_yticks([1, 2, 3, 4]); ax.set_ylim(0, 4)
ax.legend(loc='upper right', bbox_to_anchor=(1.2, 1.05))
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

### Stacked bar (win / tie / loss shares)

```python
methods = ['Method A', 'Method B', 'Method C']
wins, ties, losses = np.array([33, 22, 65]), np.array([22, 18, 25]), np.array([45, 60, 10])
fig, ax = plt.subplots(figsize=fig_size_for("4:3")); x = np.arange(len(methods))
ax.bar(x, losses, color=RED, label='Baseline win', edgecolor='white', linewidth=0.4)
ax.bar(x, ties, bottom=losses, color=GRAY, label='Tie', edgecolor='white', linewidth=0.4)
ax.bar(x, wins, bottom=losses+ties, color=BLUE, label='Our win', edgecolor='white', linewidth=0.4)
ax.set_xticks(x); ax.set_xticklabels(methods); ax.set_ylabel('Percentage (%)'); ax.set_ylim(0, 100)
ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15), ncol=3)
ax.spines['top'].set_visible(False); ax.spines['right'].set_visible(False)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

### Heatmap (ablation grid)

```python
data = np.array(values)           # rows = setting A, cols = setting B, from the log only
fig, ax = plt.subplots(figsize=fig_size_for("4:3"))
im = ax.imshow(data, cmap='Blues', aspect='auto')
ax.set_xticks(range(len(xticks))); ax.set_xticklabels(xticks)
ax.set_yticks(range(len(yticks))); ax.set_yticklabels(yticks)
mid = (data.min() + data.max()) / 2
for i in range(data.shape[0]):
    for j in range(data.shape[1]):
        ax.text(j, i, f'{data[i, j]:.2f}', ha='center', va='center',
                color='white' if data[i, j] > mid else 'black', fontsize=6)
fig.colorbar(im, ax=ax, fraction=0.04, pad=0.02)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

### Scatter

```python
fig, ax = plt.subplots(figsize=fig_size_for("4:3"))
for i, (name, (x, y)) in enumerate(groups.items()):
    ax.scatter(x, y, color=PALETTE[i], s=20, alpha=0.7, label=name)
ax.set_xlabel('...'); ax.set_ylabel('...'); ax.legend(loc='best'); ax.grid(True)
ax.spines['top'].set_visible(False); ax.spines['right'].set_visible(False)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

### Multi-panel (side-by-side comparisons)

```python
fig, axes = plt.subplots(1, 3, figsize=fig_size_for("21:9"))
for ax, (label, d) in zip(axes, panels.items()):
    ax.plot(d['x'], d['y'], color=BLUE)
    ax.set_title(label, fontsize=8, fontweight='bold')
    ax.spines['top'].set_visible(False); ax.spines['right'].set_visible(False)
fig.tight_layout(); fig.savefig(out_path); plt.close()
```

### Plot anti-patterns

- No 3D charts, pie charts or decoration.
- No default bright colours.
- Never skip axis labels or units.
- A legend outside the axes needs `bbox_to_anchor`, or it overflows.
- Never write "Figure N:" inside the chart; the caption and document handle numbering.

## Diagram recipes

### Block diagram (boxes and arrows)

```python
from matplotlib.patches import FancyBboxPatch, FancyArrowPatch

fig, ax = plt.subplots(figsize=fig_size_for("16:9"))
ax.set_xlim(0, 10); ax.set_ylim(0, 6); ax.axis('off')
COL = {'input': '#cfe2f3', 'step': '#9fc5e8', 'output': '#b6d7a8', 'control': '#ead1dc', 'border': '#2060cc'}

def box(x, y, w, h, text, kind):
    ax.add_patch(FancyBboxPatch((x, y), w, h, boxstyle="round,pad=0.06,rounding_size=0.15",
                                ec=COL['border'], fc=COL[kind], lw=0.8))
    ax.text(x + w/2, y + h/2, text, ha='center', va='center', fontsize=8, fontweight='bold')

def arrow(x1, y1, x2, y2):
    ax.add_patch(FancyArrowPatch((x1, y1), (x2, y2), arrowstyle='->', mutation_scale=10,
                                 color=COL['border'], lw=0.9))

box(0.3, 2.6, 1.8, 0.8, "Input data", 'input')
box(3.0, 2.6, 1.8, 0.8, "Step 1", 'step')
box(5.7, 2.6, 1.8, 0.8, "Step 2", 'step')
box(8.0, 2.6, 1.8, 0.8, "Result", 'output')
arrow(2.1, 3.0, 3.0, 3.0); arrow(4.8, 3.0, 5.7, 3.0); arrow(7.5, 3.0, 8.0, 3.0)

fig.savefig(out_path, dpi=300, bbox_inches='tight', pad_inches=0.05); plt.close()
```

Colour stands for the kind of box (input, processing step, output, control), and every box also has a text label.

### Pipeline or flowchart

Same helpers, laid out left to right. For parallel branches, draw two rows with a fork (one arrow splitting into two) and a join.

### Algorithm-as-graph

When only the connections matter, a quick Mermaid sketch is enough to agree the layout:

```mermaid
flowchart LR
  Input --> Encoder --> Decoder --> Output
```

For the paper, redraw it with the block-diagram helpers so it matches the style and is saved at 300 DPI.

### Diagram anti-patterns

- No clip-art icons or emoji; no bitmap backgrounds.
- Colour never the only signal: pair it with a label or shape.
- Arrows must not cross labels; re-route them.
- Always `axis('off')`: no spines, ticks or grid.
