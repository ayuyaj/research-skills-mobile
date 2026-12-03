# Diagram formats: Mermaid, SVG and Colab code

Pick the simplest format that meets the need. All of these are text, so they can be edited, re-run and kept with the project, and they give vector output that never blurs.

| Need | Format | How the student sees it |
|---|---|---|
| Flowchart, pipeline, architecture, simple pathway, quick draft | Mermaid | Rendered in the chat if the app shows Mermaid; otherwise paste into any Mermaid editor website, or a Markdown editor that supports Mermaid |
| Exact shapes and positions, a standalone vector file | SVG | Save as `.svg` (if the app can create files, or by pasting into a text file) and open in a browser |
| Publication files at a set physical size (PDF, SVG, high-resolution PNG) | Matplotlib in Colab | Colab notebook; files in the Files panel |
| Circuits | Schemdraw in Colab | Colab notebook |
| Large graphs with automatic layout | Graphviz in Colab | Colab notebook |

Google Colab: open colab.research.google.com in the phone's browser, add a code cell, paste, run. Matplotlib and Pillow are preinstalled.

## Mermaid

Core syntax:

- `flowchart TD` (top-down) or `flowchart LR` (left-right) sets the direction.
- Nodes: `A["Text"]` rectangle, `A("Text")` rounded, `A{{"Text"}}` hexagon, `A[("Text")]` cylinder (database), `A(("Text"))` circle. Quote labels that contain brackets, commas or symbols.
- Edges: `A --> B` arrow, `A -->|label| B` labelled arrow, `A -.-> B` dashed, `A ==> B` thick, `A --- B` line without arrow head. Different line styles for different meanings give a cue that does not depend on colour.
- Line breaks inside a label: `<br/>`.
- Groups: `subgraph id["Title"] ... end`; set a group's own direction with `direction LR` inside it.
- Colours: `classDef name fill:#56B4E9,stroke:#000,color:#000;` then `class A,B name;`.

Okabe-Ito classes to reuse (black text on light fills, white text on blue):

```text
classDef skyblue fill:#56B4E9,stroke:#000,color:#000;
classDef orange fill:#E69F00,stroke:#000,color:#000;
classDef green fill:#009E73,stroke:#000,color:#000;
classDef yellow fill:#F0E442,stroke:#000,color:#000;
classDef blue fill:#0072B2,stroke:#000,color:#fff;
classDef vermillion fill:#D55E00,stroke:#000,color:#000;
classDef purple fill:#CC79A7,stroke:#000,color:#000;
```

Limits: Mermaid chooses the layout itself, so exact positions, font sizes and line weights are not controlled, and renderers differ slightly. For a journal figure, use Mermaid as the agreed draft and rebuild it with Matplotlib or SVG at final size if the venue needs exact sizes.

## SVG written directly

A minimal two-box template with an arrow marker (units are pixels; 1 pt is about 1.33 px):

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="360" height="200" viewBox="0 0 360 200" font-family="Arial, Helvetica, sans-serif" font-size="13">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#000"/>
    </marker>
  </defs>
  <rect width="360" height="200" fill="#fff"/>
  <rect x="100" y="20" width="160" height="50" rx="6" fill="#56B4E9" stroke="#000" stroke-width="1.2"/>
  <text x="180" y="50" text-anchor="middle">Sample collection</text>
  <line x1="180" y1="70" x2="180" y2="128" stroke="#000" stroke-width="1.5" marker-end="url(#arrow)"/>
  <rect x="100" y="130" width="160" height="50" rx="6" fill="#009E73" stroke="#000" stroke-width="1.2"/>
  <text x="180" y="160" text-anchor="middle">RNA extraction</text>
</svg>
```

Rules: keep a white background rectangle; put text in `<text>` elements (not converted to paths) so it stays editable; give every shape an outline so light fills still show against white; check text width against box width (roughly 0.55 x font size per character for Arial).

## Matplotlib in Colab (a CONSORT-style flow at one journal column)

This cell was rendered and checked; an earlier version had text spilling out of two boxes, which is exactly what the review step should catch. Counts are illustrative and reconciled (500 = 150 + 350; each arm 175; 175 - 15 = 160 and 175 - 10 = 165).

```python
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch

plt.rcParams.update({"font.family": "sans-serif", "font.sans-serif": ["DejaVu Sans"],
                     "font.size": 8, "pdf.fonttype": 42, "svg.fonttype": "none"})

