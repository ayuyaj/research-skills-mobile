---
name: map-research-sites
description: Validates a table of site longitudes and latitudes and draws a simple, reproducible, privacy-aware SVG map of research, sampling, survey, archaeological, ecological or field sites, applying a per-row public, generalized or restricted visibility rule with coordinate rounding, and records where the data and any boundary came from. Use when the student wants to map study sites, check coordinate ranges, hide sensitive locations, round coordinates before sharing, or make a simple location figure. Not for finding coordinates of private addresses, revealing sensitive locations, guessing coordinates, or inventing missing map data.
license: MIT
---

# Map Research Sites

Checks a table of site coordinates and turns it into a simple map image (SVG, a drawing format that stays sharp at any size), while protecting locations that should not be shared. Exact coordinates are treated as potentially sensitive: a public map is made only after a clear rule for what to show and how precisely.

## What to give me

- A table of sites, pasted as text (CSV or a typed table) or as a photo or screenshot of a spreadsheet. The columns are described in [references/input-and-map-spec.md](references/input-and-map-spec.md): `site_id`, `public_label`, `longitude`, `latitude`, `category`, `visibility`.
- Who will see the map (class, public poster, internal lab notes) and how precise the locations may be.
- Optionally, a boundary outline (a region or study-area shape) as GeoJSON text (a standard text format for map shapes), with where it came from and its licence.

If something is missing, ask one question at a time, starting with who the map is for.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide the visibility of each site and the rounding precision.

1. **Define the map's purpose.** Agree the audience, what the map is meant to show, the acceptable coordinate precision, and the rule for restricted locations (for example nests of endangered species, private land, archaeological sites at risk of looting, or participants' homes).
2. **Validate the table** with the checklist in [references/input-and-map-spec.md](references/input-and-map-spec.md). Confirm the coordinate system is WGS84 (the latitude/longitude system used by GPS and most phone maps) in decimal degrees. If coordinates are in degrees-minutes-seconds or another system, explain the issue and either convert with the student's agreement (showing the working) or stop. Report every error by row number and do not draw anything until all errors are fixed.
3. **Mark every row** as `public`, `generalized` or `restricted`. Every row that will be shown needs an explicitly safe `public_label`; never use a private name or the internal ID as a public label.
4. **Boundary (optional).** Use only a boundary the student provides. Record its source and reuse licence. Never guess a download link or licence terms. If the student has none, draw the map without one; do not invent an outline.
5. **Choose the mode and apply the policy.**
   - **Public mode (default):** drop `restricted` rows and round all remaining coordinates (default 2 decimal places, allowed 0–5).
   - **Internal mode:** keep exact coordinates and may include restricted rows. Use it only when the student confirms the map is for an authorized, non-public use.
   Show the sanitized table (label, rounded longitude, rounded latitude, category) and the included and omitted counts before drawing.
6. **Draw the SVG** following the map specification in the reference file. If a code or analysis tool is available, use it to compute the positions and build the SVG; otherwise compute them step by step with the projection formula (show the working for at least one point) and write the SVG by hand.
7. **Inspect the result:** label placement (no overlapping labels; nudge if needed), extent, point count, omitted count, grid labels, legend, boundary alignment, and the privacy note at the bottom. In public mode, check that no restricted label, site ID or exact coordinate appears anywhere in the SVG.
8. **Write the provenance record** (where everything came from) described in the reference file, and keep it with the figure.

### Rules

- Never infer missing coordinates, and never silently substitute made-up locations, boundaries or terrain.
- Never put private labels, site IDs, restricted coordinates or personal details in a public SVG or provenance record.
- Rounding reduces risk but does not guarantee anonymity. Two decimal places is roughly 1 km in latitude; longitude distance shrinks towards the poles. If a site could still be identified (for example, the only farm in a valley), increase generalization or omit the point.
- Keep the original table unchanged and treat the sanitized table as a new version.
- This map uses a simple longitude-latitude frame, not a map projection. Do not use it to measure distance or area, and do not add a scale bar or decorative north arrow that implies accuracy it does not have. For those needs, recommend proper mapping software (GIS, geographic information system) with a suitable projected coordinate system.
- Check the source and licence of every boundary, background map or inset before reuse.
- Do not look up coordinates for private addresses.

## Output

1. **Validation result:** passed, or a table of errors by row.
2. **Sanitized table** and counts: included, omitted (in public mode, report omitted restricted rows only as a count for the student, not in the provenance record).
3. **The SVG** in a fenced `svg` block. If the app can show a preview or create files, show it or offer `site-map.svg` for download; otherwise tell the student they can paste the code into a text file named `site-map.svg` and open it in a phone browser.
4. **Provenance record** (markdown table, format in the reference file).
5. **Coordinate-generalization rule** used, **boundary source and licence**, and any remaining disclosure risks or cartographic limits.

## Limits of the phone version

The original ran a bundled Python script that read a CSV file and a GeoJSON file, rendered the SVG, and wrote a provenance JSON file with SHA-256 checksums (digital fingerprints) of the data. Here Claude does the validation, rounding and drawing in the chat; checksums are included only if a code tool is available, otherwise the provenance record lists the data and settings without them.
