# Notice

This skill is adapted from **Geospatial Data QC** by isshikiayane — https://github.com/isshikiayane/research-workflow-skills/tree/HEAD/geospatial-data-qc
Source path `geospatial-data-qc` at commit `3d3cd18a97c49816adc35002f0f3aa41469a103d`.
Original license: MIT, from the repository's LICENSE file (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; inputs are pasted metadata, screenshots or table rows.
- The script `scripts/inspect_raster_metadata.py` (rasterio-based raster metadata comparison) replaced by an in-chat comparison checklist with the same fields and MATCH/DIFFERENT logic, plus an equivalent read-only Colab snippet.
- Added a short glossary (CRS, datum, raster, affine transform, nodata, resampling) for secondary school students, an output alignment table, and a no-invented-metadata rule.
- Removed the `agents/openai.yaml` interface file and the `$geospatial-data-qc` invocation example.
