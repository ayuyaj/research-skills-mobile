# Propensity scores, mediation, complex surveys, claims data

## 1. Propensity score (PS) analysis

Estimates a treatment effect in observational data by balancing confounders between treated and
untreated groups. The propensity score is each person's predicted probability of being treated,
given their characteristics. Not for randomised trials or single-arm studies.

### Choose the estimand first

| Estimand | Meaning | Method |
|---|---|---|
| ATE | Average effect in the whole study population | IPTW / stabilised IPTW (SIPTW) |
| ATT | Effect in the treated | PS matching, ATT weighting |
| ATO | Effect in the overlap population (weight PS(1−PS), most weight near 0.5) | Overlap weighting |

PSM and IPTW estimate different things; do not compare them directly.

### Steps
1. **PS model**: unpenalised logistic regression of treatment on confounders (variables affecting
   the outcome). Do not include instruments (affect treatment only). The PS model's coefficients
   have no clinical meaning. (scikit-learn's default logistic regression is L2-penalised; use
   statsmodels.)
2. **Apply a method**:
   - **Matching (PSM)**: greedy nearest-neighbour, without replacement, caliper 0.2 × SD of the
     logit PS; 1:1 standard (1:k or full matching possible). ATT only if every treated person is
     matched; otherwise the estimand is the effect in the matched treated. Report how many were
     dropped.
   - **IPTW**: treated 1/PS, control 1/(1−PS). Stabilised (SIPTW): treated P(T=1)/PS, control
     P(T=0)/(1−PS); keeps the weighted n near N but does not remove extreme weights. Flag weights
     > 10; inspect PS overlap; consider trimming or overlap weights. Report effective sample size.
   - **Overlap weighting** (often recommended): treated 1−PS, control PS; weights bounded 0–1.
3. **Balance**: standardised mean difference (SMD) < 0.10 for every covariate (< 0.25 acceptable
   but weak); use SMD, not P values; Love plot (before/after SMD) is a required figure; variance
   ratios 0.5–2.0; PS distribution overlap histogram.
4. **Outcome model**: after PSM, regress outcome on treatment in the matched sample with
   cluster-robust SE by matched set (or conditional logistic / stratified Cox). After IPTW or
   overlap weights, weighted regression with **robust (sandwich) SEs**, never the model-based SE of a
   weighted fit and never `freq_weights`. For weighted Cox models, bootstrap the whole pipeline.
5. **Sensitivity**: E-value (how strong unmeasured confounding would need to be to explain the
   result away) for the point estimate and the CI limit nearer 1.

E-value for a risk ratio RR > 1: E = RR + √(RR × (RR − 1)); for RR < 1 use 1/RR first. For the CI,
apply the formula to the limit closer to 1 (E = 1 if the CI includes 1). For a common outcome
(> 15%), approximate RR from OR as √OR.

```python
import numpy as np
def smd(x, t, w=None, binary=False):
    w = np.ones_like(x, float) if w is None else w
    m1, m0 = np.average(x[t == 1], weights=w[t == 1]), np.average(x[t == 0], weights=w[t == 0])
    if binary:
        sd = np.sqrt((m1 * (1 - m1) + m0 * (1 - m0)) / 2)
    else:
        v1 = np.average((x[t == 1] - m1) ** 2, weights=w[t == 1])
        v0 = np.average((x[t == 0] - m0) ** 2, weights=w[t == 0])
        sd = np.sqrt((v1 + v0) / 2)
    return (m1 - m0) / sd if sd > 0 else 0.0
```

Balance table:

| Variable | Before: Treated | Control | SMD | After: Treated | Control | SMD |
|---|---|---|---|---|---|---|
| Age, mean (SD) | 65.2 (12.1) | 58.7 (14.3) | 0.49 | 62.1 (11.8) | 61.8 (12.0) | 0.03 |

