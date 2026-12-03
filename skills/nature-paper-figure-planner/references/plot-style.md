# Journal-style plot settings (matplotlib)

Use for figures aimed at Nature or similar journals, and for reports, posters or slides that should look publication-quality: grouped bars, trend lines, heatmaps, radar plots, multi-panel grids, and PDF, SVG or high-resolution output.

The code runs in Google Colab (free, in a phone browser) or any Python set-up; matplotlib is already available in Colab.

## Print-scale settings

```python
import matplotlib.pyplot as plt

MM = 1 / 25.4   # millimetres to inches

plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.sans-serif'] = ['Arial']    # Colab may fall back to a similar font
plt.rcParams['svg.fonttype'] = 'none'          # editable text in SVG
plt.rcParams['pdf.fonttype'] = 42              # editable TrueType text in PDF
plt.rcParams['font.size'] = 7                  # 5-7 pt at final printed size
plt.rcParams['axes.spines.right'] = False
plt.rcParams['axes.spines.top'] = False
plt.rcParams['axes.linewidth'] = 0.8           # 0.75-1 pt at final printed size
plt.rcParams['legend.frameon'] = False

fig = plt.figure(figsize=(89 * MM, 60 * MM))   # single column; 183 mm for double column
```

Use `text.usetex = True` only when LaTeX is installed and labels need a lot of mathematics (not needed in most cases).

## Print scale versus design scale

The numbers above are **print scale**: the canvas is the printed panel, so every size is the size the reader sees. This is the default and the safer choice.

Some figures are made at **design scale**: the canvas is `S` times the printed width and the export is shrunk to fit the column. With `S` around 4, `font.size = 24` becomes 6.1 pt on the page and `axes.linewidth = 3` becomes 0.76 pt. Those values are fine, but only after the division. Two rules follow:

- Never mix the two in one script. Choose `S`, write it in a comment, and divide every absolute size by it.
- Design scale only makes sense for raster (pixel) exports. If the figure is line art, use print scale and export vector: a shrunk PNG of a bar chart is a pixel copy of something that should have stayed a vector.

## Warm journal-style palette

Give the baseline or reference series terracotta, then go down the list for the other categories, keeping one category in one colour family:

```text
#C96144  terracotta (baseline / reference)   #99C290  light green
#E99D4E  amber                                #C0BEDC  light purple
#5185C0  blue                                 #8EA9D4  light blue
#8281B9  purple                               #F2CB9F  light amber
#55966B  green                                #99AABB  grey-blue
#FFB3C1  pink        #FFD3E0  light pink       #87CEEB  sky blue
```

```python
NATURE_PALETTE = [
    "#C96144", "#E99D4E", "#5185C0", "#8281B9", "#55966B",
    "#99C290", "#C0BEDC", "#8EA9D4", "#F2CB9F", "#99AABB",
    "#FFB3C1", "#FFD3E0", "#87CEEB",
]

def nature_assign(labels, baseline=None):
    """Map labels to palette colours, one distinct colour per label.

    The baseline/reference series gets terracotta and the rest walk the palette
    in order. Raises an error rather than reusing a colour: two series sharing
    one colour silently breaks the figure's colour threading.
    """
    has_baseline = baseline is not None and baseline in labels
    available = NATURE_PALETTE[1:] if has_baseline else NATURE_PALETTE
    others = [label for label in labels if label != baseline]
    if len(others) > len(available):
        raise ValueError(
            f"{len(others)} series but only {len(available)} distinct colours "
            "available; group related series into one colour family, or move "
            "some of them to a separate panel"
        )
    result, idx = {}, 0
    for label in labels:
        if has_baseline and label == baseline:
            result[label] = NATURE_PALETTE[0]
        else:
            result[label] = available[idx]
            idx += 1
    return result

# Example
colours = nature_assign(["Control", "Method A", "Method B"], baseline="Control")
```

Without code: apply the same rule by hand in any charting app (Google Sheets, Excel, Canva): baseline terracotta `#C96144`, then amber, blue, purple, green in order, never two series in the same colour.

## Export

```python
fig.savefig("figure1.pdf", bbox_inches="tight")          # vector, for line art
fig.savefig("figure1.svg", bbox_inches="tight")          # vector, editable text
fig.savefig("figure1.png", dpi=600, bbox_inches="tight") # raster, only for photos or design scale
```
