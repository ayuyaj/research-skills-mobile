# Design Rules and QA Checklist

Conservative defaults for Nature-family figures. Journal rules change: for a real submission, check the target journal's current guide to authors (web search if available, otherwise ask the student). For Nature itself, also use [legends-and-journals.md](legends-and-journals.md).

## Part A. Design

### Typography

- Sans-serif: Arial, then Helvetica, then a fallback such as DejaVu Sans or Liberation Sans (Colab usually lacks Arial; the fallback is fine for drafts, but say so).
- Text 5–7 pt at final size for dense figures (some figures land at 7–9 pt); panel labels 8 pt bold lowercase near the top-left corner.
- The 5 pt floor applies to **every rendered glyph**, including superscripts and subscripts. Matplotlib's maths mode shrinks scripts to about 0.7 of the parent size, so a 7 pt `$R^2$` contains a 4.9 pt "2". Prefer the Unicode character (`R²`) or raise the parent size.
- Text stays editable: in matplotlib `svg.fonttype = "none"` (text stays text in SVG) and `pdf.fonttype = 42` (TrueType fonts embedded in PDF). Never let text become outlines.
- Measure long labels against the width they have at final size; widen the layout rather than going below 5 pt.
- Keep canonical spelling and capitalization (`XGBoost`, `RNA-seq`, `pH`). Legend entries start with a capital; never use automatic title-casing.

### Axes

- Top and right spines off; left and bottom only. Axis line width about 0.5–0.8 pt at final size.
- No grid by default; sparse ticks guide the eye.
- Do not force 0–100 when values sit between 80 and 95; tighten limits to the data, but keep a zero baseline for bars that encode amounts.
- Tick steps in the data's own units: whole numbers for counts, round steps (0, 5, 10) for lengths. Set them explicitly after any resize.
- Frameless legends, visually quieter than the data.

### Colour

- One neutral family, one signal family, at most one accent family per figure. Family consistency beats maximal hue separation.
- The same method or condition keeps the same colour in every panel.
- Reserve green and red for directional meaning (gain or drop, up or down regulation), and never make red versus green the only difference; add shape, line style, position or labels.
- No rainbow, jet or hsv colour maps. Use perceptually uniform sequential maps (viridis, cividis, magma) for magnitudes and diverging maps (RdBu_r) for signed deviations from a meaningful centre.
- A sequential light-to-dark palette encodes order; do not reuse its steps as unrelated categories.
- **Salience check**: after rendering, the hero series must be the most prominent. A dark neutral baseline can accidentally dominate a pale hero colour.
- Check that the figure still reads in greyscale and for colour-blind readers; use hatching where neighbouring fills have similar lightness.
- Modality habits: imaging plates use grey context plus one or two fluorescent channels (cyan `#22D7E6`, magenta `#FF2AD4`, grey `#B8B8B8`) on black; schematic pages derive the palette from the physical objects drawn; clinical figures use a dark baseline and restrained warm/cool follow-up hues with pale bands; genomics figures use grey scaffolds plus one red and one blue family.

Two ready palettes (hex codes):

```text
General semantic palette
  hero method      #0F4D92 (deep blue), second method #3775BA
  positive shades  #DDF3DE  #AADCA9  #8BCF8B
  baseline shades  #F6CFCB  #E9A6A1  #B64342
  neutrals         #CFCECE  #767676  #4D4D4D  #272727
  accents (sparingly) teal #42949E, violet #9A4D8E

Pastel unified-family palette (dense machine-learning pages)
  baselines (cool)  #484878  #7884B4  #B4C0E4
  ours (hero family) #E4E4F0  #E4CCD8  #F0C0CC
  delta up #2E9E44, delta down #E53935 (arrows and gains only)
```

Ablations of one method: one colour with alpha from 0.2 (most ablated) to 1.0 (full method).

### Layout

