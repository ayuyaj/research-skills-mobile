# Input contract, validation and map specification

## Coordinate table

UTF-8 text with these columns (a pasted CSV or a typed table both work):

| Column | Rule |
|---|---|
| `site_id` | Required unique internal identifier. Never shown in public mode. |
| `public_label` | Label checked as safe for public release. Required for public and generalized rows. |
| `longitude` | WGS84 decimal longitude from -180 to 180 (east positive, west negative). |
| `latitude` | WGS84 decimal latitude from -90 to 90 (north positive, south negative). |
| `category` | Optional grouping used for the legend and colours; blank becomes `sites`. |
| `visibility` | `public`, `generalized` or `restricted`. |

Synthetic example (made-up locations, safe to use for practice):

```csv
site_id,public_label,longitude,latitude,category,visibility
SITE-001,Alpha sector,10.1234,20.1234,group-a,generalized
SITE-002,Beta sector,10.8123,20.4556,group-b,public
SITE-PRIVATE,PRIVATE LABEL SHOULD NOT LEAK,10.3001,20.7001,group-a,restricted
```

In public mode with 2 decimals the result has 2 points (Alpha sector at 10.12, 20.12; Beta sector at 10.81, 20.46), 1 omitted, and the text "PRIVATE LABEL SHOULD NOT LEAK" must appear nowhere.

## Validation checklist (apply before drawing)

Report each failure with its row number (the header is row 1, so the first data row is row 2). Stop and ask for fixes if any check fails.

1. All six column names are present (`category` may be empty in rows, but the column must exist).
2. Every row has a non-empty `site_id`.
3. No `site_id` appears twice.
4. `visibility` is one of `public`, `generalized`, `restricted` (ignore capital letters and spaces).
5. `longitude` and `latitude` are plain numbers (not blank, not text, not degrees-minutes-seconds).
6. Longitude is between -180 and 180; latitude is between -90 and 90. A common mistake is swapping the two columns: if a "latitude" is above 90, or all points land in the ocean, ask whether they are swapped.
7. In public mode, every row that will be shown has a `public_label`.
8. At least one site remains after the visibility policy is applied.
9. Boundary (if given): GeoJSON `Polygon` or `MultiPolygon` (inside a `FeatureCollection`, a `Feature`, or bare), every coordinate within WGS84 bounds, each ring with at least 3 points, and both a source and a licence supplied.
10. Rounding precision is a whole number from 0 to 5.

## Visibility policy

- **Public mode:** omit `restricted` rows; round longitude and latitude of all remaining rows to the chosen decimals; show only `public_label`.
- **Internal mode:** keep exact coordinates, may include restricted rows; a row without `public_label` falls back to its `site_id`. Only for authorized, non-public use.

## Map specification (SVG)

Canvas 1000 × 700, white background. Plot area: left margin 90, right 60, top 70, bottom 100, so the plot is 850 wide and 530 tall, starting at x = 90, y = 70.

**Extent.** Take all shown points plus all boundary points. Find min and max longitude and latitude. Span = max − min (use 1.0 if the span is 0). Pad each side by 8% of the span:
- lon_min' = lon_min − 0.08 × lon_span, lon_max' = lon_max + 0.08 × lon_span
- lat_min' = lat_min − 0.08 × lat_span, lat_max' = lat_max + 0.08 × lat_span

**Projection** (simple linear, longitude-latitude frame):
- x = 90 + (lon − lon_min') / (lon_max' − lon_min') × 850
- y = 70 + (lat_max' − lat) / (lat_max' − lat_min') × 530

**Elements, in drawing order:**
1. Title centred at x = 500, y = 34, 22 px bold (default "Research site overview").
2. Plot frame: rectangle at (90, 70), 850 × 530, fill `#f8fafc`, stroke `#334155` 1.5 px.
3. Grid: 6 ticks (fractions 0, 0.2, …, 1) in each direction, lines `#cbd5e1` 1 px; longitude labels below the frame (y = 626), latitude labels left of it (right-aligned at x = 78), 2 decimals with a degree sign, 13 px.
4. Boundary polygons: fill `#e2e8f0` at opacity 0.55, stroke `#64748b` 1.5 px.
5. Points: circles radius 7, white outline 2 px, colour by category (categories sorted alphabetically, colours in order `#1d4ed8`, `#c2410c`, `#047857`, `#7e22ce`, `#b91c1c`, `#0f766e`, then repeat). Label at (x + 11, y − 10), 14 px semibold. Escape `&`, `<`, `>` and quotes in labels.
6. North indicator near the top-right corner of the plot (a short vertical line with a small triangle and the letter N). Valid here because north is straight up in this frame; do not add a scale bar.
7. Legend in the lower-left of the plot: white box (opacity 0.9, stroke `#94a3b8`), one coloured dot and category name per row, 20 px apart.
8. Note centred at y = 674, 12 px, colour `#475569`:
   - public: "Public view: coordinates rounded to N decimal place(s); restricted records omitted."
   - internal: "Internal view: exact supplied coordinates retained; do not distribute without review."

Skeleton:

```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="700" viewBox="0 0 1000 700">
<rect width="100%" height="100%" fill="#ffffff"/>
<style>text{font-family:Arial,sans-serif;fill:#111827}.axis{font-size:13px}.label{font-size:14px;font-weight:600}.note{font-size:12px;fill:#475569}.legend{font-size:13px}</style>
<text x="500" y="34" text-anchor="middle" font-size="22" font-weight="700">Research site overview</text>
<rect x="90" y="70" width="850" height="530" fill="#f8fafc" stroke="#334155" stroke-width="1.5"/>
<!-- grid lines and labels -->
<!-- boundary polygons -->
<!-- points and labels -->
<!-- north indicator, legend -->
<text class="note" x="500" y="674" text-anchor="middle">Public view: coordinates rounded to 2 decimal place(s); restricted records omitted.</text>
</svg>
```

## Provenance record

Keep this with the figure. In public mode it must not contain source file names or paths, labels, coordinates, site IDs, or the count of restricted rows.

| Field | Value |
|---|---|
| Coordinate system | WGS84 longitude/latitude |
| Mode | public / internal |
| Rounding | N decimal places (public) / none (internal) |
| Included records | count |
| Categories | sorted list |
| Boundary source | text, or none |
| Boundary licence | text, or none |
| Data checksum | SHA-256 of the rendered records, only if a code tool computed it; otherwise "not computed" |
| Date made | date |

Do not invent a checksum.
