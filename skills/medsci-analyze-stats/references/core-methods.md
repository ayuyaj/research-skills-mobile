# Core methods: tests, regression, covariates, missing data, multiplicity, repeated measures, Likert

## 1. Choosing a test

### Step 1: outcome type

| Outcome | Go to |
|---|---|
| Continuous (measurement, score) | Step 2A |
| Binary or categorical | Step 2B |
| Time-to-event | Survival (agreement-and-survival.md) |
| Agreement or reliability | Agreement (agreement-and-survival.md) |
| Diagnostic accuracy (Se/Sp/AUC) | diagnostic-and-prediction.md |

### Step 2A: continuous outcome

| Groups | Pairing | Roughly normal? | Test |
|---|---|---|---|
| 1 | – | Yes | One-sample t-test |
| 1 | – | No | Wilcoxon signed-rank (one-sample) |
| 2 | Independent | Yes | Welch t-test |
| 2 | Independent | No | Mann-Whitney U |
| 2 | Paired | Yes | Paired t-test |
| 2 | Paired | No | Wilcoxon signed-rank |
| 3+ | Independent | Yes | Welch ANOVA + Games-Howell post-hoc |
| 3+ | Independent | No | Kruskal-Wallis + post-hoc |
| 3+ | Repeated | Yes | RM ANOVA (or mixed model, section 6) |
| 3+ | Repeated | No | Friedman test |
| – | Correlation | Yes | Pearson r |
| – | Correlation | No | Spearman rho |
| – | Several predictors | – | Multiple linear regression |

### Step 2B: categorical outcome

| Groups | Pairing | Condition | Test |
|---|---|---|---|
| 1 | – | – | Binomial / z-test for a proportion |
| 2 | Independent | Expected counts ≥ 5 | Chi-squared |
| 2 | Independent | Expected < 5 (rule of thumb) | Fisher's exact |
| 2 | Paired | – | McNemar |
| 2+ | Independent | Ordered groups | Chi-squared for trend |
| 3+ | Independent | Expected ≥ 5 | Chi-squared |
| 3+ | Paired | – | Cochran's Q |
| – | Several predictors | Binary outcome | Logistic regression |

### Step 3: controlling for confounders (other factors that affect both exposure and outcome)

| Situation | Method |
|---|---|
| Continuous outcome | Multiple linear regression |
| Binary outcome | Logistic regression |
| Survival outcome | Cox proportional hazards |
| Observational treatment comparison | Propensity score (causal-and-survey.md) |
| Repeated measures with missing data | Mixed model / GEE |

### Normality: decide from design and shape, not a test's P value

- Always look at a QQ plot or histogram.
- Skewness: |skew| > 1 means median (IQR) and a rank test; otherwise mean (SD) and Welch.
- Shapiro-Wilk / Kolmogorov-Smirnov are **not** a gate: they reject trivial departures at large n,
  miss real ones at small n, KS with estimated mean/SD is miscalibrated, and choosing a test by a
  preliminary test distorts the type I error.
- Two independent groups: **Welch's t-test** by default; 3+ groups: Welch ANOVA. Levene's test is
  not a gate; Mann-Whitney is not a remedy for unequal variances.
- n > 30 per group: the t-test is often adequate (central limit theorem), but extreme skew or
  outliers can still undermine it.
- Comparing the **spread** of two measurements on the same units: F-test and Levene's test assume
  independent samples, so they do not apply. With one pair per unit and roughly bivariate-normal
  data, use the Pitman-Morgan test. Several pairs per unit: see pseudoreplication in
  agreement-and-survival.md; otherwise ask a statistician.

### Common reviewer flags
- An independent-samples test on paired data (including F or Levene on paired variances).
- Asymptotic chi-squared with small expected counts.
- Assumption checks not reported; test-choice rationale missing from Methods.
- No multiplicity handling when several confirmatory contrasts are interpreted together.

## 2. Regression

### Logistic regression (binary outcome)

Assumptions:
1. Binary outcome.
2. Continuous predictors linear in the log-odds (check with Box-Tidwell or a spline).
3. Independent rows. If rows cluster within patients (several lesions or visits), use
   cluster-robust standard errors (statsmodels `cov_type="cluster"`, `cov_kwds={"groups": id}`)
   or a mixed-effects logistic model; a naive CI is too narrow.
4. Collinearity inspected with VIF computed **with an intercept** in the design matrix.
5. Enough events: EPV (events per variable) ≥ 10 minimum, ≥ 20 recommended, counting
   **parameters** (a k-level category uses k−1) and the rarer outcome class. For a prediction
   model, justify N with the Riley et al. criteria (R `pmsampsize`), not EPV alone.

