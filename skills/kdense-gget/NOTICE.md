# Notice

This skill is adapted from **gget** by K-Dense-AI — https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/gget

Source path `skills/gget` at commit `4c84072e38c381581b8217a314211d24cc20a4d3`.

Original license: BSD-2-Clause, declared in the skill's frontmatter ("BSD-2-Clause license"); the repository's top-level LICENSE.md is MIT (Copyright (c) 2025 K-Dense Inc.). The BSD-2-Clause text is in LICENSE.txt. (The gget software itself is a separate project by Luebbert and Pachter and is not included here.)

Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes

- Renamed to `kdense-gget` and rewritten for a student using the Claude app on a phone: every lookup can run in Google Colab or by hand on the database's own website; Claude plans, writes code or click paths, and checks pasted results.
- The three helper scripts (single-gene profile, enrichment pipeline, batch BLAST and alignment) became Colab cells that keep their checks: exact symbol match, no empty files on failure, species limits, background-in-universe check, full library names, adjusted p-values, "no rows is not a negative result".
- The module catalog, module reference and database-contract files were merged into one reference with a website equivalent for each module; command-line syntax, local install instructions and per-endpoint transport details were condensed.
- Dropped as not usable on a phone: local DIAMOND and MUSCLE binary setup, COSMIC scripted downloads, large viral and single-cell downloads, the deprecated AlphaFold and GPT wrappers, and the citation request for the skill library.
- Kept the interpretation cautions (genomic vs CDS sequence, HGVS positions, capped and partial results, association is not causation, service failure is not absence).
