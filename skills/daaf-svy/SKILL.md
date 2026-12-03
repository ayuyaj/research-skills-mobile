---
name: daaf-svy
description: Helps analyze complex-sample survey data (surveys that use strata, clusters and weights, such as NHANES, CPS, ACS PUMS, BRFSS, MEPS, ECLS-K or DHS) with the Python svy library, covering design setup, choosing the right weight, variance estimation (Taylor linearization, BRR, jackknife, bootstrap, SDR), weighted means, totals, proportions, ratios and medians, subgroup (domain) estimates, cross-tabs with design-based tests, and survey-weighted regression. Use when the student needs correct estimates and standard errors from survey data in Python, wants code checked, or needs survey output explained. For R, use the daaf-survey-r skill.
license: LGPL-3.0
---

# Complex Survey Analysis in Python (svy)

Big national surveys do not pick people completely at random: they sample areas first, then households, and give each person a weight. This skill helps a student set up that design correctly in the Python `svy` library, write the analysis code, and read the results, so the averages, percentages and regression results (and their margins of error) are right for the whole population.

## What to give me

- **The survey and the question**, e.g. "NHANES 2017–2018: what share of adults have high blood pressure, by sex?"
- **The design variables** from the survey's documentation (stratum, PSU and weight column names), or the name of the survey and cycle so we can look them up together. A photo or paste of the documentation page is ideal.
- **Optionally**: a few rows of the data (pasted as a table), code you already wrote, or output and error messages copied from your notebook.

Ask for missing items one at a time. The most important first question is usually: which survey, which years, and which variables?

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which variables, which subgroups, which model).

1. **Understand the design.** Identify the survey, its design variables and its documentation. If web search is available in this chat, use it to find the official analytic guidelines for the survey and cycle; otherwise ask the student to paste the relevant part. Never guess variable names: use the quick-reference table in [references/design-and-weights.md](references/design-and-weights.md) only as a starting point and tell the student to confirm against the current documentation.
2. **Choose the weight.** Match the weight to the most restrictive part of data collection used (e.g. NHANES exam variables need the exam weight `wtmec2yr`, not the interview weight). Explain why the wrong weight gives biased results.
3. **Choose the variance method.** Taylor linearization if the data has strata and PSU columns; replicate weights if the producer supplies them (e.g. ACS PUMS) or for medians and complex statistics. Decide whether a finite population correction applies (only if a large share, over about 5–10%, of the population was sampled).
4. **Pick the estimator** with the decision tree below: mean, total, proportion, ratio, median, cross-tab, or regression (gaussian, binomial, Poisson, gamma).
5. **Write the code** following the patterns in the reference files, with short comments stating the intent, the reasoning and the assumptions for each design choice (why these strata, PSU, weight, variance method and subgroups).
6. **Run the pitfall checklist** (below) on the student's code or plan before they run it.
7. **Explain how to run it**: Google Colab works from a phone or computer browser with nothing installed. In the first cell install the `svy` package with pip (the skill was written for svy version 0.19.0; pin that version if newer releases behave differently). svy needs Python 3.11 or newer. Data files are uploaded through Colab's Files panel.
8. **Interpret the output** the student pastes back: estimate, standard error, confidence interval, coefficient of variation, design degrees of freedom, and what they mean in plain words. Flag estimates that are unreliable (e.g. very high CV or tiny subgroups).

If a code or analysis tool is available in this chat and the student shares a small data extract, it may be used to check data shapes or simple calculations; if the svy package cannot be installed there, give the code for Colab instead. Never invent estimates, standard errors or variable names; if a result has not been run, say so.

### Key ideas (explain the first time they come up)