Variable selection:
- **Never** select covariates by univariable P value ("P < 0.10 in univariable analysis"). It drops
  masked confounders and makes prediction models optimistic.
- Effect of one exposure (etiologic): prespecify covariates from a DAG (a causal diagram) or
  subject knowledge; confounders only, not mediators or colliders (section 3).
- Prediction: prespecified candidates, penalisation or shrinkage if data are limited, no
  univariable filter; any data-driven selection is repeated inside the bootstrap.
- Crude ORs may sit beside adjusted ORs as description, not as a selection step.
- Follow STROBE (observational) or TRIPOD (prediction) reporting.

Model assessment:
- Calibration: intercept + slope (bootstrap optimism-corrected) + flexible calibration plot; **not**
  Hosmer-Lemeshow (deprecated). See diagnostic-and-prediction.md.
- Discrimination: C-statistic (= AUC). 0.7–0.8 acceptable, 0.8–0.9 excellent, > 0.9 outstanding.
- VIF > 5: inspect. Collinearity among adjustment covariates does not bias the exposure estimate,
  so do not drop a confounder on VIF alone. For multi-level categories use the generalised VIF.

Required outputs: OR table (univariable and multivariable OR with 95% CI and P); C-statistic with
CI labelled **apparent**, plus the bootstrap optimism-corrected value; calibration intercept, slope
and plot; VIF table (supplement); Box-Tidwell results (supplement); forest plot of adjusted ORs.

| Variable | Univariable OR (95% CI) | P | Multivariable OR (95% CI) | P |
|---|---|---|---|---|
| Age (per 10 y) | 1.45 (1.12–1.88) | 0.005 | 1.32 (1.01–1.73) | 0.042 |

Template sentence (fill every bracket from output; do not write "good discrimination" unless the
numbers support it): "Multivariable logistic regression was used to estimate the association of
[exposure] with [outcome], adjusted for [covariates], which were prespecified from [a DAG / prior
literature]. The apparent C-statistic was [X.XXX] (95% CI [X.XXX–X.XXX]); after bootstrap optimism
correction ([B] resamples) it was [X.XXX], with a calibration slope of [X.XX]. [Exposure] was
associated with [outcome] (adjusted OR [X.XX], 95% CI [X.XX–X.XX]; P = [exact])."

Pitfalls: OR ≠ RR when the event rate is > 10% (OR overstates RR); EPV < 10 risks overfitting
(consider penalised regression); always state the reference category and units ("per 10 years");
complete separation needs Firth's penalised likelihood or a two-stage design.

Python note: scikit-learn's `LogisticRegression` is L2-penalised by default (C = 1.0), so its
exponentiated coefficients are shrunk ORs. For inference use statsmodels `Logit`/`GLM`, or set
the penalty off explicitly and say why.

### Multiple linear regression (continuous outcome)

