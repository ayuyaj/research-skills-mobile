# Diagnostic accuracy, reader studies, calibration and added value

## 1. Diagnostic accuracy

How well an index test (a test, AI model or reader) separates disease from no disease against a
reference standard (the best available truth). Analyses fail review for three reasons: metrics
**without CIs or on the wrong unit**; a **confidence-weighted** score never compared with the
simple **unweighted** one; and two AUCs compared with a **fixed-reader** test when the claim is
meant to generalise to readers.

When to use what:
- One test vs reference: sensitivity, specificity, PPV, NPV, accuracy (each with 95% CI) and AUC
  (DeLong or bootstrap CI).
- Two tests on the same cases: a **paired** AUC comparison (DeLong `roc.test(..., paired = TRUE)`),
  never two CIs eyeballed for overlap.
- Several readers reading the same cases (MRMC): section 2.
- Not for pooling studies (DTA meta-analysis, see synthesis-and-specialised.md) or rater agreement.

### Every metric with a CI, on a stated unit

State per-patient vs per-lesion. Several lesions per patient are clustered; counting lesions as
independent inflates n.

```python
import numpy as np, pandas as pd
from sklearn.metrics import roc_auc_score
from statsmodels.stats.proportion import proportion_confint
df = pd.read_csv("reader_calls.csv")   # truth (0/1), call (0/1), confidence (1..K), stratum
tp = int(((df.truth == 1) & (df.call == 1)).sum()); fn = int(((df.truth == 1) & (df.call == 0)).sum())
tn = int(((df.truth == 0) & (df.call == 0)).sum()); fp = int(((df.truth == 0) & (df.call == 1)).sum())
for name, num, den in [("sensitivity", tp, tp+fn), ("specificity", tn, tn+fp),
                       ("PPV", tp, tp+fp), ("NPV", tn, tn+fn), ("accuracy", tp+tn, len(df))]:
    if den == 0:
        print(f"{name}: undefined (denominator 0)"); continue
    lo, hi = proportion_confint(num, den, method="wilson")
    print(f"{name} = {num/den:.3f} (95% CI {max(0, lo):.3f}-{hi:.3f}), {num}/{den}")
```

Denominators: sensitivity TP+FN; specificity TN+FP; PPV TP+FP; NPV TN+FN; accuracy all rows. A
zero denominator is "undefined", never 0%.

Wilson interval by hand (for checking in the chat, z = 1.96, p = x/n):
centre = (p + z²/2n) / (1 + z²/n); half-width = z·√(p(1−p)/n + z²/4n²) / (1 + z²/n).

PPV and NPV depend on prevalence: do not carry them to a population with a different base rate.
Report sensitivity and specificity plus study prevalence, and recompute predictive values for the
target prevalence with Bayes' rule.

### The confidence-weighted trap comes first

If the novelty is a score built from (binary call × confidence rating) used as the ROC predictor:
(a) check the encoding is **strictly monotone** (rating-encoding checklist in
code-and-quality-checklists.md); a folded encoding makes "negative, very sure" collide with
"positive, unsure"; (b) report the **unweighted binary-call AUC** beside the weighted one.

```python
K = int(df.confidence.max())
def composite(call, conf, K):          # negatives 1..K (most-sure negative lowest), positives K+1..2K
    return np.where(call == 1, K + conf, K + 1 - conf)
combos = df[["call", "confidence"]].drop_duplicates().copy()
combos["score"] = composite(combos.call.values, combos.confidence.values, K)
if combos.score.nunique() != len(combos):
    raise ValueError("ENCODING COLLISION: weighting is not strictly monotone; fix before AUC.")
df["score"] = composite(df.call.values, df.confidence.values, K)
print(f"AUC (confidence-weighted) = {roc_auc_score(df.truth, df.score):.3f}")
print(f"AUC (unweighted binary call) = {roc_auc_score(df.truth, df.call):.3f}")
```

If the weighted AUC is not materially higher, report the simpler one as primary. A weighted score
that changed a conclusion's direction versus the unweighted one is a change to disclose.

### AUC CIs and comparing AUCs

DeLong is the standard analytic AUC CI and paired comparison (R `pROC`). Bootstrap works when
DeLong is unavailable. Both assume one independent unit per row; with several lesions per patient,
resample **patients** with all their rows.