- Design at the final width: 89 mm (single column) or 183 mm (double column); height within the journal limit (about 170 mm for Nature, minus room for the legend).
- One hero panel, which may span several grid cells; unequal sizes are normal.
- Gutters tight but real, and equal; slightly larger where dark and light panels meet. Give spare space to plot areas, not gutters.
- No decorative boxes around panels; alignment and whitespace carry the structure.
- Drop a panel title when the legend already says what the panel shows.
- Legends next to their panel (directly above or below), one row if it fits, two rows rather than smaller type; or one shared legend strip above a row; or a dedicated legend-only cell. Prefer direct labels when identities are spatially stable.
- Follow the journal's panel-labelling convention; if unknown, keep the paper's existing one and say it could not be confirmed.

### Chart-type rules

- **Bars:** thin dark edges for separation; error bars defined in the legend; show the individual points (a strip or dot overlay) when *n* is small; hatching for greyscale safety; do not print a value on every bar, only the numbers the panel argues.
- **Text colour on filled cells or bars:** compute luminance `0.299 r + 0.587 g + 0.114 b` (r, g, b in 0–1) and use white text below 0.5, black above.
- **Lines:** about 1 pt lines at final size with small markers; uncertainty bands with low alpha (0.1–0.2); a dashed horizontal line for a reference baseline; one shared legend above a row of related panels.
- **Heatmaps:** frame off, tick marks off but labels kept; missing cells white and stated; diverging maps centred on the meaningful zero; normalisation (per row, per column, z-score) stated in the colour-bar label.
- **Complementary views, not repeats:** if panel a shows composition (stacked % bars), panel b should show what is atypical per group (a z-score deviation heatmap, `RdBu_r`, limits about plus/minus 2.5, label "Z-score vs overall mean"), and panel c a relationship (scatter or bubble with median reference lines).
- **Radar charts:** use only when the student insists; they distort area. Start at the top, normalise each spoke, legend outside.
- **Paired designs:** a paired-difference or slope plot, not two overlapping distributions.

### Redundancy traps

| Trap | Example | Fix |
|---|---|---|
| Absolute + absolute | Stacked % bar plus heatmap of the same % | Replace the heatmap with a z-score deviation |
| Subset of parent | A ranked bar that is one column of the stacked bar | Replace with a relationship scatter |
| Two rankings | Two ranked bars on related metrics | Replace one with a scatter |
| Same slice, new chart | Pie plus stacked bar | Merge, or replace one with a relationship plot |

## Part B. QA checklist

### Pre-submission table

| Check | Pass condition |
|---|---|
| Core conclusion | One-sentence claim; every panel maps to it |
| Archetype | Declared archetype and panel hierarchy |
| Backend exclusivity | All plots, previews and exports made with the chosen backend |
| Final size | About 89 or 183 mm wide; height within the journal limit |
| Text size | 5–7 pt at final size; no glyph below 5 pt |
| Panel labels | Lowercase, bold, top-left, about 8 pt |
| Editable text | SVG/PDF text selectable; not outlined |
| Font | Arial/Helvetica/sans-serif used consistently |
| Colour | No rainbow maps; red/green not the only encoding; greyscale still readable |
| Legend strategy | Shared or direct labels; no repeated legends |
| Terminology | Canonical capitalization; labels match the paper |
| Statistics | *n* and its unit, biological vs technical repeats, centre, spread, test, correction, exact comparison |
| Comparable uncertainty | Every comparable aggregate panel uses the same spread definition, or an exemption is stated |
| Annotation clearance | No text overlapping text, lines or the page edge |
| Panel alignment | Row and column edges, sizes, label anchors and repeated gutters within about 1.5 pt (0.53 mm), or a reasoned exemption |
| Visual hierarchy | Hero evidence more salient than baselines after rendering |
| Numerical transforms | Interpolation and normalisation direction checked |
| Source data | Every quantitative panel traceable to a clean data file or script output |
| Raster resolution | Photos and microscopy sharp at final size (300 dpi minimum, more preferred); line art as vector |
| Microscopy scale | Calibrated scale bar, not only a magnification factor |
| Image integrity | Crop, contrast, pseudo-colour, stitching, reuse and raw-file provenance recorded |
| Export bundle | Script, source data, SVG, PDF, TIFF/PNG preview and QA notes together; previews not passed off as accepted upload formats |

