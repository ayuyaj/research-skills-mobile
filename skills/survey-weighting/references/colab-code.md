# Ready-to-run raking code (Google Colab or any Python)

Use this when the student has respondent-level data (one row per person) that is too big to weight by hand. It runs in Google Colab from a phone browser with nothing installed: upload the CSV with the file panel, paste this into one cell, edit section 1, and run. pandas is already available in Colab.

It follows the same rules as the in-chat method: it refuses (raises an error with the reason) on targets that do not add to 100%, unmatched categories, missing values on a weighting variable, a target category with no respondents, targets that cannot all be met, and non-convergence. It never overwrites the input file.

```python
import math
import pandas as pd

# ---- 1. Inputs: edit these ----
df = pd.read_csv("sample.csv")            # respondent-level data (one row per person)
targets = {                                # percents per variable (from a named source, with year)
    "gender": {"Female": 51, "Male": 49},
    "age":    {"18-34": 30, "35-54": 33, "55+": 37},
}
TRIM_MAX = None      # e.g. 5 to cap weights at 5 x the mean; None = no trimming
TRIM_MIN = None      # e.g. 0.2 to floor weights at 0.2 x the mean
ESTIMATE = ["q1"]    # categorical questions to compare unweighted vs weighted
TOL, MAX_ITER = 1e-6, 1000

# ---- 2. Checks before weighting ----
shares = {}
for var, t in targets.items():
    total = sum(t.values())
    if abs(total - 100) > 1 and abs(total - 1) > 0.01:
        raise ValueError(f"{var}: targets add to {total}, not 100% - ask which was meant")
    shares[var] = {k: v / total for k, v in t.items()}
    col = df[var].astype("string").str.strip()
    if col.isna().any():
        raise ValueError(f"{var}: {col.isna().sum()} missing values - decide how to handle them first")
    extra = set(col.unique()) - set(t)
    if extra:
        raise ValueError(f"{var}: data categories with no target: {extra} - collapse or fix labels")
    for k, s in shares[var].items():
        n_k = (col == k).sum()
        if s > 0 and n_k == 0:
            raise ValueError(f"{var}={k} has a target but no respondents - collapse categories")
        if n_k / len(df) < 0.02 or 0 < s < 0.02:
            print(f"note: {var}={k} is under 2% of the sample or targets - candidate for collapsing")
    df[var] = col

# ---- 3. Raking (iterative proportional fitting) ----
def rake(w):
    for it in range(1, MAX_ITER + 1):
        for var, s in shares.items():
            tot = w.groupby(df[var]).sum()
            for k, sk in s.items():
                if sk > 0 and tot.get(k, 0) <= 0:
                    raise ValueError(f"targets cannot all be met: {var}={k} has no weight left")
            factor = df[var].map({k: (sk * w.sum() / tot[k]) if tot.get(k, 0) > 0 else 0.0
                                  for k, sk in s.items()})
            w = w * factor
        err = max(abs(w.groupby(df[var]).sum() / w.sum() - pd.Series(s)).max() for var, s in shares.items())
        if err < TOL:
            return w / w.mean(), it, err
    raise ValueError("did not converge - two weighting variables are nearly the same in the sample; "
                     "collapse or drop one")

w, iters, err = rake(pd.Series(1.0, index=df.index))
print(f"converged in {iters} iterations, largest margin error {err:.1e}")

# ---- 4. Optional trimming, then re-rake until bounds and margins both hold ----
if TRIM_MAX or TRIM_MIN:
    for cycle in range(500):
        hi = (TRIM_MAX or math.inf) * w.mean()
        lo = (TRIM_MIN or 0) * w.mean()
        live = w > 0
        if ((w[live] >= lo * (1 - 1e-9)) & (w[live] <= hi * (1 + 1e-9))).all():
            break
        w = rake(w.where(~live, w.clip(lo, hi)))[0]
    ratio = w.max() / w.mean()
    print(f"after trimming: max = {ratio:.2f} x mean",
          "(CAP NOT MET: margins are exact, the cap is not)" if TRIM_MAX and ratio > TRIM_MAX * (1 + 1e-6) else "")

# ---- 5. Diagnostics ----
n = len(w)
cv = w.std(ddof=0) / w.mean()
deff = 1 + cv ** 2
n_eff = w.sum() ** 2 / (w ** 2).sum()
q = w.quantile([0.05, 0.5, 0.95])          # linear interpolation (R type 7)
print(f"n={n}  Kish effective n={n_eff:.1f}  design effect={deff:.3f}  efficiency={n_eff/n:.0%}")
print(f"min={w.min():.3f} p5={q[0.05]:.3f} median={q[0.5]:.3f} p95={q[0.95]:.3f} max={w.max():.3f} "
      f"max/mean={w.max()/w.mean():.2f} max/min=" + (f"{w.max()/w.min():.1f}" if w.min() > 0 else "undefined"))
for var, s in shares.items():
    tab = pd.DataFrame({"n": df[var].value_counts(),
                        "before": df[var].value_counts(normalize=True),
                        "target": pd.Series(s),
                        "weighted": w.groupby(df[var]).sum() / w.sum(),
                        "mean_weight": w.groupby(df[var]).mean()})
    print(f"\n{var}\n", tab.round(4))
if w.max() / w.mean() > 5:
    print("warning: largest weight is over 5 x the mean - consider trimming and compare estimates")
if (w[w > 0] / w.mean()).min() < 0.01:
    print("warning: a weight is under 0.01 x the mean - collapse sparse categories or drop a variable")
if deff > 2:
    print(f"warning: design effect {deff:.2f} - the sample is worth about {n_eff:.0f} respondents")

# ---- 6. Weighted vs unweighted estimates, Wilson 95% interval on the effective n ----
def wilson(p, ne, z=1.96):
    d = 1 + z * z / ne
    c = (p + z * z / (2 * ne)) / d
    h = z * math.sqrt(p * (1 - p) / ne + z * z / (4 * ne * ne)) / d
    return max(0, c - h), min(1, c + h)

for qcol in ESTIMATE:
    ok = df[qcol].notna()
    ww = w[ok]
    ne = ww.sum() ** 2 / (ww ** 2).sum()
    print(f"\n{qcol}: n={ok.sum()}, effective n={ne:.1f}")
    for k in df.loc[ok, qcol].unique():
        p_w = ww[df.loc[ok, qcol] == k].sum() / ww.sum()
        p_u = (df.loc[ok, qcol] == k).mean()
        lo, hi = wilson(p_w, ne)
        print(f"  {k}: unweighted {p_u:.1%}  weighted {p_w:.1%}  (approx. 95%: {lo:.1%} to {hi:.1%})")

# ---- 7. Save to a NEW file (never overwrite the data) ----
df.assign(weight=w).to_csv("sample_weighted.csv", index=False)
```

What to paste back into the chat: everything the cell printed. Claude then fills in the report format from SKILL.md.

Notes:
- For count targets (e.g. census numbers), the code converts them to shares; to make the weights sum to the population total instead of averaging 1, multiply `w` by (population total / n) at the end and say so.
- For base (design) weights, replace `pd.Series(1.0, index=df.index)` with `df["design_weight"].astype(float)`, after removing rows with a blank or zero base weight (refuse if that is more than 5% of rows).
- For a missing value the student has decided to map to a category, replace it before section 2, e.g. `df["age"] = df["age"].fillna("55+")`, and report the decision.
