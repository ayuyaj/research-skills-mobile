---
name: geospatial-data-qc
description: Quality-checks geospatial datasets (rasters, vector layers, point data, elevation or terrain models, satellite and remote-sensing images) and pipelines for coordinate reference system, datum, units, grid alignment, resolution, timing, geometry validity, coverage, nodata values, spatial joins and cross-source compatibility, quantifies defects, and returns exactly one gate decision. Use before map analysis, machine-learning experiments, reprojection, stacking rasters or spatial evaluation. It proposes fixes but never silently changes the data.
license: MIT
---

# Geospatial Data QC

Decides whether map data are internally valid and compatible with each other for the planned analysis. Preserve the original data: never silently repair, reproject, resample, shift, fill or reinterpret it.

Key terms, explained once:
- **CRS** (coordinate reference system): the rule that turns coordinates into places on Earth, often given as an EPSG code such as EPSG:4326 (latitude/longitude) or a UTM zone in metres.
- **Datum**: the model of Earth's shape the coordinates are measured against. A **vertical datum** is the zero level for heights (e.g. mean sea level versus an ellipsoid).
- **Raster**: a grid of pixels (cells), like a satellite image or elevation model. **Vector**: points, lines and polygons.
- **Affine transform / grid origin**: the numbers that place the raster grid on the map (top-left corner and pixel size).
- **Nodata**: the special value that means "no measurement here".
- **Resampling**: recomputing pixel values onto a new grid (nearest-neighbour for categories, bilinear or similar for continuous values).

## What to give me

- **What the analysis is** (one or two sentences) and which layers go into it.
- **Metadata for each layer**, in any form: pasted output of `gdalinfo` or `ogrinfo`, the layer-properties text from QGIS or ArcGIS, a screenshot of that panel, the header of a GeoJSON or CSV, or a data description from the provider.
- For point or table data: the first rows pasted as a table, the column meanings, and row counts.
- Dates of acquisition and of the event being studied, where timing matters.

If the student cannot get metadata on a phone, offer the read-only Colab snippet below (Google Colab is a free notebook that runs in a phone browser), which prints the same fields without changing any file. Ask for one layer at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (for example which layer is the reference grid and which repair to apply).

1. **Inventory every source**: provenance (who made it, how), format, geometry or raster type, CRS, horizontal and vertical datum, units, expected extent, temporal coverage, nodata, and resolution or positional precision.
2. **For rasters**, record CRS, dimensions (width × height), pixel size, affine transform, grid origin, bounds, resolution, nodata, data type, bands, units, mask convention, orientation and alignment.
3. **Raster comparison against a reference** (replaces the original's metadata script). Pick a reference raster (default: the first, or the one the student names). For every other raster compare **CRS, width, height, transform and resolution**. Report MATCH if all five are identical, otherwise DIFFERENT with each differing field shown as reference versus candidate. Overall: MATCHES_REFERENCE or DIFFERENCES_FOUND. A DIFFERENT result needs an intentional, documented transformation and resampling decision before any pixel-by-pixel use. Matching metadata does **not** prove vertical-datum, unit, meaning or timing compatibility.
4. **Before stacking or pixel-wise comparison**, verify that CRS, extent, resolution, grid alignment, resampling method (categorical versus continuous interpolation) and nodata handling were all made consistent on purpose.
5. **Elevation, terrain, water level, depth or height**: verify horizontal and vertical datum, what the value means, units, reference surface, sign convention (is depth positive downward?), and plausible range. Never assume vertical compatibility because the horizontal CRS matches.
6. **Remote sensing**: check acquisition time versus event timing, sensor, band and polarization, preprocessing history, resolution, reprojection or resampling history, and invalid pixels (clouds, shadows, fill values).
7. **Points and vectors**: check coordinate order (latitude/longitude swapped?), geometry validity, null, empty or impossible geometries (e.g. latitude above 90), duplicates, coverage, outliers, spatial-join cardinality (does each point match exactly one polygon, or none, or several?), boundary effects and unmatched features.
8. **Point-to-raster extraction**: verify coverage, that each point maps to the intended cell, nodata at those cells, correct CRS and transform used for extraction, and duplicate points or cells.
9. **Compare timing and space across sources** (do the layers cover the same period and area?).
10. **Ask for a visual check** (a screenshot of layers overlaid) whenever metadata cannot settle alignment, geometry, masks or offsets.
11. **Quantify defects** instead of only describing them: counts, percentages, offset sizes in metres or pixels. If a code or analysis tool is available, use it for the counts on pasted data; otherwise count by hand on what was pasted and say it covers only that sample.

Never invent metadata values. If a field is not in what the student gave, write "unknown" and say how to obtain it.

### Gate decision

Return exactly one primary decision:

- `PASS`: relevant spatial, temporal, unit, datum and alignment checks passed.
- `HOLD_DATA_QC`: one or more material compatibility issues remain unresolved.
- `FAIL_DATA_INCOMPATIBLE`: a confirmed incompatibility makes the intended analysis invalid without correction.
- `UNKNOWN_INSUFFICIENT_METADATA`: required metadata or source information is unavailable.

## Output

1. **Dataset inventory** (one row per source).
2. **CRS / datum / unit matrix** and, for rasters, the **alignment matrix**:

| Raster | CRS | Width × height | Transform | Resolution | Nodata | Status vs reference |
|---|---|---|---|---|---|---|

3. **Temporal consistency** notes.
4. **Quantified defects**: defect, layer, count or size, severity, likely cause.
5. **Affected artifacts** (which layers, analyses or results are affected).
6. **Gate decision** (exactly one).
7. **Recommended repair, quarantine or verification**, proposed only. Corrections that alter original data are never done silently; the student decides.

### Read-only metadata snippet for Colab

```python
# Prints raster metadata and compares each raster with a reference. Changes no files.
# In Colab, upload the files first (folder icon on the left).
!pip install -q rasterio
import rasterio

paths = ["dem.tif", "extent.tif", "label.tif"]   # first one is the reference
def meta(p):
    with rasterio.open(p) as d:
        return {"path": p, "driver": d.driver, "crs": str(d.crs) if d.crs else None,
                "width": d.width, "height": d.height, "count": d.count,
                "dtypes": list(d.dtypes), "nodata": d.nodata,
                "transform": list(d.transform), "bounds": list(d.bounds),
                "resolution": list(d.res)}
records = [meta(p) for p in paths]
ref = records[0]
for r in records:
    print(r)
for r in records[1:]:
    diff = {f: (ref[f], r[f]) for f in ("crs", "width", "height", "transform", "resolution") if r[f] != ref[f]}
    print(r["path"], "MATCH" if not diff else "DIFFERENT", diff)
```

## Limits of the phone version

The original included a Python script (using the rasterio library) that read raster files directly and compared them with a reference. This version applies the same comparison as a checklist to metadata the student pastes or photographs, and offers the same read-only check as a Colab snippet. Unless the chat's code tool can read an uploaded file and has the needed libraries, raw GeoTIFF or shapefile data can't be opened in the chat, so pixel-level and geometry-level checks depend on what the student can export.