### Statistics legend minimum (per quantitative panel)

```text
n definition:
biological replicates:
technical replicates:
centre statistic:
spread/interval:
test:
multiple-comparison correction:
p-value display:
source-data file:
```

Machine-learning figures also need: train/validation/test split; number of seeds or folds; metric definition; confidence interval or variability definition; baseline definition.

Never infer or invent the error-bar definition; ask. One error-bar call in the code does not prove every comparable panel has one: check panel by panel.

### Image-integrity minimum (per image panel)

```text
raw file:
processed file:
crop:
brightness/contrast/gamma:
pseudo-colour:
scale calibration:
stitching:
reuse in other figures:
quantification link:
```

Global adjustments are safer than local ones. If an adjustment changes the visibility of background or bands, flag it rather than normalising it away.

### Code review checklist (replaces the original automated source check)

When the student pastes plotting code, check each item and report PASS / WARN / FAIL:

| ID | What to look for | Result |
|---|---|---|
| SOURCE-SYNTAX | Code parses; obvious errors | FAIL if broken |
| FONT-FAMILY | Sans-serif family set (Arial first) | WARN if unset |
| FONT-SIZE | Any explicit size below 5 pt | FAIL |
| FONT-GLYPH-FLOOR | Maths-mode super/subscripts at 7 pt or less | WARN; suggest Unicode or larger parent |
| LEGEND-LABEL-CASE | `.title()`, `.capitalize()` or lower-case legend labels | WARN |
| INTERP-MONOTONIC | `np.interp` with x values that may be decreasing or unsorted | WARN; sort both arrays together or assert increasing |
| UNCERTAINTY-ENCODING | Means across seeds, folds or replicates plotted without spread | WARN |
| ROTATION-ANCHOR | Rotated text without `rotation_mode="anchor"` | WARN |
| ANNOTATION-WORKAROUND | Hard-coded label height (`LABEL_Y = ...`) or white `bbox` masks behind text | WARN |
| COLOR-MAP | `jet`, `rainbow`, `hsv` (or `rainbow()` in R) | FAIL |
| EDITABLE-TEXT | `svg.fonttype` not `"none"`, `pdf.fonttype` not 42 (Python); no svglite/cairo_pdf (R) | FAIL / WARN |
| EXPORT-VECTOR | Both SVG and PDF saved | FAIL if neither, WARN if one |
| EXPORT-RASTER | TIFF preview (PNG acceptable as WARN) | WARN |
| RASTER-DPI | dpi below 300 | FAIL; 600 is the default |
| FINAL-WIDTH | Width not about 89 mm (plus/minus 4) or 183 mm (plus/minus 6) | WARN |
| DATA-SAMPLING | `.sample(`, `head(`, slicing that drops data without a stated reason | WARN |
| DATA-EXCLUSION | `dropna`, `na.omit`, filters without recorded before/after counts | WARN |
| DEMO-DATA | Random or simulated data in a figure meant as a result | FAIL unless labelled a demo |
| LOG-GUARD | Log axis or `log()` without handling zeros and negatives | WARN |
| PANEL-ALIGNMENT-GATE | Multi-panel figure with no alignment check planned | WARN |
| BACKEND-EXCLUSIVE | Both matplotlib and ggplot2 (or R called from Python, or the reverse) for plotting | FAIL |

This is a source review, not proof that the figure or analysis is right. After it passes, the rendered figure still needs the panel audit below.

### Alignment rule (about 1.5 pt tolerance at final size)

- Panels in one row: common top and bottom plot-area edges and equal plot height.
- Three or four same-row panels with equal grid spans: equal plot widths. An intentionally wider hero panel needs a stated exemption for that panel only; do not loosen the tolerance.
- Panels in one column: common left and right edges and equal width.
- Spanning panels: share the outer edges of the panels they sit beside (a two-row hero panel aligns with the top of the upper small panel and the bottom of the lower one).
- Three or more panels: uniform repeated gutters.
- Panel letters: common y within rows, common x within columns. Place them at a fixed offset in points from the axes corner, not a shared axes-fraction offset (y = 1.02 is a different physical distance for tall and short panels).
- Plot areas never overlap.
- Measure plot-area rectangles, not tick-label edges: unequal tick-label widths are not misalignment.

