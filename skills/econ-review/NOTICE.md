# Notice

This skill is adapted from **Econ Paper Review** by hanlulong — https://github.com/hanlulong/econ-paper-review-skill/tree/HEAD/econ-review
Source path `econ-review` at commit `f606772b0fd5257883fb4d2ef0fbea4faff0e023`.
Original license: PolyForm Noncommercial License 1.0.0 (full text, including its Required Notice, in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

Required Notice: Copyright 2026 Han Lulong

## Changes
- Rewritten for the Claude app with no installed tools. The Python toolchain (runtime setup, PDF ingestion and rendering, source manifests and query helper, JSON schemas and validators, timing telemetry, finalizer, PDF report generation, Review Desk viewer, multi-round reconciliation) removed; its method and checks kept as in-chat steps.
- The numerical recomputation script (`stat_recompute.py`) replaced by a table of the same checks (t from β/SE, F from t, shares, sums, sample-size drift, residual degrees of freedom, GRIM), run with a code tool when available or shown by hand.
- Twenty-five reference files condensed into four: reconstruction and audit; design lenses (presets, DiD, IV and RDD gates, inference, table and figure audits, governance, replication); literature and synthesis; comment style and output templates. Journal-policy and canonical-source links removed from the body.
- Outputs are markdown in the chat (referee report, editing comments, fix plan) instead of a validated file package with JSON ledgers and a PDF; replication code is read but not executed.
- Added calibration for student projects and plain-language glosses for secondary school students.

Use of this skill is limited to non-commercial purposes under its license.