```r
library(pROC)
d  <- read.csv("reader_calls.csv")
rw <- roc(d$truth, d$score, quiet = TRUE); ci.auc(rw)
ru <- roc(d$truth, d$call,  quiet = TRUE)
roc.test(rw, ru, method = "delong", paired = TRUE)
```

```python
def auc_ci_bootstrap(y, s, n_boot=2000, seed=42, groups=None):
    rng = np.random.default_rng(seed); y = np.asarray(y); s = np.asarray(s)
    units = ([np.array([i]) for i in range(len(y))] if groups is None else
             [np.flatnonzero(np.asarray(groups) == g) for g in np.unique(groups)])
    boots = []
    for _ in range(n_boot):
        i = np.concatenate([units[k] for k in rng.integers(0, len(units), len(units))])
        if len(np.unique(y[i])) == 2:
            boots.append(roc_auc_score(y[i], s[i]))
    return tuple(np.percentile(boots, [2.5, 97.5]))
```

### Per-stratum rule checks
A blanket claim like "no subgroup reached AUC ≥ 0.75 with lower bound ≥ 0.70" is falsified by one
row that meets it. Produce the per-stratum AUC with CI and test each row against the rule; mark
single-class strata "not estimable". With k strata some crossings are expected: call qualifying
strata hypothesis-generating, but do not deny a row the table satisfies.

### One scale per comparison
Two values in one comparison column must use the same definition (for example both as standard
relative error). Otherwise recompute on a common scale or footnote "not on the same scale".

### Reporting and common failures
- Se, Sp, PPV, NPV, accuracy and AUC each with a 95% CI; the operating point and how it was
  chosen. A threshold chosen on the same data (Youden on the test set) is optimistic: prespecify
  it, or derive it on training/cross-validation data and label a test-set Youden cut-off exploratory.
- The unit of analysis and clustering handling; study prevalence.
- Weighted-score primary: the unweighted AUC beside it.
- AUC alone is not enough for a clinical claim: add calibration and net benefit (sections 3–4).
- Comparison tests: DeLong for AUC; McNemar for paired sensitivity/specificity.
- Failures: metrics without CI; per-lesion counted as per-patient; AUCs compared by CI overlap; a
  fixed-reader CI for a reader-generalising claim; mixed-scale head-to-head; PPV/NPV carried across
  prevalence.
- Never hand-type an AUC, Se/Sp or CI; never quote a DeLong P value no paired test produced.

## 2. Reader studies (MRMC: multi-reader multi-case)

- Headline: **reader-averaged** performance with a CI that carries **reader + case** variance
  (Obuchowski-Rockette or DBM methods; R `MRMCaov` or `RJafroc`), **plus per-reader rows** so an
  average cannot hide a weak reader.
- Do not use a DeLong (case-only) CI for a claim that generalises to readers.
- State the design (fully crossed vs split-plot), number of readers (a random sample of readers if
  generalising), number of cases and prevalence, unit (per-patient vs per-lesion), reading order
  randomisation and washout interval.
- Estimand: superiority vs non-inferiority; prespecify the non-inferiority margin. Report ΔAUC (or
  ΔSe/ΔSp at a fixed reader-declared operating point) with its MRMC CI.

```
Table 3. Reader Performance, Unaided vs AI-aided (MRMC, fully crossed; N readers, M cases; per-patient)
Reader            Unaided AUC (95% CI)   AI-aided AUC (95% CI)   ΔAUC (95% CI)
Reader 1          ...                    ...                     ...
Reader-averaged   ...a                   ...a                    ...a
a MRMC 95% CIs (Obuchowski-Rockette), readers random, M cases, fully crossed. NI margin if used.
```

## 3. Prediction-model calibration

For any model that outputs a risk used for a decision, **discrimination is not enough**: a model
can rank well and still give probabilities that are too high or low.

- **Apparent calibration is optimistic**: a logistic model fitted by maximum likelihood has an
  in-sample calibration slope of exactly 1.00 and calibration-in-the-large of exactly 0, by
  construction. A slope printed as 1.00 with no "bootstrap / cross-validated / held-out / optimism"
  label is presumed in-sample. Report the **bootstrap optimism-corrected** slope.
- Slope < 1: predictions too extreme (overfit; shrink). Slope > 1: too moderate.
- **Calibration-in-the-large** = intercept with the slope fixed at 1 (linear predictor as an
  offset). The intercept of the joint model (intercept + slope) is not calibration-in-the-large
  when the slope differs from 1.
