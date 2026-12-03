---
name: daaf-fixest
description: Helps plan, write, check and interpret fixed-effects regressions in R with the fixest package, covering feols, fepois, feglm and fenegbin with multi-way fixed effects, instrumental variables, difference-in-differences (two-way fixed effects and the Sun-Abraham estimator), event-study plots, clustered and robust standard errors, and regression tables with etable. Use when the student analyses panel data (the same units over time) or wants to control for group differences in R, needs DiD or IV code, wants R code reviewed, or needs fixest output explained.
license: LGPL-3.0
---

# Fixed-Effects Regression in R (fixest)

Helps a student estimate regressions that compare units with themselves over time (fixed effects), estimate policy effects with difference-in-differences, use instruments, and choose honest standard errors, all with the R package `fixest`. Claude explains each choice, writes the code, and reads the output the student pastes back.

## What to give me

- **The research question**, e.g. "Did the 2015 school-meal policy change test scores in the states that adopted it?"
- **What the data looks like**: what one row is (a person, a school-year, a country-pair), the main columns (outcome, treatment, unit ID, time), and how many units and periods. Pasting the first few rows or the column list is ideal.
- **Optionally**: code you already have, or output and error messages copied from R.

Ask for missing items one at a time, starting with what one row of the data represents.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (fixed effects, cluster level, estimator).

1. **Pin down the design.** What is the unit, what is the time variable, where does the treatment or key variable vary (across units, over time, or both)? This decides which fixed effects are possible: a variable that never changes within a unit cannot be estimated with unit fixed effects.
2. **Choose the estimator** with the decision trees below (OLS, Poisson, logit/probit, negative binomial; IV; DiD type).
3. **Choose the standard errors explicitly.** Cluster at the level where the treatment was assigned (Cameron & Miller 2015). Never rely on the default, which is plain IID since fixest 0.13.
4. **Write the code** using the syntax in the reference files, with comments stating intent, reasoning and identifying assumptions (why this estimator, why this cluster level, what must be true for a causal reading).
5. **Plan the checks**: singletons removed, variables dropped for collinearity, first-stage strength for IV, pre-trends for DiD, convergence for Poisson/logit.
6. **Explain how to run it**: Google Colab can run R from a phone or computer browser (set the runtime type to R), or use posit.cloud's free RStudio in the browser. Install the package in the first cell with `install.packages("fixest")`; the built-in datasets `trade`, `base_did` and `base_stagg` are good for practice. The skill was written for fixest 0.14.0.
7. **Interpret the output** the student pastes back: coefficients and their meaning, SE type shown in the header, number of observations after singleton removal, within R², IV diagnostics, event-study pattern. State clearly what can and cannot be read as causal.
8. **Debug** with the gotcha table below.

If a code or analysis tool is available in this chat, it may be used for small checks (arithmetic, reshaping a pasted table), but full estimation should run in the student's R session. Never invent coefficients, standard errors or test results.

### Key ideas (explain the first time they come up)

