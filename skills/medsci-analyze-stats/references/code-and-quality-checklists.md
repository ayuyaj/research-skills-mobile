# Code patterns and quality checklists

The original skill ran small checker programs on the data and on the generated code. Here Claude
applies the same checks by reading the data or code in the chat, and can give the student the
short Python snippets below to run in a browser notebook.

## 1. Separation checklist (before fitting any logistic model)

Separation means a predictor (or a combination of predictors) predicts the outcome perfectly or
almost perfectly. Then no finite maximum-likelihood estimate exists, and the failure is silent: the
software returns an odds ratio near 0 or enormous, P ≈ 0.99, and an AUC that ends up in a table.
Pathognomonic imaging signs (T2-FLAIR mismatch, string sign, halo sign) cause it routinely: 100%
specificity means an empty cell by construction. This is arithmetic on the data, not inference, so
it can be checked in advance.

Steps:
1. Confirm the outcome has exactly two distinct values (ignoring blanks such as "", NA, n/a, nan,
   null, none, ".").
2. For each predictor, use only rows where both predictor and outcome are present.
3. **Categorical predictor** (up to about 10 levels): cross-tabulate level × outcome.
   - Any cell = 0 → **COMPLETE_SEPARATION** (Major; the MLE does not exist).
   - Any cell between 1 and 4 (below the sparsity floor of 5) → **QUASI_SEPARATION** (Major; the
     estimate is unstable and its CI untrustworthy even if the model converges).
4. **Continuous predictor**: compare the outcome groups' ranges.
   - Ranges do not overlap (max of one group < min of the other) → COMPLETE_SEPARATION.
   - Ranges touch only at a tied boundary value → QUASI_SEPARATION.
5. A column with many non-numeric levels is probably an identifier: skip it and say so.
6. **Two or more predictors**: they can separate the outcome **jointly** even when each passes
   alone (for example y = 1 exactly when x1 > x2). Check jointly with R
   `detectseparation` (`glm(..., method = "detect_separation")`) or the linear-programming test it
   uses. If the joint check was not run, say so and do not claim the model is safe.
7. Verdict: model safe only if nothing fired **and** the joint check was run (or only one predictor).

Remedies (a design decision for the student, not a numerical fix):
- **Firth's penalised likelihood** (R `logistf`) keeps one model with finite estimates.
  statsmodels has no Firth fit; `fit_regularized` is a lasso, not Firth.
- **Two-stage rule**: classify sign-positive cases directly; model only the sign-negative rest.
  Usually the clinically meaningful design for a pathognomonic sign, because a sign-positive
  patient is already diagnosed.

```python
import pandas as pd
df = pd.read_csv("cohort.csv"); outcome = "idh_mutant"; floor = 5
for col in [c for c in df.columns if c != outcome]:
    d = df[[col, outcome]].dropna()
    if d[col].nunique() <= 10:
        tab = pd.crosstab(d[col], d[outcome]); m = tab.values.min()
        verdict = "COMPLETE_SEPARATION" if m == 0 else "QUASI_SEPARATION" if m < floor else "ok"
        print(col, verdict); print(tab, "\n")
    elif pd.api.types.is_numeric_dtype(d[col]):
        g = d.groupby(outcome)[col].agg(["min", "max"])
        a, b = g.iloc[0], g.iloc[1]
        if a["max"] < b["min"] or b["max"] < a["min"]:
            print(col, "COMPLETE_SEPARATION (ranges do not overlap)")
        elif a["max"] == b["min"] or b["max"] == a["min"]:
            print(col, "QUASI_SEPARATION (ranges touch at a tie)")
        else:
            print(col, "ok")
    else:
        print(col, "skipped: many non-numeric levels (identifier?)")
print("Joint separation across predictors NOT checked here; use R detectseparation.")
```

## 2. Generated-code checklist (before handing over any script)

Go through every script line by line. Fix all **Major** items; fix Flags when tidying; resolve or
explain Minor items.

| Check | Severity | What to look for |
|---|---|---|
| Missing seed | Major | Any randomness (np.random, random.sample/shuffle/choice, default_rng, RandomState, train_test_split, KFold, ShuffleSplit, resample, bootstrap, permutation; R sample, rnorm, runif, rbinom, rpois, boot, createDataPartition) with no seed set using a real value. Also an explicitly unseeded generator (`default_rng()`, `RandomState(None)`, `np.random.seed()`, `set.seed(NULL)`) even if a seed is set elsewhere. Mentions in comments do not count. |
| Hard-coded data | Major | A hand-typed, table-shaped list of numbers (about 12+ numbers in one literal next to a file read, or 24+ anywhere). Rule: read the file and subset it; never type data into code. |
| Absolute path | Major | Paths like /Users/..., /home/..., C:\..., ~/Documents, ~/Desktop, ~/Downloads. Not portable and may leak a name. Use relative file names. |
| Overwriting the source | Major | The same file name read as input and written as output. Never modify raw data; write derived files under a new name. |
| Debug leftovers | Flag | breakpoint(), pdb.set_trace(), browser(), debug(), print("debug"/"here"/"test"), TODO/FIXME/XXX. |
| Unused import | Flag | (Python) an imported name never used. |
| Student t by default | Minor | (Python) scipy `ttest_ind(...)` without `equal_var`: scipy's default is Student's pooled t. Set `equal_var=False` (Welch) or state why Student. R's `t.test()` is Welch by default. |
| Penalised odds ratios | Minor | (Python) scikit-learn `LogisticRegression(...)` with none of `penalty`, `C`, `l1_ratio`, in code that exponentiates `coef_`: default L2 penalty at C = 1 shrinks the ORs. Use statsmodels, or turn the penalty off explicitly. |