Template (PSM): "Propensity scores were estimated using logistic regression with [covariates]. 1:[k]
greedy nearest-neighbour matching without replacement with a caliper of 0.2 SD of the logit PS was
used; [n] of [N] treated patients were matched. After matching, the largest absolute SMD was
[X.XX]. The effect was estimated in the matched cohort with cluster-robust standard errors by
matched set." Write "all SMDs < 0.10" only if the table shows it.

Reviewer flags: SMD missing (P values instead); caliper not stated; estimand not stated; no
unmeasured-confounding sensitivity analysis; unmatched count missing; extreme weights not assessed;
PS coefficients interpreted clinically. R packages: `MatchIt`, `WeightIt`, `cobalt`, `survey`,
`tableone`, `EValue`.

## 2. Mediation analysis

Splits an exposure → outcome association into a path through a mediator M (indirect effect) and a
path not through it (direct effect).

- **Identification first**: a bootstrapped indirect-effect CI shows sampling uncertainty only, not
  that the effect is causal. Needed: no unmeasured exposure-outcome, exposure-mediator **and
  mediator-outcome** confounding (the last holds even in a trial, since M is not randomised), no
  mediator-outcome confounder affected by the exposure, and correct time order (X before M before
  Y). A **cross-sectional** design cannot order X, M, Y: report "consistent with mediation" and
  state that limit.
- **Estimator**: product of coefficients (a × b) with bootstrap for continuous M and Y; for a binary
  outcome use the counterfactual natural-effects decomposition (R `CMAverse`, `regmedint`), not the
  naive product on the OR scale. Allow exposure × mediator interaction.
- **Bootstrap** ≥ 2000 (ideally 5000) with percentile or BCa CI; not the Sobel test; avoid the plain
  bias-corrected bootstrap (inflated type I error).
- **Report (AGReMA guideline)**: full model, estimator, confounder set for each path; total, direct
  and indirect effects each with a CI; proportion mediated only with uncertainty and only when the
  total effect is well estimated (it is unstable near zero and can exceed 100%); a **sensitivity
  analysis** for unmeasured mediator-outcome confounding (E-value for the indirect effect, or R
  `mediation::medsens`).

## 3. Complex survey data (NHANES, KNHANES, KCHS)

National health surveys use stratified, multistage sampling. Ignoring **strata**, **clusters
(PSUs, primary sampling units)** and **sampling weights** gives wrong SEs, P values and
non-representative estimates. Claims databases (NHIS, JMDC) are not surveys and have no weights.

| Survey | Strata | PSU | Weight |
|---|---|---|---|
| KNHANES (Korea) | `kstrata` | `psu` | `wt_itvex` (interview + exam) or `wt_ntr` (nutrition) |
| NHANES (US) | `SDMVSTRA` | `SDMVPSU` | `WTMEC2YR` (exam), `WTINT2YR` (interview), subsample e.g. `WTSAF2YR` (fasting); 2017–Mar 2020: `WTMECPRP`/`WTINTPRP`/`WTSAFPRP` |
| KCHS (Korea) | varies by year | varies | `wt` |

Weight rules:
- Use the weight of the **smallest subsample that contains every analysis variable**: interview
  only → interview weight; exam → exam weight; fasting labs (NHANES `LBXGLU`, `LBXTR`) → fasting
  subsample weight. The standard biochemistry profile is not a fasting value.
- Multi-cycle NHANES: from 2001–2002 on, divide each 2-year weight by the number of cycles
  combined. 1999–2002 must use the 4-year weights, with share 2/k when combined. The 2017–March
  2020 file covers 3.2 years: with 2015–2016, use 2/5.2 × WTMEC2YR and 3.2/5.2 × WTMECPRP.

Rules that invalidate inference if broken:
- **Subgroups as domains, never row deletion**: R `subset(design, age >= 18)` on the design object;
  Stata `svy, subpop()`. Filtering the data frame first gives wrong SEs.
- Always declare strata + PSU; weights alone give model-based SEs that are too small.
- Report the **unweighted n** as the sample; weighted totals are population estimates.
- Report the design effect or effective n where precision matters; discuss large differences
  between weighted and unweighted results.
