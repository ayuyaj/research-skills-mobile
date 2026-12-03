# svy estimation and regression (svy 0.19.0)

Items marked **[unverified]** were not checked against the installed library by the original authors; inspect them in the notebook first.

## Result object

Every scalar estimate returns an `Estimate`; `.to_polars()` gives columns `est`, `se`, `lci`, `uci`, `cv`. With `by=` or a categorical proportion, the group/level column is prepended, one row per group.

```python
df = sample.estimation.mean("income").to_polars()
point, se = df.item(0, "est"), df.item(0, "se")
```

To force replicate variance on a sample with replicate weights: `method="replication"`.

## Means and the shared arguments

```python
sample.estimation.mean(
    y, *, by=None, where=None, method=None, deff=False, fay_coef=None,
    as_factor=False, variance_center=None,   # "rep_mean" or "estimate"
    alpha=0.05, drop_nulls=True)
```

`total`, `prop`, `ratio`, `median` take the same core arguments (`by=`, `where=`, `alpha=`, `drop_nulls=`). Dropping nulls changes the population described; if missingness is not random (usual in surveys), state it as a limitation.

## Batched estimation

`mean`, `total`, `prop`, `ratio`, `median` accept a list and return a **list of Estimate objects**, in input order, with no column naming the variable. A single variable still returns one Estimate.

```python
for var, est in zip(["income", "age"], sample.estimation.mean(["income", "age"])):
    row = est.to_polars()
    print(f"{var}: {row.item(0, 'est'):.2f} (se {row.item(0, 'se'):.2f})")
ratios = sample.estimation.ratio(["income", "visit_count"], "age")   # one per numerator
props = sample.estimation.prop(["employed", "gender"])
```

## Totals, proportions, ratios, medians

- **Totals**: population sums (total enrolment, total spending). **Means**: per-person averages. **Proportions**: shares (percent employed).
- **Proportions**: `prop("employed", ci_method="wilson")`; options `"logit"` (default), `"wilson"`, `"beta"`, `"korn-graubard"`. Use `"korn-graubard"` or `"beta"` for small groups or proportions near 0 or 1.
- **Ratios**: `ratio(y="expenditure", x="hh_size")`. Do **not** create `expenditure / hh_size` and take its mean: that ignores the covariance between numerator and denominator and gives wrong SEs.
- **Medians**: `median("income")`. SEs are larger than for means; replicate weights are often preferred.

## Domains (subgroups)

```python
sample.estimation.mean("bmxbmi", by="riagendr")           # one row per group
sample.estimation.prop("employed", by="region")
sample.estimation.mean("income", by=("gender", "education"))
sample.estimation.mean("income", where=pl.col("gender") == "Male")
sample.estimation.mean("income", by="stratum", where=pl.col("stratum") <= 3)   # same column allowed
```

**Never pre-filter** (e.g. building a Sample from only females): it drops PSUs and strata, gives wrong SEs, can create singleton PSUs, and changes the degrees of freedom. `where=` needs a polars expression; a string raises `TypeError: Unsupported expression type: 'str'`. The original authors report domain means and SEs matching R's `svyby` exactly, with CIs using a t multiplier on the full-design degrees of freedom (R's `confint.svyby` defaults to z, so small CI differences against R are expected).

## Cross-tabs and tests

`sample.categorical` has exactly `tabulate()`, `ranktest()`, `ttest()` (no `chisq`, `crosstab` or `table`).

```python
tab = sample.categorical.tabulate("employment_status", "education_level", units="proportion", alpha=0.05)
cells = tab.to_polars()   # rowvar, colvar, est, se, lci, uci, table_type, alpha
tab.stats                 # only for two-way tables, e.g.
# TableStats(chisq=ChiSquare(df=1, value=..., p_value=...), f=FDist(df_num=1.0, df_den=20.0, value=..., p_value=...))
```