Assumptions (LINE + collinearity): **L**inearity (residuals vs fitted); **I**ndependence (if
repeated, use a mixed model or GEE); **N**ormal residuals (QQ plot; with n > ~30 per parameter
the CIs are robust); **E**qual variance (residuals vs fitted, scale-location); VIF with intercept;
no influential outliers (Cook's distance < 4/n).

| Violation | Fix |
|---|---|
| Non-linearity | Log transform, polynomial or spline terms, GAM |
| Unequal variance | Robust SE, weighted least squares |
| Non-normal residuals | Transform outcome, bootstrap CI |
| Collinearity | Inspect; combine variables measuring one construct, or ridge; do not drop a confounder on VIF alone |

Report R² and adjusted R² (in medicine 0.2–0.4 can be meaningful); always produce the 4-panel
diagnostic plot (residuals vs fitted, QQ, scale-location, residuals vs leverage). Coefficient table:
β (95% CI) and P per variable, with units; R² and adjusted R² rows; VIF table.

Template: "Multiple linear regression was performed with [outcome] as the dependent variable. The
model explained [X]% of the variance (adjusted R² = [0.XX]). After adjusting for [covariates],
[variable] had a coefficient of [X.XX] (95% CI [X.XX to X.XX]; P = [exact]). Model assumptions were
assessed with residual diagnostic plots ([state what they showed])."

## 3. Covariate pitfalls

### Structural zeros and dose/duration variables
Applies when a dose or duration is tied to a category (pack-years under smoking status,
grams/week under alcohol use, years since quitting under former smoker).
- **Do not impute structural zeros.** A never-smoker's pack-years is 0 by definition, not missing.
  Set it explicitly (`if status == "never": dose = 0`) and impute only the genuinely missing values
  among the exposed. Imputing it invents a dose for unexposed people.
- **Adjust for status, not dose.** If zeros are stored as blank, a complete-case model with the dose
  variable silently drops the whole unexposed group (often 40–60% of n). Adjust for the category
  (never/former/current) and keep the continuous dose for an exposed-only secondary analysis.
  Report n before and after fitting.

### Over-adjustment in a cross-sectional outcome model
- Do **not** adjust for a consequence or mediator of the outcome (over-adjustment / collider bias).
  Example: with eGFR (kidney function) as outcome, serum uric acid rises because kidney function is
  low, so it is a consequence, not a confounder; blood pressure and HbA1c are often similar.
  Classify each candidate against a DAG as confounder / mediator / outcome-consequence / collider;
  keep only confounders in the primary model.
- "It differs in Table 1" is not a reason to adjust.
- Make a parsimonious design-based model primary; report the fuller model as a sensitivity analysis
  with and without the suspect covariate; print VIF and the n actually fitted. If the estimate moves
  materially, say so in the abstract and conclusion.
- **Compare adjusted and unadjusted on the same rows.** If added covariates have missing values,
  the n shrinks; refit the unadjusted model on the reduced complete-case rows too (or use multiple
  imputation so all models share one dataset). Never say "adjustment changed the estimate" when
  the two models used different people.

## 4. Missing data

| Mechanism | Meaning | Example |
|---|---|---|
| MCAR | Missing completely at random | Sample lost in transit |
| MAR | Missingness depends on observed data | Older patients drop out more |
| MNAR | Depends on the unobserved value itself | Sicker patients miss follow-up |

MNAR cannot be ruled out statistically. Decide by mechanism and model, **not by the % missing**:

| Situation | Complete-case (CC) | Multiple imputation (MI) |
|---|---|---|
| Missing covariates, missingness unrelated to outcome (given covariates) | Unbiased even if MAR/MNAR in the covariate | Adds precision if auxiliary info is strong |
| Missing covariates, missingness related to outcome | Biased | Recommended, outcome in the imputation model |
| Missing outcome only, MAR given model covariates | Unbiased | Only helps with auxiliary variables |
| Missing outcomes in longitudinal data analysed by a mixed model | Not needed: the mixed model uses all observed outcomes, valid under MAR | Not needed for the outcome |
| MNAR plausible | Biased | Also biased; add delta-adjusted / pattern-mixture sensitivity analyses |

MICE (multiple imputation by chained equations):
1. Choose an imputation model per variable: continuous = predictive mean matching or regression;
   binary = logistic; multinomial = polytomous; ordinal = proportional odds.
2. Number of imputed datasets m ≥ the % of incomplete cases (30% incomplete means m ≥ 30).
3. Include every analysis-model variable **and the outcome** in the imputation model.
4. Analyse each dataset the same way and pool with **Rubin's rules**: estimate = mean of the m
   estimates; total variance T = W + (1 + 1/m)B (W = mean within-imputation variance, B =
   between-imputation variance); CI on t with Rubin's df. Averaging estimates alone gives no valid SE.
- Never use mean imputation, LOCF (last observation carried forward) or single imputation.
- Do not use scikit-learn `IterativeImputer` for inference (treats categories as continuous; no
  Rubin pooling). Little's MCAR test cannot tell MAR from MNAR.

```python
import statsmodels.api as sm
from statsmodels.imputation import mice
imp = mice.MICEData(df)              # numeric columns only (dummy-code categories first)
fit = mice.MICE("outcome ~ exposure + age + sex", sm.GLM, imp,
                init_kwds={"family": sm.families.Binomial()}).fit(n_burnin=10, n_imputations=30)
print(fit.summary())                 # pooled with Rubin's rules
```

```r
library(mice)
imp <- mice(df, m = 20, method = "pmm", seed = 42)
summary(pool(with(imp, lm(y ~ x1 + x2))))
```

Template: "Missing data ranged from [X]% ([variable A]) to [Y]% ([variable B]); [Z]% of participants
had at least one missing value. Assuming data were missing at random given [variables], multiple
imputation by chained equations ([m] datasets; imputation model including the outcome and
[auxiliary variables]) was used, pooled with Rubin's rules. In the complete-case analysis
(n = [n]) the estimate was [X.XX] (95% CI [..]) versus [X.XX] (95% CI [..]) after imputation."
Do not write "consistent results" unless the numbers show it.

Reviewer flags: no per-variable missing counts; listwise deletion unjustified; mean imputation or
LOCF; no CC-vs-MI sensitivity analysis; mechanism not stated.

## 5. Multiple testing and many-exposure scans

- **FWER** (family-wise error: chance of any false positive; Bonferroni α/m, Holm, or a
  permutation threshold) for a **confirmatory** claim.
- **FDR** (false discovery rate: expected share of false hits; Benjamini-Hochberg, or
  Benjamini-Yekutieli under arbitrary dependence) for **discovery**, framed as hypothesis-generating.
- Always report the method **and m, the number of tests**, applied to the whole tested set. Shrinking
  m to the favoured hits, or raw P < 0.05 over hundreds of tests, is the core error.
- **Replication is the real safeguard**: split-half discovery/replication (matched case proportion),
  a second cohort or survey cycle; require the same direction and report the replication rate. A
  held-out validation set is used once. A single-cohort FDR-significant scan is exploratory.
- **Correlated exposures**: raw Bonferroni is too conservative; use a permutation threshold or an
  effective number of tests (eigenvalues of the correlation matrix). A single-exposure hit can be a
  marker for a correlated true cause; use clustering or a mixture model (elastic net, WQS, quantile
  g-computation, BKMR) before any causal reading.
- Put every tested exposure with its effect size and P/q in a supplement; label nominal hits as not
  surviving correction; report magnitudes (with large n trivial effects pass any threshold); a
  permutation test with k permutations cannot resolve P below about 1/k. With survey data, combine
  design-based SEs and the correction.

```r
padj_fdr  <- p.adjust(pvals, method = "BH")
padj_fwer <- p.adjust(pvals, method = "holm")
```

## 6. Repeated measures (same subjects measured over time)

| Condition | Method |
|---|---|
| No missing data, few time points, sphericity met | RM ANOVA |
| Missing data (MAR), continuous outcome | **Linear mixed model (LMM), preferred** |
| Missing data, binary/count outcome | GEE (or GLMM) |
| Individual trajectories needed | LMM with random slope |
| Population-average effect only | GEE |

- Data must be in **long format** (one row per subject per time).
- **RM ANOVA**: report Mauchly's test (W, P, epsilon); if violated, Greenhouse-Geisser correction
  (Huynh-Feldt slightly liberal; multivariate test as alternative). Drops any subject with a missing
  time point; hard to add covariates; needs equal spacing.
- **LMM**: start with random intercept; add a random slope if the spaghetti plot shows varying slopes;
  simplify if it does not converge. Covariance structures: CS (equal correlation), AR(1) (decays
  with lag; equal spacing), unstructured (few time points); compare with AIC/BIC.
- **GEE**: population-averaged effects; working correlation exchangeable/AR(1)/unstructured; needs
  MCAR (or weighted GEE) and at least 30–40 subjects.
- Required: spaghetti plot by group; fixed effects (β, 95% CI, P) and random-effect variances; the
  **time × group interaction** reported prominently; AIC/BIC for structure choice; n per time point
  and the assumed missing mechanism. Do not impute missing outcomes for an LMM.

Templates: "A linear mixed-effects model with [random intercepts / random intercepts and slopes] for
subjects was fitted, with time as [continuous in [units] / categorical]. The time × group interaction
was β = [X.XX] (95% CI [X.XX to X.XX]; P = [exact])." Say rates differed only if the interval
supports it. "Repeated-measures ANOVA was performed with the Greenhouse-Geisser correction (ε =
[X.XX]). For the time × group interaction, F([df1], [df2]) = [X.XX], P = [exact]."