OKABE_ITO = {"orange": "#E69F00", "sky_blue": "#56B4E9", "green": "#009E73", "yellow": "#F0E442",
             "blue": "#0072B2", "vermillion": "#D55E00", "purple": "#CC79A7", "black": "#000000"}

def box(ax, xy, text, fill="white", w=0.36, h=0.11, text_color="black", style="round,pad=0.01", size=8):
    """Draw a labelled box centred at xy (axes run 0..1) and return its centre."""
    x, y = xy
    ax.add_patch(FancyBboxPatch((x - w / 2, y - h / 2), w, h, boxstyle=style,
                                facecolor=fill, edgecolor="black", linewidth=0.8))
    ax.text(x, y, text, ha="center", va="center", color=text_color, fontsize=size)
    return xy

def arrow(ax, start, end, label=None, dashed=False):
    ax.annotate("", xy=end, xytext=start,
                arrowprops={"arrowstyle": "-|>", "lw": 1.0, "color": "black",
                            "linestyle": "--" if dashed else "-", "shrinkA": 0, "shrinkB": 0})
    if label:
        ax.text((start[0] + end[0]) / 2 + 0.01, (start[1] + end[1]) / 2, label,
                ha="left", va="center", fontsize=7, style="italic")

# Final size: one 89 mm journal column wide (3.5 in) by 4 in tall.
fig, ax = plt.subplots(figsize=(3.5, 4.0))
ax.set_xlim(0, 1); ax.set_ylim(0, 1); ax.set_axis_off()
c = OKABE_ITO
a = box(ax, (0.5, 0.92), "Assessed for eligibility\n(n = 500)", fill=c["sky_blue"], w=0.5)
x = box(ax, (0.77, 0.76), "Excluded (n = 150)\nAge under 18 (n = 80)\nDeclined (n = 50)\nOther (n = 20)",
        fill=c["orange"], w=0.44, h=0.15, style="square,pad=0.01", size=7)
r = box(ax, (0.5, 0.60), "Randomized\n(n = 350)", fill=c["sky_blue"])
t = box(ax, (0.25, 0.42), "Treatment\n(n = 175)", fill=c["sky_blue"], w=0.44)
k = box(ax, (0.75, 0.42), "Control\n(n = 175)", fill=c["sky_blue"], w=0.44)
tl = box(ax, (0.25, 0.25), "Lost to follow-up\n(n = 15)", fill=c["orange"], w=0.44, style="square,pad=0.01")
kl = box(ax, (0.75, 0.25), "Lost to follow-up\n(n = 10)", fill=c["orange"], w=0.44, style="square,pad=0.01")
ta = box(ax, (0.25, 0.08), "Analysed, primary\noutcome (n = 160)", fill=c["green"], w=0.44)
ka = box(ax, (0.75, 0.08), "Analysed, primary\noutcome (n = 165)", fill=c["green"], w=0.44)
arrow(ax, (0.5, 0.865), (0.5, 0.655))
arrow(ax, (0.5, 0.76), (0.55, 0.76))
arrow(ax, (0.5, 0.545), (0.25, 0.475)); arrow(ax, (0.5, 0.545), (0.75, 0.475))
for top, mid, bottom in [(t, tl, ta), (k, kl, ka)]:
    arrow(ax, (top[0], top[1] - 0.055), (mid[0], mid[1] + 0.055))
    arrow(ax, (mid[0], mid[1] - 0.055), (bottom[0], bottom[1] + 0.055))
# Vector files (PDF, SVG) stay sharp at any size; the PNG is for slides or previews.
fig.savefig("consort.pdf", bbox_inches="tight", pad_inches=0.05)
fig.savefig("consort.svg", bbox_inches="tight", pad_inches=0.05)
fig.savefig("consort.png", dpi=600, bbox_inches="tight", pad_inches=0.05)
plt.show()   # displays in Colab; the files appear in the Files panel
```

To adapt: change the texts, counts and positions (axes run from 0 to 1 in both directions), keep `figsize` at the final printed size in inches (89 mm = 3.5 in, 183 mm = 7.2 in), and re-check that every label fits inside its box.

Generic Matplotlib export settings (sans-serif font, TrueType fonts embedded in PDF):

```python
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.sans-serif'] = ['DejaVu Sans']
plt.rcParams['font.size'] = 8
plt.rcParams['pdf.fonttype'] = 42  # TrueType fonts in PDF
fig.savefig('diagram.pdf', dpi=300, bbox_inches='tight', pad_inches=0.1, transparent=False)
fig.savefig('diagram.png', dpi=300, bbox_inches='tight')
```

## Schemdraw for circuits (Colab)

Checked by the original authors with Schemdraw 0.23 and Matplotlib 3.11.2; not run in Colab for this version.

```python
%pip -q install "schemdraw[matplotlib]"
import schemdraw
import schemdraw.elements as elm