- `chisq` = Rao-Scott adjusted Pearson chi-square; `f` = Rao-Scott F (R `svychisq`'s default), denominator df = PSUs − strata. Report the F version by default.
- Signature: `tabulate(rowvar, colvar=None, *, units='proportion'|'percent'|'count', count_total=None, alpha=0.05, drop_nulls=False, use_labels=None)`.
- Cell estimates only (no test): `prop("employment_status", by="education_level")`.
- `ranktest(y, group=..., method="kruskal-wallis"|"vander-waerden"|"median")` and `ttest(y, mean_h0=0, group=None, y_pair=None, by=None, where=None)` were not cross-checked against R; spot-check with R's `svyranktest` / `svyttest` before relying on them.

Survey tests use weights, design-based variance and design df (about PSUs − strata), so intervals are wider than unweighted ones under clustering.

## Design effect

`DEFF = Var_complex / Var_SRS`. 1 = as efficient as simple random sampling; above 1 common with clustering (typical 1.5–5 for household surveys); below 1 possible with stratification. Request with `deff=True`; `sample.deff_w` gives the weighting design effect. Effective n = n / DEFF.

## Survey-weighted GLM

```python
model = sample.glm.fit(
    y, *, x=None, intercept=True,
    family="gaussian",      # "gaussian" | "binomial" | "poisson" | "gamma"
    link=None,              # canonical link if None
    where=None,             # polars expression: domain-restricted fit
    drop_nulls=True, tol=1e-08, max_iter=100, alpha=0.05)
coef = model.to_polars()
# term, estimate, std_err, conf_low, conf_high, statistic, p_value, df
```

| Family | Outcome | Default link |
|---|---|---|
| gaussian | continuous | identity |
| binomial | binary 0/1 | logit |
| poisson | count | log |
| gamma | positive, right-skewed (costs, length of stay) | inverse (use `link="log"` for multiplicative effects) |

Links: `"identity"`, `"logit"`, `"log"`, `"inverse"`, `"inverse_squared"`. A log-binomial model (`family="binomial", link="log"`) gives risk ratios but may not converge; raise `max_iter` or loosen `tol`, or use the canonical link.

Term names: intercept `_intercept_`; continuous predictors keep their names; `svy.Cat("gender")` gives one row per non-reference level, named like `gender_Male`.

SEs are design-based "sandwich" estimates. The original authors report coefficients, SEs, p-values and df matching R `svyglm` with quasi-families to under one part in a million on a test design (df = design df − number of predictors; t statistics). For unusual designs (many strata, extreme weights, multi-level categorical predictors) a spot-check in R is still sensible.

### Predictors

- Continuous: `x=["age", "income"]`.
- Categorical: `svy.Cat(name, ref=None)`; **required** for string columns (otherwise `ValueError: Failed to prepare data: conversion from str to f64 failed`) and advisable for integer-coded categories.
- Interactions and powers: create columns in polars first, then rebuild the Sample:

```python
data = data.with_columns((pl.col("age") * pl.col("income")).alias("age_x_income"))
sample = svy.Sample(data, design=design)
model = sample.glm.fit(y="bmi", x=["age", "income", "age_x_income"], family="gaussian")
```

### Interpreting coefficients

- Gaussian: change in Y per one-unit change in X, holding others constant.
- Binomial: log-odds; exponentiate for odds ratios:

```python
import numpy as np
coef = model.to_polars().with_columns(
    np.exp(pl.col("estimate")).alias("odds_ratio"),
    np.exp(pl.col("conf_low")).alias("or_ci_low"),
    np.exp(pl.col("conf_high")).alias("or_ci_high"))
```

- Poisson: log scale; `exp(0.3) = 1.35` means a 35% higher rate per unit (incidence rate ratio). Severe overdispersion (variance much bigger than the mean) can still mislead; consider R's `svyglm(family=quasipoisson())`.
- In R you would use `quasibinomial()` to avoid warnings with weights; in svy just use `family="binomial"`.

### Marginal effects

`model.margins(at=None, variables=None, alpha=0.05)` returns a **list**, one item per **continuous** predictor only (columns `term`, `margin`, `se`, `lci`, `uci`). Categorical contrasts are missing: compute them from the coefficient table or in R (`marginaleffects::avg_slopes()`). Reported agreement with R: about 0.1% (estimate) and 0.9% (SE).

`sample.glm` is a property that returns a fresh accessor each time; keep the object returned by `.fit()`.

### Model statistics, prediction, residuals **[unverified]**

Older versions had `model.fitted`, `fit.stats` (n, R², AIC, BIC, deviance) and `model.predict(new_data=, y_col=)`. Check with `[a for a in dir(model) if not a.startswith("_")]` before using; do not report fit statistics from an accessor that has not been confirmed.

- R² is not well defined with survey weights; interpret any pseudo-R² cautiously.
- Residual plots should use weighted residuals.
- Standard tests (Breusch-Pagan, RESET) assume simple random samples. VIF on the unweighted design matrix still detects collinearity.
- High-weight observations are influential by design; do not drop them without a substantive reason.
- Compare nested models with design-based Wald tests, not likelihood-ratio tests.

### Domain-restricted regression

```python
model = sample.glm.fit(y="income", x=["age", svy.Cat("education")], family="gaussian",
                       where=pl.col("gender") == "Female")
```

Do not pre-filter into a new Sample. The domain variance of `glm.fit(where=...)` was not cross-checked against R; for important results compare with R `svyglm(..., design=subset(design, ...))`.

## Survey regression vs WLS vs cluster-robust SEs

| Aspect | svy survey regression | statsmodels WLS | Cluster-robust SEs |
|---|---|---|---|
| Weights in point estimates | Yes | Yes | No (unless combined) |
| Stratification in SE | Yes | No | No |
| Clustering in SE | Yes | No | Yes |
| Unequal selection in SE | Yes | No | No |
| Degrees of freedom | Design-based | Model-based | Large-sample |
| Correct for complex surveys | **Yes** | **No** | **No** |

Rule: complex survey with known design variables → svy. Non-survey data with clustered observations → cluster-robust SEs.

## Models svy cannot fit

Ordinal logistic, Cox survival, negative binomial, multinomial logit, quasi-families: use R's `survey` package (`svyolr`, `svycoxph`, `svyglm(family=quasipoisson())`), either in an R notebook (see the daaf-survey-r skill) or from Python through the `rpy2` bridge:

```python
import rpy2.robjects as ro
from rpy2.robjects import pandas2ri
from rpy2.robjects.packages import importr
pandas2ri.activate()
survey_r = importr("survey")
r_design = survey_r.svydesign(ids=ro.Formula("~psu_id"), strata=ro.Formula("~stratum"),
                              weights=ro.Formula("~weight"), data=data.to_pandas(), nest=True)
r_model = survey_r.svyolr(ro.Formula("ordered_outcome ~ age + education"), design=r_design)
print(ro.r.summary(r_model))
```

## Complete example (NHANES)

```python
import svy, polars as pl

data = pl.read_csv("nhanes_demo_exam.csv")    # uploaded to Colab
print(f"Loaded {data.shape[0]} rows, {data.shape[1]} columns")

# INTENT: NHANES complex multi-stage design
# REASONING: sdmvstra/sdmvpsu are masked design variables; wtmec2yr is the exam weight
# ASSUMES: all analysis variables come from the exam
data = data.with_columns((pl.col("ridageyr") ** 2).alias("age_sq"))
design = svy.Design(stratum="sdmvstra", psu="sdmvpsu", wgt="wtmec2yr")
sample = svy.Sample(data, design=design)

print(sample.estimation.mean("bmxbmi").to_polars())
print(sample.estimation.mean("bmxbmi", by="riagendr").to_polars())

# INTENT: association between demographics and BMI among adults 20+
model = sample.glm.fit(
    y="bmxbmi",
    x=["ridageyr", "age_sq", "indfmpir", svy.Cat("riagendr"), svy.Cat("ridreth1")],
    family="gaussian",
    where=pl.col("ridageyr") >= 20,
)
coef = model.to_polars()
print(coef)
assert coef.height >= 1, "no coefficients returned"
assert (coef.get_column("std_err") > 0).all(), "non-positive SE(s)"
```
