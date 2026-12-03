# Best practices for scientific diagrams

Use this file twice: to decide what to build into the diagram, and to judge the result. Numbers below are starting points; the target journal and article type decide the real requirements, and a venue's policy on AI-generated artwork must be checked separately.

## Scientific integrity before styling

Every entity, count and relationship must come from source material. For CONSORT 2025 (item 22a, the participant flow diagram), keep allocation, receipt of the intervention, discontinuation, follow-up and the primary-outcome analysis set distinct. For PRISMA 2020, choose the right flow-diagram template and keep records, reports and studies as different units. Never fill in an omitted number or turn a missing outcome into an automatic exclusion from analysis.

## File formats

- **Vector (preferred for diagrams):** PDF (common for line art and LaTeX; acceptance varies by venue), EPS (legacy, still accepted; can be made from PDF), SVG (web-friendly, editable, not accepted everywhere).
- **Raster (when necessary):** TIFF (professional standard, lossless LZW, at least 300 dpi at final size; microscopy and photographs), PNG (lossless; online material and slides; at least 300 dpi for print).
- **Avoid for diagram masters:** JPEG (lossy, damages text and lines), GIF (few colours), BMP (huge files).

## Resolution

Effective resolution = pixels / inches at final size. Example: 2400 x 1800 pixels printed 8 x 6 inches gives 2400 / 8 = 300 dpi (acceptable). Photographic targets commonly start at 300 ppi; line art may need more. Screen quality depends on pixel size and display size, not the DPI number stored in the file. Changing DPI metadata or upsampling cannot recover detail.

## Size

Choose the venue and article type first. Nature's main-figure guide lists 89 mm (single column) and 183 mm (double column) widths, with separate rules for Extended Data; other publishers differ, so do not reuse Nature sizes for Science, Cell, PLOS or IEEE without checking. Design at final print size, use the venue's template if there is one, leave margins, and test at final size.

## Typography

- Fonts: Arial, Helvetica or Calibri (sans-serif); Times New Roman acceptable for mathematics-heavy figures; no decorative or script fonts.
- Sizes at final print size: minimum 6 to 7 pt (journal dependent); axis labels 8 to 9 pt; figure labels 10 to 12 pt; panel labels (A, B, C) 10 to 14 pt bold.
- Sentence case ("Time (seconds)", not "TIME (SECONDS)"); units in parentheses ("Temperature (°C)"); abbreviations spelled out in the caption; avoid rotated text except y-axis labels.
- **No figure numbers in the diagram** ("Figure 1:", "Fig. 1"); the document adds them.

## Line weights

Outlines 0.5 to 1.0 pt; connectors and arrows 1.0 to 2.0 pt; emphasis 2.0 to 3.0 pt; minimum visible 0.25 pt at final size. Same weight for similar elements; vary weight to show hierarchy; avoid hairlines.

## Accessibility

**Okabe-Ito palette** (a good start; no palette guarantees accessibility for every viewer, background or pair):

| Colour | Hex | RGB |
|---|---|---|
| Orange | #E69F00 | 230, 159, 0 |
| Sky blue | #56B4E9 | 86, 180, 233 |
| Green | #009E73 | 0, 158, 115 |
| Yellow | #F0E442 | 240, 228, 66 |
| Blue | #0072B2 | 0, 114, 178 |
| Vermillion | #D55E00 | 213, 94, 0 |
| Purple | #CC79A7 | 204, 121, 167 |
| Black | #000000 | 0, 0, 0 |

Alternatives: ColorBrewer qualitative sets (Set2, Paired, Dark2) with its colour-blind-safe filter; sequential Blues, Greens, Oranges; diverging RdBu or PuOr. Avoid red with green (unless backed by labels or shapes), blue with purple, yellow with light green.

**Redundant encoding** (never colour alone): shape plus colour (circle blue = condition A, square orange = B, triangle green = C); line style plus colour (solid, dashed, dotted); pattern fill plus colour (solid, stripes, cross-hatch); direct labels.

**Grayscale:** every diagram must still work in grayscale: use light, medium and dark shades, patterns, line styles and direct labels; test with a grayscale copy.

**Contrast (WCAG 2.2 web targets, useful checks rather than a journal rule):** normal text 4.5:1; large text (18 pt regular or 14 pt bold) 3:1; necessary graphical objects 3:1 against adjacent colours. Dark text on light backgrounds; avoid yellow or light grey on white; white text on dark fills needs larger fonts.

**Captions** must give the diagram type, spell out every abbreviation, explain symbols, colours and line styles, give sample sizes where relevant, explain statistical annotations and point to methods. Example: "Participant flow diagram following CONSORT guidelines. Rectangles represent study stages, with participant numbers (n) shown. Exclusion criteria are listed beside the screening stage. In this illustrative complete-case example, primary-outcome analysis included n=325 participants (160 and 165); 25 lacked primary-outcome measurements."

## Design principles

- **Simplicity:** remove every element that adds no information; split complex content into panels or an overview plus details; most important elements largest, darkest and central.
- **Consistency:** the same shape and colour mean the same thing within a figure and across the paper; same arrow style for the same relationship; same notation as the text.
- **Professional appearance:** align to a grid, space evenly, centre labels in shapes, use white space to group, leave margins, no jagged lines or overlapping text.

## Common pitfalls and fixes

1. **Overcomplicated:** split into panels, move detail to supplementary figures.
2. **Inconsistent styling:** one palette and style for the whole paper; write the style down.
3. **Poor label placement:** labels outside shapes when crowded, leader lines for distant labels, enough contrast.
4. **Tiny text:** design at final size; minimum 7 to 8 pt; shorten labels.
5. **Ambiguous arrows:** different styles for different meanings, labels on arrows, a legend for arrow types.
6. **Too many colours:** 3 to 5 at most, used for meaning, with redundant encoding.

## Venue notes (check the current instructions for the exact journal)

- Nature: 89 or 183 mm widths for main figures, editable vector artwork for line drawings where possible, at least 300 dpi for photographs at use size, RGB recommended; upsampling cannot add detail.
- PLOS ONE: TIFF or EPS, 300 to 600 dpi, explicit width and height limits in its current table.
- IEEE: follow its current graphics guide for size, format, resolution, fonts and colour; do not assume all print is grayscale.
- Science and Cell: check exact dimensions and stage-specific rules on their author pages; no numbers are asserted here.

## Quality checklist (final)

Content and science:
- [ ] Every component, count and relationship matches the source; nothing invented
- [ ] Counts reconcile (flow diagrams); units included
- [ ] Every label spelled correctly; abbreviations defined in the caption

Look:
- [ ] No overlapping or clipped text; arrows connect the intended elements
- [ ] Elements aligned, consistent spacing, clear hierarchy
- [ ] Consistent with the other figures in the document

Accessibility:
- [ ] Colour-blind-safe palette and redundant encoding
- [ ] Readable in grayscale
- [ ] Text at least 7 to 8 pt at final size; adequate contrast

Publication fit:
- [ ] Correct format (vector preferred), enough resolution at final size, correct width
- [ ] Fonts embedded in PDF; no compression artefacts
- [ ] Caption written; figure referenced in the text; figure number matches
- [ ] Source (specification, code) and review records kept with the figure

## Testing

Print or view at final size; make a grayscale copy; zoom to 400% and 25%; view on a phone and a larger screen; use a colour-blindness simulator and a contrast checker if available; for PDFs check fonts are embedded and file size is within the limit.

These checks support review; they do not guarantee scientific correctness, accessibility or acceptance by a publisher.