d = schemdraw.Drawing(canvas='matplotlib', show=False)
d += elm.Resistor().label('1 kΩ')
d += elm.Capacitor().down().label('10 µF')
d += elm.Ground()
d.save('circuit.svg')            # vector
d.save('circuit.pdf')            # vector
d.save('circuit.png', dpi=300)   # raster
```

The SVG-only backend cannot save PDF or PNG, so keep `canvas='matplotlib'`.

## Graphviz for large graphs (Colab, optional)

```python
%pip -q install graphviz
import graphviz
g = graphviz.Digraph("pipeline", graph_attr={"rankdir": "LR", "fontname": "Helvetica"},
                     node_attr={"shape": "box", "style": "rounded,filled", "fillcolor": "#56B4E9",
                                "fontname": "Helvetica"})
g.edge("Reads", "Alignment"); g.edge("Alignment", "Counts"); g.edge("Counts", "Differential expression")
g.render("pipeline", format="svg", cleanup=True)   # needs the Graphviz program; if 'dot' is reported missing, use Matplotlib
g
```

Not tested here; the Python package needs the separate Graphviz program, which Colab usually provides.

## Checking an image file in Colab

Resolution at final size, and a grayscale copy:

```python
from PIL import Image
path = "consort.png"          # the file you uploaded or saved
final_width_mm = 89           # width it will be printed at
im = Image.open(path)
w, h = im.size
ppi = w / (final_width_mm / 25.4)
print(f"{w} x {h} pixels -> {ppi:.0f} pixels per inch at {final_width_mm} mm wide")
print("enough for 300 ppi" if ppi >= 300 else "below 300 ppi at this size: export larger or use a vector file")
im.convert("L").save("gray_" + path)   # open this grayscale copy and check that every category is still distinct
```

Effective resolution = pixel width divided by final width in inches. Changing the DPI number stored in a file or enlarging the pixels does not add detail. Wrapping a PNG in a PDF or EPS leaves it a raster image; if a venue needs editable vector lines and text, redraw those parts as vector and re-check the science.

Contrast ratios (WCAG formula) for the Okabe-Ito colours:

```python
def luminance(hex_color):
    hex_color = hex_color.lstrip("#")
    rgb = [int(hex_color[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    lin = [c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4 for c in rgb]
    return 0.2126 * lin[0] + 0.7152 * lin[1] + 0.0722 * lin[2]

def contrast(a, b):
    la, lb = sorted((luminance(a), luminance(b)), reverse=True)
    return (la + 0.05) / (lb + 0.05)

okabe_ito = {"orange": "#E69F00", "sky blue": "#56B4E9", "green": "#009E73", "yellow": "#F0E442",
             "blue": "#0072B2", "vermillion": "#D55E00", "purple": "#CC79A7"}
for name, c in okabe_ito.items():
    print(f"{name:10s} black text {contrast(c, '#000000'):5.2f}   white text or white page {contrast(c, '#FFFFFF'):5.2f}")
```

Results: black text reaches at least 4.5:1 on every Okabe-Ito colour except blue (about 4.05:1), so use white text on blue (about 5.2:1). Orange, sky blue and yellow fills are below 3:1 against a white page, so give those shapes a dark outline.

## Using the diagram in a document

- LaTeX: `\includegraphics[width=\linewidth]{consort.pdf}` inside a `figure` environment with `\caption{...}` and `\label{...}`; refer to it with `\ref{...}`.
- Word or Google Docs: insert the PNG at 300 ppi or more at its final size, or SVG where supported.
- Slides and posters: SVG or a large PNG; check legibility from the viewing distance.
- Keep the source (Mermaid text, SVG or the Colab cell) next to the exported file so the figure can be regenerated, and write down the prompt or specification it came from.