- **Weight**: how many people in the population each respondent stands for. Unweighted averages are biased for the population.
- **Stratum**: a group (e.g. region) the sample was drawn from separately. Stratification usually makes estimates more precise.
- **PSU (primary sampling unit)**: the cluster picked at the first stage (e.g. a county). People in one cluster are alike, so clustering usually makes estimates less precise.
- **Standard error (SE)**: how much an estimate would vary from sample to sample. **Confidence interval (CI)**: a range likely to contain the true population value (95% by default). **CV (coefficient of variation)**: SE ÷ estimate; a large CV means an unstable estimate.
- **Design effect (DEFF)**: variance under the real design ÷ variance under simple random sampling. Effective sample size = n ÷ DEFF (10,000 respondents with DEFF 4 are as precise as 2,500 picked at random).
- **Design degrees of freedom**: roughly number of PSUs minus number of strata, often far smaller than the number of people; used for t-based tests and intervals.
- **Replicate weights**: extra weight columns made by re-weighting parts of the sample (BRR, jackknife, bootstrap, SDR); the spread of estimates across them gives the SE.
- **Domain (subpopulation) estimation**: estimates for a subgroup computed on the full design, not on a cut-down dataset.

### Decision tree

```
What task?
├─ Set up the design / read SAS, SPSS, Stata files → references/design-and-weights.md
├─ Descriptive statistics
│   ├─ mean / total / proportion / ratio / median → estimation reference
│   ├─ several variables at once (batched)        → estimation reference
│   ├─ by subgroup (domain: by= or where=)        → estimation reference
│   └─ cross-tab + test of independence           → estimation reference
├─ Regression
│   ├─ continuous Y → family="gaussian"
│   ├─ binary Y (0/1) → family="binomial"
│   ├─ count Y → family="poisson"
│   ├─ positive, right-skewed Y (costs) → family="gamma" (often link="log")
│   └─ ordinal, Cox survival, negative binomial, multinomial → not in svy: use R's survey package
└─ Variance method
    ├─ have strata + PSU → Taylor linearization
    ├─ have replicate weight columns → svy.RepWeights(...)
    └─ want replicates from a Taylor design → sample.weighting.create_bs_wgts(...)
```

Estimation and regression details: [references/estimation-and-regression.md](references/estimation-and-regression.md).

### Core workflow

```python
import svy
import polars as pl

# 1. Load data (svy.io readers return a plain polars DataFrame)
data = svy.io.read_stata("nhanes.dta")          # or pl.read_csv / pl.read_parquet

# 2. Design: FPC goes through pop_size=, never fpc=
design = svy.Design(stratum="sdmvstra", psu="sdmvpsu", wgt="wtmec2yr")

# 3. Bind data and design
sample = svy.Sample(data, design=design)

# 4. Estimate: result columns are est, se, lci, uci, cv
print(sample.estimation.mean("bmxbmi").to_polars())

# 5. Regress: string/categorical predictors MUST be wrapped in svy.Cat()
model = sample.glm.fit(y="bmxbmi", x=["ridageyr", svy.Cat("riagendr")], family="gaussian")
print(model.to_polars())   # term, estimate, std_err, conf_low, conf_high, statistic, p_value, df
```

### Core operations

| Operation | Code |
|---|---|
| Design (Taylor) | `svy.Design(stratum="s", psu="p", wgt="w")` |
| Design + FPC | `svy.Design(stratum="s", psu="p", wgt="w", pop_size="N_col")` |
| Sample object | `svy.Sample(df, design=design)` |
| Mean / total / median | `sample.estimation.mean("v")`, `.total("v")`, `.median("v")` |
| Batched means | `sample.estimation.mean(["v1", "v2"])` → list of results, in input order |
| Proportion (+ CI method) | `sample.estimation.prop("v", ci_method="wilson")` |
| Ratio | `sample.estimation.ratio(y="num", x="denom")` |
| Domain estimate | `sample.estimation.mean("v", by="group")` |
| Restricted estimate | `sample.estimation.mean("v", where=pl.col("age") >= 18)` |
| Cross-tab + Rao-Scott test | `sample.categorical.tabulate("rowvar", "colvar")` (test in `.stats`) |
| Regression | `sample.glm.fit(y="y", x=[...], family="gaussian" / "binomial" / "poisson" / "gamma")` |
| Categorical predictor | `svy.Cat("var")` or `svy.Cat("var", ref="level")` |
| Coefficient table | `model.to_polars()` |
| Average marginal effects (continuous predictors only) | `model.margins()` |
| Bootstrap replicate weights | `sample.weighting.create_bs_wgts(n_reps=500, rstate=42)` |
| Read Stata / SAS / SPSS | `svy.io.read_stata(...)`, `svy.io.read_sas(...)`, `svy.io.read_spss(...)` |