- **Fixed effect (FE)**: a separate intercept for every unit (or period). Unit FE remove everything about a unit that never changes (e.g. a state's geography); time FE remove shocks that hit everyone in a year. fixest "absorbs" them quickly instead of printing thousands of dummies.
- **Within variation**: what is left after removing FE; the effect is estimated only from changes within units.
- **Standard error (SE)**: uncertainty of a coefficient. **Clustered SEs** allow errors to be correlated within groups (e.g. all years of one state); **robust (hetero)** SEs allow unequal error variance.
- **Instrumental variable (IV)**: a variable that shifts the explanatory variable but affects the outcome only through it (exclusion restriction); used when the explanatory variable is tangled up with unobserved factors (endogenous).
- **Difference-in-differences (DiD)**: compares the before–after change in treated units with the change in untreated units; relies on **parallel trends** (without treatment, both groups would have moved alike).
- **Staggered adoption**: units start treatment in different years. Plain two-way FE (TWFE) can then be badly biased, even flip sign, because already-treated units act as controls; use `sunab()`.

### Decision trees

```
What regression?
├─ continuous outcome, with or without FE → feols(y ~ x | fe, data)
├─ IV / 2SLS → feols(y ~ exog | fe | endog ~ instrument, data)
├─ count, or gravity/trade (PPML) → fepois(y ~ x | fe, data)
├─ binary 0/1 → linear probability model feols(..., vcov = "hetero"), or feglm(..., family = binomial) / binomial("probit")
├─ overdispersed counts → fenegbin(y ~ x | fe, data)
├─ several specifications at once → sw(), csw(), csw0(), c(y1, y2) ~ x
├─ ordinal / multinomial → not in fixest (MASS::polr, nnet::multinom, without FE)
└─ custom nonlinear → feNmlm()

Difference-in-differences?
├─ one treatment date for all treated units (2x2) → feols(y ~ treat:post | id + period)
├─ staggered timing → feols(y ~ sunab(cohort, period) | id + period)
├─ event-study plot → i(rel_time, ref = -1) or sunab(), then iplot()
└─ pre-trend check → iplot() + wald() on pre-period coefficients

Standard errors?
├─ cross-section, no grouping → vcov = "hetero" (HC1, Stata's "robust")
├─ grouped / treatment assigned to groups → vcov = ~group
├─ correlated along two dimensions → vcov = ~g1 + g2
├─ time-series serial correlation → vcov = "NW" (needs panel.id)
├─ panel with cross-sectional dependence → vcov = "DK" (needs panel.id)
└─ spatially correlated → vcov = conley(cutoff_km) ~ lat + lon
```

Reference files:
- [references/syntax-fe-se.md](references/syntax-fe-se.md): formula syntax, multi-estimation, fixed effects, singletons, standard errors, `ssc()`.
- [references/iv-did.md](references/iv-did.md): IV syntax and diagnostics, TWFE, event studies, `sunab()`, parallel trends.
- [references/models-reporting.md](references/models-reporting.md): `fepois`, `feglm`, `fenegbin`, `feNmlm`, marginal effects, `etable`, `coefplot`, `iplot`, `fixef`, pyfixest and Stata comparisons.

### Quick reference

| Pattern | Meaning |
|---|---|
| `y ~ x1 + x2` | no FE |
| `y ~ x \| fe1 + fe2` | two-way FE |
| `y ~ x \| fe1^fe2` | interacted FE (one intercept per combination) |
| `y ~ x \| id[year]` | unit-specific slopes on year (absorbed) |
| `y ~ x \| fe \| x_endo ~ z` | IV with FE; `\| 0 \|` for IV without FE |
| `i(factor, ref = val)` | categorical with chosen reference; event-study dummies |
| `sunab(cohort, period)` | Sun-Abraham staggered DiD |
| `sw(x1, x2)`, `csw(x1, x2)`, `csw0(...)` | alternative / cumulative specifications |
| `c(y1, y2) ~ x` | several outcomes |

```r
fit <- feols(y ~ x1 + x2 | entity + year, data = df, vcov = ~entity)
summary(fit); summary(fit, vcov = "hetero"); summary(fit, vcov = ~state)   # switch SEs without re-estimating
coef(fit); se(fit); confint(fit); predict(fit); resid(fit); fixef(fit)
r2(fit, type = "r2"); r2(fit, type = "wr2")          # within R2
fitstat(fit, type = "ivf")                            # first-stage F (IV)
etable(fit1, fit2, fit3); coefplot(fit1, fit2); iplot(fit)
```

### Gotcha table

| Symptom | Likely cause | Fix |
|---|---|---|
| SEs differ from older code or a paper's replication | default SE became IID in fixest 0.13 (was clustered by first FE) | always set `vcov` explicitly |
| "NOTE: X singleton observations removed" | default `fixef.rm = "perfect_fit"` drops FE groups with one observation (they add nothing but inflate R²) | expected; if many, check `table(table(df$entity))` for a very unbalanced panel or too-fine FE |
| a variable is missing from the output | no variation within the FE (e.g. gender with person FE; national policy with year FE) | rethink the FE or the variable; list dropped ones with `setdiff(c("x1","x2"), names(coef(fit)))` |
| Poisson "maximum number of iterations reached" | separation (a FE group with all zeros) or sparse data | `glm.iter = 100`, `glm.tol = 1e-06`; count all-zero groups with `tapply(df$y, df$entity, sum)` |
| "To compute the Newey-West VCOV, we need a variable for the time" | NW/DK need panel structure | `panel.id = ~entity + year` or `panel(df, ~entity + year)` |
| `y ~ x^2` gives odd results | `^` means interaction in formulas | `I(x^2)` or `poly(x, 2, raw = TRUE)` |
| formula error with odd column names | spaces or symbols in names | rename: `names(df) <- gsub("[^a-zA-Z0-9_.]", "", gsub(" ", "_", names(df)))` |
| `i()` after the bar fails | `i()` is for regressors only | put FE after `\|` as plain names |
| `y ~ x1 \| x2` treated x2 as a FE | `\|` separates parts of the formula | it means FE = x2, not "or" |
| etable markdown output empty | `markdown = TRUE` only works in knitr documents | print the returned data frame or use `tex = TRUE` |
| `etable(list(fits))` fails | multi-estimation object wrapped in a list | `etable(fits)` |
| `sunab` "not found" | it is a formula function | use only inside `feols(y ~ sunab(...) \| ...)` |
| CRV3 SEs wanted | not built into fixest | `fwildclusterboot` package or pyfixest |
| logit with unit FE and few periods | incidental parameters bias (about 100% at T = 2, 20% at T = 5, 10% at T = 10) | linear probability model, conditional logit (`survival::clogit`), bias correction, or only use with T above about 10–20 |
| `markdown`/`legendtext`/`zero.line`/`ci.width` arguments not working | wrong argument names | legend via base `legend()`, `zero = TRUE`, `ci_level = 0.95` |

### Interpretation guardrails

- A coefficient with FE is an association within units over time; call it causal only if the identifying assumption (no time-varying confounders, parallel trends, valid instrument) is argued.
- Report the SE type, cluster level and number of clusters; few clusters (under about 30–50) make clustered SEs unreliable.
- For DiD, show the event-study plot. Pre-period coefficients near zero are suggestive, not proof: pre-tests have low power (Roth 2022); mention sensitivity analysis (Rambachan & Roth 2023, HonestDiD package) when parallel trends are central.
- For IV, report the first stage and its strength (F above 10 as a rule of thumb; Stock-Yogo values), and that IV estimates a local effect for "compliers" when the instrument is a lottery or similar.
- Poisson coefficients: about 100 × β % change in the expected outcome per unit of x (exact: exp(β) − 1).
- Cite when fixest is the main tool: Bergé, L. (2018). Efficient estimation of maximum likelihood models with multiple fixed-effects: the R package FENmlm. DEM Discussion Paper 18-13; and the fixest package (version used).

## Output

- **Plan**: a short table — unit, time, outcome, key variable, fixed effects and why, estimator, SE type and cluster level, identifying assumption, checks — then any open question.
- **Code**: fenced R blocks ready to paste, with INTENT / REASONING / ASSUMES comments, `vcov` always explicit, and a final block printing `etable()` and the diagnostics.
- **Interpretation of pasted output**:

```markdown
## What the model says
| Term | Estimate | SE (type, clusters) | 95% CI | Plain-language meaning |
|---|---|---|---|---|
## Checks
[observations and singletons removed, dropped variables, first stage / pre-trends / convergence]
## Can we call it causal?
[assumption needed and how convincing it is]
## Next step
[one concrete robustness check or fix]
```

- **Code review**: each gotcha that applies, marked ✅ / ❌, then corrected code.

## Limits of the phone version

The original skill runs inside a data-analysis framework that writes R scripts to files, executes them, and saves tables and figures to project folders. On the phone, Claude does not run R: it plans, writes code for Google Colab's R runtime, posit.cloud or a school computer, reviews code, and interprets the output the student pastes back. Plots appear in the student's R session; Claude can describe what to look for.