Verdicts: single panel, not applicable; all within tolerance, PASS; any deviation, FIX BEFORE DELIVERY; a reviewable doubt, REVIEW REQUIRED; no measurements or groups available, NOT AUDITABLE (never report that as a pass). The optional measuring snippet in [colab-templates.md](colab-templates.md) prints the rectangles for a matplotlib figure.

### Collision categories

| Finding | Meaning | Action |
|---|---|---|
| text-text FAIL | Two text boxes overlap | Separate, shorten, rotate or resize |
| text-stroke FAIL | A line, marker, curve or error bar crosses text | Move the text; never hide the line with a white box |
| text-page-clipping FAIL | Text runs past the figure edge | Re-layout and re-export |
| text-fill-edge WARN | Text partly over a bar or cell edge | Inspect at final size; fix unless intentional and legible |
| text-image-edge WARN | Text partly over an image boundary | Check labels and scale bars at final size |
| text fully inside a fill or image | In-bar labels, heatmap values, image annotations | Informational |

Recheck after every change that can move layout (text, fonts, legend, data, error bars, panel size).

### Panel-by-panel audit

Never approve from a whole-page glance. One row per panel:

| Panel | Unique claim | Centre | Spread | Replicate unit | Labels | Alignment | Collision | Pass |
|---|---|---|---|---|---|---|---|---|
| a | the question only this panel answers | mean / median / raw | SD / SEM / CI / none + reason | seeds / subjects / experiments | exact display labels | group and deviation or exemption | findings | yes / no |

Cover each panel mentally: if the argument survives, merge or remove it. Compare repeated panels for consistent terms, uncertainty, axes and colours. After adding error bars, remove arrows or brackets that encode the same gap in the same place.

### Printed size in a manuscript (LaTeX theses and preprints)

- What matters is the size on the typeset page. Read caption and body sizes from the document; set figure text a little smaller than the caption (about 0.8–0.9 of it) unless the journal says otherwise.
- Three things change printed size silently: (1) rescaling on placement: draw at the text width, save without padding, and include the figure at natural size rather than `width=\textwidth`; (2) units: a TeX point is 1/72.27 inch, a PDF/matplotlib point 1/72 inch (390 TeX pt = 388.5 PDF pt); (3) typeface: fonts differ in x-height at the same nominal size.
- Verify by comparing the ink height of x-height letters (a, c, e, m, n, o, r, s, u, v, w, x, z) in the figure with the caption's on a rendered page; adjust by the measured ratio and regenerate every figure.
- Keep figure shapes consistent across a paper when the author asks (for example all 4:3), letting content choose within that rule; ask before breaking it.

### Multi-line labels

Matplotlib's line spacing differs between top- and centre-aligned text. Where multi-line labels sit side by side, place each line on its own baseline with one leading (about 1.2 times the font size). Break lines at natural word breaks and give labels in one row the same number of lines.

### Geometry and annotation placement

- Place labels from the data: `label_y = max(centre + spread) + margin`, recomputed after error bars are added.
- If a curve crosses a label, move the label beyond the data envelope.
- Measure gaps between the actual objects compared (tight bounding boxes), not whole raster rows.
- Equal y-coordinates can look uneven when bar heights create unequal whitespace; diagnose the perceived gap before moving aligned labels.
- When two panels need different colour encodings, keep them distinct but at similar saturation and lightness so the figure reads as one palette.

### Transformations and paired effects

- `numpy.interp` silently gives wrong answers if the x array decreases. Sort or reverse x and y together and assert x is increasing; a plausible-looking result is not evidence.
- When units are matched, look at paired differences: heterogeneity between units can hide a strong within-unit effect.
- Plan panels by claims, not one per data table.
