# Matplotlib templates for diagrams

Two reusable functions to adapt to the student's content. They run in Google Colab (free, in a browser) with nothing to install. After running, the file appears in Colab's file panel, where it can be downloaded. Replace the example labels and colours; never put invented numbers in the labels.

## 1. Horizontal workflow diagram

```python
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch

def create_workflow_diagram(steps, output="workflow.pdf"):
    """
    Create a horizontal workflow diagram.

    steps: list of dicts with 'label', 'color' and optional 'sublabel'
    output: file name (.pdf or .svg for vector, .png for raster)
    """
    fig, ax = plt.subplots(figsize=(12, 3))
    n = len(steps)
    box_width = 0.12
    gap = (1 - n * box_width) / (n + 1)

    for i, step in enumerate(steps):
        x = gap + i * (box_width + gap)
        y = 0.3

        # Box
        box = FancyBboxPatch(
            (x, y), box_width, 0.4,
            boxstyle="round,pad=0.01",
            facecolor=step.get("color", "#0072B2"),
            edgecolor="#1E293B",
            linewidth=1.5,
            alpha=0.9,
        )
        ax.add_patch(box)

        # Label inside the box
        ax.text(x + box_width / 2, y + 0.2, step["label"],
                ha="center", va="center", fontsize=9,
                fontweight="bold", color="white")

        # Optional sublabel under the box
        if "sublabel" in step:
            ax.text(x + box_width / 2, y - 0.08, step["sublabel"],
                    ha="center", va="center", fontsize=7, color="#475569")

        # Arrow to the next step
        if i < n - 1:
            ax.annotate("", xy=(x + box_width + gap * 0.8, 0.5),
                        xytext=(x + box_width + gap * 0.2, 0.5),
                        arrowprops=dict(arrowstyle="->", color="#64748B", lw=1.5))

    ax.set_xlim(0, 1)
    ax.set_ylim(0, 1)
    ax.axis("off")
    fig.savefig(output, dpi=300, bbox_inches="tight",
                facecolor="white", edgecolor="none")
    plt.close()
    return output

# Example: a research pipeline (replace labels and sublabels with the student's real content)
steps = [
    {"label": "Data\nCollection", "color": "#0072B2", "sublabel": "N = ?"},
    {"label": "Preprocessing", "color": "#56B4E9", "sublabel": "QC + filtering"},
    {"label": "Analysis", "color": "#009E73", "sublabel": "method"},
    {"label": "Validation", "color": "#E69F00", "sublabel": "cross-validation"},
    {"label": "Results", "color": "#D55E00", "sublabel": "key result = ?"},
]
create_workflow_diagram(steps, "research_pipeline.pdf")
```

Note: the arrow goes from `xytext` (start) to `xy` (end), so it points from one box to the next.

## 2. System architecture diagram

```python
import matplotlib.pyplot as plt
import matplotlib.patches as patches
from matplotlib.patches import FancyBboxPatch

def create_architecture_diagram(components, connections, output="architecture.pdf"):
    """
    Create a system architecture diagram.

    components: list of dicts {'name', 'x', 'y', 'width', 'height', 'color', 'type'}
                type 'database' draws a cylinder; anything else a rounded box
    connections: list of (source_name, target_name, label) tuples
    """
    fig, ax = plt.subplots(figsize=(10, 7))
    positions = {}

    for comp in components:
        x, y = comp["x"], comp["y"]
        w, h = comp.get("width", 1.5), comp.get("height", 0.8)
        color = comp.get("color", "#0072B2")

        if comp.get("type") == "database":
            e = 0.15  # half-height of the cylinder's ellipses
            ax.add_patch(patches.Rectangle((x, y), w, h - e,
                         facecolor=color, edgecolor="#1E293B", linewidth=1.2))
            ax.add_patch(patches.Ellipse((x + w / 2, y + h - e), w, e * 2,
                         facecolor=color, edgecolor="#1E293B", linewidth=1.2))
            ax.add_patch(patches.Ellipse((x + w / 2, y), w, e * 2,
                         facecolor=color, edgecolor="#1E293B", linewidth=1.2))
        else:
            ax.add_patch(FancyBboxPatch((x, y), w, h, boxstyle="round,pad=0.05",
                         facecolor=color, edgecolor="#1E293B",
                         linewidth=1.2, alpha=0.9))

        ax.text(x + w / 2, y + h / 2, comp["name"], ha="center", va="center",
                fontsize=10, fontweight="bold", color="white")
        positions[comp["name"]] = (x + w / 2, y + h / 2, w, h)

    for src, tgt, label in connections:
        sx, sy, sw, sh = positions[src]
        tx, ty, tw, th = positions[tgt]
        # Leave from the bottom of the source if it is above the target, else from the top
        start = (sx, sy - sh / 2) if sy > ty else (sx, sy + sh / 2)
        end = (tx, ty + th / 2) if sy > ty else (tx, ty - th / 2)
        ax.annotate("", xy=end, xytext=start,
                    arrowprops=dict(arrowstyle="->", color="#64748B", lw=1.5,
                                    connectionstyle="arc3,rad=0.1"))
        if label:
            ax.text((sx + tx) / 2 + 0.1, (sy + ty) / 2, label,
                    fontsize=7, color="#475569")

    ax.set_xlim(-0.5, 10)
    ax.set_ylim(-0.5, 8)
    ax.set_aspect("equal")
    ax.axis("off")
    fig.savefig(output, dpi=300, bbox_inches="tight", facecolor="white")
    plt.close()
    return output

# Example layout (replace with the student's components)
components = [
    {"name": "Sensor", "x": 0.5, "y": 6, "color": "#0072B2"},
    {"name": "Processor", "x": 4, "y": 6, "color": "#009E73"},
    {"name": "Storage", "x": 4, "y": 3, "color": "#E69F00", "type": "database"},
    {"name": "Dashboard", "x": 7.5, "y": 6, "color": "#D55E00"},
]
connections = [
    ("Sensor", "Processor", ""),
    ("Processor", "Storage", "save"),
    ("Processor", "Dashboard", ""),
]
create_architecture_diagram(components, connections, "architecture.pdf")
```

Tips:
- Save as `.pdf` or `.svg` for journals (vector); `.png` at 300 DPI for slides or documents that need an image.
- Keep 3–4 colours, label boxes directly, and check the figure in greyscale.
- Position boxes on a grid (for example x in steps of 3.5, y in steps of 3) so arrows stay tidy.