- Levels: mean (CITL), **weak** (intercept and slope; report at least this), moderate (a
  **flexible** loess/spline calibration curve, not only decile bins), strong (rarely achievable).
- **Brier score** and **scaled Brier** = 1 − Brier / Brier_null, where Brier_null = p̄(1 − p̄).
- **Hosmer-Lemeshow is deprecated**: arbitrary bins, underpowered in small samples, rejects
  trivially in large, gives no direction.
- Survival models: compare predicted vs observed risk at a **stated horizon** (e.g. 3 years).
- Internal validation does not establish transportability; external validation is separate.
- Name the source of every calibration number: development, bootstrap-corrected or external.

```python
import numpy as np, statsmodels.api as sm
def cal_slope(y, lp):
    return sm.GLM(y, sm.add_constant(lp), family=sm.families.Binomial()).fit().params[1]
def citl(y, lp):
    return sm.GLM(y, np.ones_like(lp), family=sm.families.Binomial(), offset=lp).fit().params[0]
full = sm.GLM(y, X, family=sm.families.Binomial()).fit()        # X includes a constant
app = cal_slope(y, X @ full.params)                              # apparent: exactly 1.00
rng = np.random.default_rng(42); n = len(y); opt = []
for _ in range(500):
    idx = rng.integers(0, n, n)
    bm = sm.GLM(y[idx], X[idx], family=sm.families.Binomial()).fit()
    opt.append(cal_slope(y[idx], X[idx] @ bm.params) - cal_slope(y, X @ bm.params))
print(f"apparent slope {app:.3f} -> optimism-corrected {app - np.mean(opt):.3f}")
```

## 4. Added (incremental) value beyond a baseline model

A higher AUC alone is not evidence of added value.
- **Nested, same patients**: augmented model = baseline **plus** the new term, evaluated on the
  identical held-out patients. Name the baseline exactly and whether it was applied as published,
  recalibrated or refit.
- **One test, then one estimate**: test whether the term adds information with a **likelihood-ratio**
  (or Wald) test in the development data, both models fitted on the same rows. Then report
  **ΔC-statistic with a paired 95% CI** as the size of the gain. A DeLong test of ΔAUC between nested
  models fitted and evaluated on the same data is the wrong test (very conservative, low power). On
  held-out data, DeLong compares two frozen scores and is fine for that question.
- **Reclassification**: NRI only as **separate event and non-event** components (with two risk
  categories these are just the changes in sensitivity and specificity); never the category-free
  (continuous) NRI as evidence; prespecified categories; bootstrap CI. IDI with its CI, with caution.
- **Clinical utility**: Δnet benefit from a decision curve at a prespecified, justified threshold,
  with the full curve shown.
- **Calibrate first**: check both models' calibration on the test data before NRI/IDI/net benefit;
  if recalibration is needed, do it on other data.
- Every estimate with a 95% CI; state bootstrap replicates; reuse the same resamples across metrics.

```
Table 4. Incremental Value of [New Predictor] Added to [Baseline] (test set, n = __, events = __)
Model                       C (95% CI)        ΔC (95% CI)       NRI events / non-events   IDI (95% CI)   ΔNet benefit @ threshold
Baseline ([predictors])     0.74 (..)         — (reference)     —                         —              — (reference)
Baseline + [new]            0.81 (..)         0.07 (..)         __ / __                   0.045 (..)     +0.021 (..) @ 10%
Added-value test: likelihood-ratio test in development cohort, χ²(df) = __, P = __.
```

```python
from scipy.stats import chi2
lr = 2 * (fit_full.llf - fit_base.llf)     # statsmodels results, same rows
p = chi2.sf(lr, fit_full.df_model - fit_base.df_model)
```

Net benefit at threshold probability pt: NB = TP/n − FP/n × pt/(1 − pt). Compare against "treat
all" and "treat none" across a range of thresholds.

## 5. Model-performance comparison tables

- Baseline/reference model as the first row ("Ref"); human readers when available.
- All models on the identical held-out data; internal and external validation in separate parts.
- State threshold source; two models each at their own data-optimised cut-off are not compared at
  a common operating point.
- State bootstrap iterations; add Brier score or calibration slope; for AI add software version,
  training set size and per-image vs per-patient (CLAIM, TRIPOD+AI, STARD-AI).