Report the checklist under the code as "pass" or "fixed" per row.

## 3. Rating-encoding checklist (confidence-weighted reader scores)

When a reader study turns (binary call × confidence 1..K) into one score for ROC/AUC, the score
must rise strictly in "evidence for positive" along this order:

negative call with highest confidence (lowest score) → … → negative, lowest confidence →
positive, lowest confidence → … → positive, highest confidence (highest score).

Write out the score for each of the 2K cells in that order and check each step:
- Two neighbouring cells with the **same** score → collision (a folded or mirrored encoding maps
  opposite evidence to one value). Classic bug: `score = confidence if positive else (K+1) − confidence`.
- A later cell with a **lower** score → inversion.
- A missing cell → incomplete encoding.

Any collision or inversion: fix the encoding before computing AUC. A correct encoding: negatives
`K + 1 − confidence` (1..K), positives `K + confidence` (K+1..2K). Example with K = 5: negatives 5, 4,
3, 2, 1 for confidence 1–5; positives 6, 7, 8, 9, 10.

## 4. Binary diagnostic accuracy run with a written record

For **prespecified 0/1 predictions** on **independent units** (one row per patient, case, exam):
- Required columns: a unique non-empty unit ID, truth (0/1, positive = 1) and prediction (0/1).
  Refuse scores, other labels or rounded percentages; never reconstruct raw rows from a paper's
  rounded results. This run does not choose thresholds, compute AUC or compare models.
- Missing labels: stop by default. Complete-case only with a justified plan; record input rows,
  included rows, excluded rows and missing counts per column.
- Real data must be declared de-identified and authorised by the student.
- Compute TP, FP, TN, FN; sensitivity (TP+FN), specificity (TN+FP), PPV (TP+FP), NPV (TN+FN),
  accuracy (all included rows), each with a Wilson 95% CI (no continuity correction). A zero
  denominator is undefined, never 0. Keep full precision in the CSV; round only for display.
- Confusion-matrix figure with cell percentages of all included rows, ordered [0, 1].
- Record (in the output list below): date, data file name and version, the declared unit, column
  names, exact counts, each metric's numerator and denominator, package versions and seed.
  This record does not establish study validity, label correctness, independence, privacy
  clearance or reuse rights.

## 5. Output list

After the analysis, give the student this list to save next to the code and outputs:

```markdown
# Analysis Outputs
Generated: {YYYY-MM-DD}
Study type: {type}
Script: {file name}   Data file: {name, version/date}   Seed: 42
Software: {Python/R version; key package versions}

## Tables
- `table1_demographics.csv` -- Baseline characteristics
- `diagnostic_accuracy_table.csv` -- Performance metrics with 95% CIs

## Figures
- `roc_curve.pdf` / `roc_curve.png` -- ROC curve (vector / 300 DPI)

## Data
- `predictions.csv` -- Per-subject predictions with ground truth
```

Advise the student to keep the data file, script and outputs together and unchanged; rerunning
the same script on the same data must reproduce every number.

## 6. Script skeleton

```python
"""
Analysis: {description}
Date: {YYYY-MM-DD}
Random seed: 42
"""
import sys, numpy as np, pandas as pd, scipy, statsmodels
import matplotlib; matplotlib.use("Agg"); import matplotlib.pyplot as plt
np.random.seed(42); rng = np.random.default_rng(42)
print("Python", sys.version.split()[0], "| pandas", pd.__version__, "| scipy", scipy.__version__,
      "| statsmodels", statsmodels.__version__)

df = pd.read_csv("data.csv")                     # relative name; never type data in
print(df.shape); print(df.isna().sum())
# ... assumption checks, analysis, tables ...
# table.to_csv("table2_results.csv", index=False); print(table.to_markdown(index=False))
# fig.savefig("figure1.pdf"); fig.savefig("figure1.png", dpi=300)
print("=== RESULTS SUMMARY (copy into Results) ===")
```

R scripts: start with the same header as comments, `set.seed(42)`, print `R.version.string` and
`packageVersion()` for key packages, read with `read.csv()`, and write outputs under new names.
