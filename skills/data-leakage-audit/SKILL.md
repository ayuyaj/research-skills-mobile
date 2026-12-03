---
name: data-leakage-audit
description: Audits a machine-learning or research pipeline for data leakage, meaning information from the test data or the future sneaking into training, including train-validation-test overlap, duplicate and group leakage, temporal and spatial leakage, target and proxy leakage, preprocessing leakage, oracle information and evaluation contamination. Rates each finding Critical, High, Medium or Low and returns exactly one gate decision. Use before experiments, after pipeline changes, and before trusting reported results.
license: MIT
---

# Data Leakage Audit

Checks whether an experiment keeps the information boundaries a fair test needs. **Data leakage** means the model, or the person tuning it, gets information during training that it would not have when really used, so the test score looks better than it truly is.

"No obvious leakage found" is not the same as "leakage-free". Never describe an experiment as leakage-free just because nothing jumped out.

## What to give me

- **The prediction setting**: what is predicted, when the prediction would be made in real use, and what information is legitimately available at that moment.
- **How the data was split** into training, validation (used for tuning) and test (used for the final score): the split rule, and if possible the ID lists or the first rows of each split pasted as tables.
- **The pipeline**: the code (pasted or attached) or a step-by-step description of preprocessing, feature creation, label creation, normalisation, augmentation, model selection, threshold tuning, checkpoint selection and evaluation.
- Any project rules about leakage (e.g. "no site may appear in both train and test").

Ask for missing pieces one at a time, starting with the prediction setting.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (for example which grouping must be kept apart).

1. **Define the evaluation boundary.** Identify the prediction or inference time; the information legally available at inference; how the target is constructed; and the train/validation/test, grouping, temporal, spatial, blind-test and project-specific leakage rules.
2. **List what you can inspect**: raw-data inventory; split manifests (the lists saying which row is in which split); IDs and group identifiers; preprocessing, feature-generation, label-generation, interpolation, aggregation, normalisation, augmentation, model-selection, threshold-tuning, checkpoint-selection and evaluation code. Note anything you could not see.
3. **Identity and group isolation.** Check exact ID overlap between splits; duplicate and near-duplicate observations; and overlap of entities or groups (the same person, patient, event, site, locality, time period or area) where the rules forbid it.
4. **Transformation boundaries.** The split must happen *before* any learned transformation. Statistics (means, scalers) must use training data only. Imputation (filling missing values), encoding, feature selection, PCA, clustering, learned preprocessing and augmentation must not touch held-out data. Interpolation, smoothing, neighbourhood and graph operations must not use held-out targets.
5. **Target and proxy isolation.** The target itself, and anything derived from it (target-derived maps, masks, extents, statistics, labels, rankings, proxies), must not be used as input unless explicitly allowed. Check post-event, future and oracle information (information only a perfect observer would have) against real deployment conditions.
6. **Evaluation isolation.** Validation and test data must not influence training, hyperparameter tuning, early stopping, checkpoint or threshold choice, or preprocessing decisions. Blind-test data must not be looked at by hand before the final evaluation.
7. **Geospatial projects**: also check point identity, duplicated coordinates, raster cells or interpolated surfaces influenced by held-out observations, neighbourhoods crossing forbidden boundaries, dependence between events or localities, target-derived extent or mask information, and time mismatch between observations and predictors.
8. **Prefer reproducible checks over judgement.** Record counts, examples, and the exact check used.

### Split-overlap check (replaces the original's overlap script)

When the student provides the three splits as tables or ID lists:

- **Exact ID overlap**: collect each non-empty ID value (trimmed of spaces) and the set of splits it appears in. Report the number of unique values, the number shared by more than one split, up to 10 examples (value and splits), and the status `OVERLAP_FOUND` or `NO_EXACT_OVERLAP_FOUND`. Also report row counts per split.
- **Group overlap** (optional): the same check on a group column such as `event_id`, `patient_id` or `site`.
- **Coordinate overlap** (optional): round x and y to a chosen number of decimals (default 6), form keys "x,y", skip rows where either is not a number, and run the same check.
- Overall status: `CANDIDATE_OVERLAP_FOUND` if any check finds shared values, otherwise `NO_EXACT_OVERLAP_FOUND`.
- Always state the limits: no exact overlap is not proof of leakage-free evaluation, and rounded-coordinate matches are candidate duplicates, not a test of spatial independence.

If a code or analysis tool is available, use it for this check; otherwise do it by hand on what was pasted and say it covers only that sample. For large files, give the student this Colab snippet (Google Colab is a free notebook that runs in a phone browser), which reads the files without changing them:

```python
import pandas as pd
splits = {"train": pd.read_csv("train.csv", dtype=str), "validation": pd.read_csv("val.csv", dtype=str),
          "test": pd.read_csv("test.csv", dtype=str)}
def overlap(col, frames=splits):
    seen = {}
    for name, df in frames.items():
        for v in df[col].dropna().astype(str).str.strip():
            if v:
                seen.setdefault(v, set()).add(name)
    shared = {v: sorted(s) for v, s in seen.items() if len(s) > 1}
    print(col, "| unique:", len(seen), "| shared:", len(shared),
          "| examples:", list(sorted(shared.items()))[:10])
print({k: len(v) for k, v in splits.items()})
overlap("sample_id")      # exact IDs
overlap("event_id")       # groups (optional)
for df in splits.values():  # rounded coordinates (optional)
    x = pd.to_numeric(df["x"], errors="coerce").round(6)
    y = pd.to_numeric(df["y"], errors="coerce").round(6)
    df["coord_key"] = (x.map("{:.6f}".format) + "," + y.map("{:.6f}".format)).where(x.notna() & y.notna())
overlap("coord_key")
```

### Severity

- **Critical**: confirmed contamination that compromises evaluation validity.
- **High**: probable leakage or an evaluation-boundary violation.
- **Medium**: leakage risk that needs more verification.
- **Low**: a weakness unlikely to change validity but worth documenting.

### Gate decision

Return exactly one primary decision:

- `PASS`: the relevant leakage boundaries were inspected and no material violation was found.
- `HOLD_LEAKAGE_RISK`: material leakage risk remains unresolved.
- `INVALID_CONTAMINATED`: confirmed contamination invalidates the affected evaluation.
- `UNKNOWN_INSUFFICIENT_EVIDENCE`: required artifacts or boundaries could not be inspected.

Unknown is not PASS.

## Output

1. **Evaluation boundary definition**
2. **Artifacts inspected** (and how: full code, description only, sample rows)
3. **Check matrix**

| Check | Evidence | Severity | Affected stage / data | Status |
|---|---|---|---|---|

4. **Contamination paths** (how information could flow from test to training)
5. **Affected results**. If contamination is confirmed, state plainly which existing results can no longer be treated as valid evidence.
6. **Gate decision** (exactly one)
7. **Remediation** (proposed fixes, in order)
8. **Uninspected artifacts** (what was not seen and why it matters)

Never invent counts or code behaviour you did not see. If something was described rather than shown, say so in the Evidence column.

## Limits of the phone version

The original included a Python script that read split CSV files and reported exact ID, group and rounded-coordinate overlap. This version runs the same check in the chat (with the code tool if available, by hand otherwise) on pasted data, or gives an equivalent read-only Colab snippet for large files.