### Pitfall checklist (check every plan and script)

- [ ] **Weights used.** No plain `.mean()` from polars or pandas on survey data.
- [ ] **Right weight** for the variables used (most restrictive component, e.g. exam or subsample weight).
- [ ] **No pre-filtering for subgroups.** Use `by=` or `where=`; filtering the data first drops PSUs and gives wrong SEs and possible singleton PSUs.
- [ ] **`where=` is a polars expression** (`pl.col("sex") == 2`), not a string (a string raises `TypeError`).
- [ ] **No `fpc=`** argument (raises `TypeError`); use `pop_size=` and only when the sampling fraction is large.
- [ ] **Every string or categorical predictor wrapped in `svy.Cat()`**, including integer-coded categories such as region (otherwise a `ValueError` or a wrong continuous effect).
- [ ] **Ratios via `estimation.ratio()`**, not the mean of a pre-computed ratio column.
- [ ] **Batched calls return a list** (one result per variable, in order), not one stacked table.
- [ ] **Result columns** are `est`, `se`, `lci`, `uci`, `cv` (not `estimate`/`stderr`).
- [ ] **Hold on to the fitted model**: `model = sample.glm.fit(...)`, then `model.to_polars()` and `model.margins()`.
- [ ] **Interactions and transformed variables** (e.g. age squared) are created in polars before building the `Sample`; svy has no formula interface.
- [ ] **Missing values**: rows missing the analysis variable are dropped by default, which changes the population described; say so.
- [ ] **Singleton PSUs** (a stratum with only one PSU) handled and reported; `sample.singleton.center()` matches R's "adjust" option.
- [ ] **Not a substitute**: weighted least squares (statsmodels WLS) or cluster-robust SEs are **not** survey analysis; they ignore stratification and unequal selection and usually give SEs that are too small.
- [ ] **Combining cycles**: weights divided by the number of cycles (e.g. NHANES two 2-year cycles: weight ÷ 2), and only cycles with the same design.

### Boundaries

svy covers design-based estimation and GLM regression, Taylor and replicate variance, domains, calibration and survey file reading. It does **not** do fixed-effects or panel models, difference-in-differences, IV, time series, machine learning, ordinal/Cox/negative binomial/multinomial models, small-area estimation, or sample-size design. For the unsupported survey models, use R's `survey` package (`svyolr`, `svycoxph`, `svyglm(family=quasipoisson())`), e.g. with the daaf-survey-r skill.

### Reporting results

1. State the design (strata, PSU, weight variable) and the variance method (Taylor or replicate type).
2. Report estimates with design-based SEs and CIs, and the design degrees of freedom (the `df` column, not n minus parameters).
3. Note the effective sample size if much smaller than n, and how missing data and singleton PSUs were handled.
4. For logistic models report odds ratios (exponentiated coefficients and CI bounds); for Poisson, incidence rate ratios.
5. When svy is the main tool, cite it in the software references: Samplics LLC. *svy: End-to-end surveys: design, sample, analyze, report* [Computer software] (formerly samplics).

## Output

- **Plan**: a short table — survey and cycle, design variables, weight and why, variance method, estimates or models, subgroups — followed by open questions.
- **Code**: one fenced Python block per notebook cell, with intent / reasoning / assumption comments on the design choices, ending with simple checks (row count above zero, SEs positive).
- **Interpretation of pasted output**:

```markdown
## Results in plain words
| Quantity | Estimate | 95% CI | SE | CV | Reliable? |
|---|---|---|---|---|---|
[one sentence per row: what it means for the population]
## Checks
[weight, design, missing data, small subgroups, singleton PSUs]
## Next step
[one concrete suggestion]
```

- **Code review**: the pitfall checklist with each item marked ✅ / ❌ / not applicable, then corrected code.

## Limits of the phone version

The original skill runs inside a data-analysis framework that writes and executes Python scripts, logs their output, and was checked against an installed copy of svy 0.19.0 and against R. On the phone, Claude does not install or run svy: it plans, writes code for Google Colab or another Python environment, reviews code, and interprets the output the student pastes back. Behaviour of newer svy versions may differ; if an error suggests an API change, check the function's signature in the notebook (e.g. `help(svy.Design)`).