Packages: Python statsmodels `mixedlm`, `GEE`; pingouin for RM ANOVA. R `lme4` + `lmerTest`,
`nlme` (correlation structures), `geepack`.

## 7. Survey and Likert rating scales

- Per item: median, IQR and frequency distribution. Group comparisons: Mann-Whitney or
  Kruskal-Wallis (ordinal data). Figure: diverging stacked bar chart.
- Internal consistency: Cronbach's alpha with item-rest correlations.
- **Reverse-coding guard (before reliability)**: recode every negatively worded item as
  `(min + max) − x` before computing totals or alpha. An un-recoded reverse item gives a
  **negative** item-rest correlation and can make alpha negative: that is a coding bug, not
  evidence of several constructs. Flag any negative item-rest correlation as a reverse-coding
  suspect and warn if alpha is negative.

```python
import numpy as np, pandas as pd
items = ["E1", "E2", "E3", "E4", "E5"]; reverse = ["E3"]; lo, hi = 1, 5
X = df[items].copy()
X[reverse] = (lo + hi) - X[reverse]
k = len(items)
alpha = k / (k - 1) * (1 - X.var(ddof=1).sum() / X.sum(axis=1).var(ddof=1))
for c in items:
    r = X[c].corr(X.drop(columns=c).sum(axis=1))
    print(f"{c}: item-rest r = {r:.3f}{'  <- reverse-code suspect' if r < 0 else ''}")
print(f"Cronbach's alpha = {alpha:.3f}{'  WARNING: negative' if alpha < 0 else ''}")
```