- Spline "threshold" or breakpoint claims need a prespecified non-linearity test and a CI for the
  breakpoint; a searched cut-off is exploratory.
- statsmodels alone has no survey design; `freq_weights` treats each person as w people and the CI
  collapses. Use R `survey` (or SAS PROC SURVEY*) for survey inference.

```r
library(survey)
des <- svydesign(id = ~SDMVPSU, strata = ~SDMVSTRA, weights = ~WTMEC2YR, data = df, nest = TRUE)
svymean(~bmi, des, na.rm = TRUE)
m1 <- svyglm(outcome ~ exposure + age + sex, design = des, family = quasibinomial())
m2 <- svyglm(outcome ~ exposure + age + sex + income + education + smoking + bmi,
             design = des, family = quasibinomial())
exp(cbind(wOR = coef(m2), confint(m2)))["exposure", ]   # t-based CI on design df
summary(svyglm(outcome ~ exposure + age, design = subset(des, sex == "Male"),
               family = quasibinomial()))                 # subgroup: drop the stratifying variable
```

- Sequential models: Model 1 (age, sex), Model 2 (plus socioeconomic, lifestyle, comorbidity).
- Weighted Table 1: R `tableone::svyCreateTableOne()` (with `smd = TRUE` for balance).
- WQS mixture regression (`gWQS`) ignores strata and PSUs: exploratory only.
- **Cross-national comparisons**: never pool countries in one regression; analyse each with its own
  design, show side by side, and **test the difference**: ratio of wORs = exp(b1 − b2), SE =
  √(s1² + s2²), using design-based SEs. "Significant in one country, not the other" is the
  difference-in-significance fallacy.

Results template: "In the weighted analysis of [unweighted N] participants from [DATASET], the Model
2 weighted odds ratio for [OUTCOME] comparing [EXPOSURE] with [REFERENCE] was [X.XX] (95% CI
[X.XX–X.XX]; P = [exact]), adjusted for [covariates]."

Reviewer flags: weights not applied; strata/PSU missing; wrong weight; multi-cycle weights not
combined correctly; countries pooled; raw counts instead of weighted proportions; stratifying
variable kept as covariate in its own subgroup; missing-data handling not stated.

## 4. Claims-based disease definitions (ICD-10, e.g. Korean NHIS)

ICD-10 is the international diagnosis coding system. One claim is not enough to define a disease
(rule-out codes, coding errors).

| Pattern | Rule | Notes |
|---|---|---|
| N-claim rule | Code appears ≥ N times within T months | ≥1 (sensitive), ≥2 in 12 months (standard), ≥3 (strict sensitivity analysis) |
| Claim + medication | ≥1 code AND a disease-specific drug (ATC code) | Recommended for chronic disease: hypertension I10–I15 + ATC C02–C09; diabetes E10–E14 + A10; hyperlipidaemia E78 + C10; depression F32–F33 + N06A |
| Look-back for incident cases | No code during a washout before the index date | 1 year minimum, 3 years recommended, 5+ strongest |
| Time-window outcomes | Complication code within T1–T2 days | 0–30 days post-procedure; 30–90 delayed; 90 days–1 year chronic |
| Hierarchical | Level 1 block (E10–E14), level 2 subcategory (E11), level 3 plus drug and lab | Test several levels as sensitivity analyses |

- Korea uses ICD-10-KM (same base codes, some local extensions).
- Charlson Comorbidity Index from claims: cite the adaptation (Quan 2005 for ICD-10).
- Covariates from the most recent data **before** the index date (claims, health exam, questionnaire).
- Sensitivity analyses: stricter definition, negative control outcomes and exposures, several
  look-back periods.
- Checklist: code ranges given; number of claims; time window; look-back; drug confirmation with ATC
  codes; data source (inpatient, outpatient, both); CCI adaptation cited; ICD-9/ICD-10 transition
  handled; alternative-definition sensitivity analysis included.
- Never invent specific code lists: ask the student for the validated list or mark `[VERIFY]`.
