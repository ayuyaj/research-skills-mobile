# Instrumental variables and difference-in-differences (fixest 0.14.0)

## IV syntax

```r
fit <- feols(y ~ x_exog | 0 | x_endog ~ z_instrument, data = df)                   # no FE
fit <- feols(y ~ x_exog | entity + year | x_endog ~ z_instrument, data = df)       # with FE
fit <- feols(y ~ 1 | fe | x_endog ~ z1 + z2, data = df)                            # over-identified
fit <- feols(y ~ x_exog | fe | x_endog1 + x_endog2 ~ z1 + z2, data = df)          # two endogenous
fit <- feols(y ~ x_exog | entity + year | x_endog ~ z1, data = df, vcov = ~entity)
```

Use `1` when there are no exogenous regressors and `0` in the FE slot when there are no FE. Instruments must be at least as many as endogenous variables (order condition).

## First stage and diagnostics

```r
summary(fit, stage = 1)                                  # first-stage regression
fitstat(fit, type = "ivf")                               # first-stage F
fitstat(fit, type = "ivwald")                            # Wald on excluded instruments, uses the model's vcov
fitstat(fit, type = ~ivf + ivwald + kpr + cd + sargan + wh)
fitstat(fit, type = "ivf")$ivf$stat
fitstat(show_types = TRUE)                               # list valid type names
```

| Type | Meaning | Use |
|---|---|---|
| `ivf` | first-stage F | always (rule of thumb F above 10) |
| `ivwald` | first-stage Wald with model vcov | preferred with robust/clustered SEs |
| `kpr` | Kleibergen-Paap rank | weak-instrument test; NA (with warning) unless IID vcov or exactly identified |
| `cd` | Cragg-Donald F | IID errors; compare with Stock-Yogo |
| `sargan` | over-identification test | more instruments than endogenous variables |
| `wh` | Wu-Hausman | is IV needed? (H0: exogenous) |

`"ivf.kp"` and `"ivwald.kp"` do not exist (a dot means a component such as `ivf.stat`, `ivf.p`).

Check: first-stage coefficients have the expected sign and are significant; F above 10 (Staiger & Stock 1997) for one endogenous variable.

### Stock-Yogo critical values (Cragg-Donald F, one endogenous regressor, maximal size of a nominal 5% Wald test)

| Maximal size | 1 instrument | 2 instruments | 3 instruments |
|---|---|---|---|
| 10% | 16.38 | 19.93 | 22.30 |
| 15% | 8.96 | 11.59 | 12.83 |
| 20% | 6.66 | 8.75 | 9.54 |
| 25% | 5.53 | 7.25 | 7.80 |

(Relative-bias critical values are a different table and exist only for 3 or more instruments.)

| Situation | Test | Threshold |
|---|---|---|
| one endogenous, IID | `ivf` or `cd` | above 10 / Stock-Yogo |
| one endogenous, clustered | `ivwald` | above 10 (approximate) |
| several endogenous | `cd` | Stock-Yogo |
| over-identified | `sargan` | p above 0.05 (no evidence against validity) |
| endogeneity question | `wh` | p below 0.05 suggests endogeneity |

Weak instruments bias IV toward OLS and distort tests.

### Common IV designs

```r
# Lottery: random offer instruments for attendance (estimates a LATE for compliers)
feols(test_score ~ demographics | district | charter_attend ~ lottery_win, data = df, vcov = ~school)
# Distance: proximity to college for education (exclusion: distance affects wages only through education)
feols(log_wage ~ experience | 0 | education ~ college_proximity, data = df, vcov = "hetero")
# Policy: compulsory schooling laws for education
feols(log_wage ~ 1 | birth_cohort + state | education ~ compulsory_years, data = df, vcov = ~state)
# Shift-share (Bartik): sum of local industry shares x national industry growth
feols(y ~ controls | region + year | employment_change ~ bartik, data = df, vcov = ~region)
```

## TWFE difference-in-differences

```r
data(base_did, package = "fixest")
fit <- feols(y ~ treat:post | id + period, data = base_did, vcov = ~id)
fit <- feols(y ~ treated | id + period, data = df, vcov = ~id)     # pre-computed indicator
```

TWFE is fine with a single treatment date, homogeneous effects and no anticipation. With staggered timing and effects that differ across units or time, TWFE makes "forbidden comparisons" (already-treated units as controls, negative weights) and can be severely biased, even change sign (Goodman-Bacon 2021; de Chaisemartin & D'Haultfoeuille 2020). Use `sunab()`.

Cluster at the treatment-assignment level (state policy → `vcov = ~state`).

## Event study with `i()`

```r
df$rel_year <- df$year - df$treatment_year
fit <- feols(y ~ i(rel_year, ref = -1) | entity + year, data = df, vcov = ~entity)
iplot(fit)
```

`ref = -1`: normalize to the period just before treatment.

| Argument | Purpose | Example |
|---|---|---|
| `ref` | omitted level | `ref = -1` |
| `keep` | dummies only for these levels; others join the reference (estimates change) | `keep = -5:10` |
| `bin` | merge extreme levels | `bin = list("-5" = ~x <= -5, "5" = ~x >= 5)` |

A plain vector like `bin = c(-5, 5)` merges those values into one level, which is usually not intended.

## Sun-Abraham (`sunab`)

Interaction-weighted estimator (Sun & Abraham 2021): saturates cohort-by-relative-time indicators, then aggregates, avoiding TWFE's negative weights. `sunab()` only works inside a fixest formula.

```r
data(base_stagg, package = "fixest")
# year_treated: 10000 = never treated, 2-10 = treatment cohorts; year: 1-10
fit_sa <- feols(y ~ x1 + sunab(year_treated, year) | id + year, data = base_stagg, vcov = ~id)
iplot(fit_sa, main = "Sun-Abraham Event Study")
summary(fit_sa, agg = "ATT")          # overall effect
summary(fit_sa, agg = "cohort")       # by cohort; agg = "period" by relative period
summary(fit_sa, agg = FALSE)          # every cohort x period estimate

base_stagg$treated <- as.numeric(base_stagg$year >= base_stagg$year_treated & base_stagg$year_treated > 0)
fit_twfe <- feols(y ~ treated + x1 | id + year, data = base_stagg, vcov = ~id)
etable(fit_twfe, fit_sa, headers = c("TWFE", "Sun-Abraham"))
```

| Argument | Purpose |
|---|---|
| 1st | cohort: period first treated (never-treated = a value never observed, e.g. 0, Inf, 10000) |
| 2nd | calendar time |
| `ref.p` | reference period(s), default -1 |
| `ref.c` | reference cohort (e.g. last-treated as control) |
| `bin.rel` | bin relative periods, e.g. `"bin::2"` (`bin` bins cohorts and periods) |
| `att` | report ATT only |

Data needs: cohort variable, time variable, unit ID in the FE, and preferably never-treated units. Without them fixest does not fall back to the last-treated cohort automatically: it drops collinear terms. Name the last-treated cohort in `ref.c` to use it as the control (its observations stay in the sample).

## Plotting

```r
iplot(fit, main = "Event Study", xlab = "Periods relative to treatment", ylab = "Estimated effect",
      ref.line = -1, zero = TRUE, ci_level = 0.95, ci.fill = TRUE, pt.pch = 20, col = "steelblue")
iplot(list(fit1, fit2), main = "TWFE vs Sun-Abraham")
legend("topright", col = 1:2, pch = 20, lwd = 1, legend = c("TWFE", "Sun-Abraham"))
png("event_study.png", width = 10, height = 6, units = "in", res = 300); iplot(fit); dev.off()
```

There is no `legendtext` argument; `zero` (not `zero.line`) draws the zero line; `ci_level` is the confidence level (`ci.width` is the width of the bracket ends).

## Parallel trends

Untestable in principle; pre-period coefficients are only suggestive.

```r
fit <- feols(y ~ i(rel_year, ref = -1) | entity + year, data = df, vcov = ~entity)
iplot(fit)                                                         # look for pre-period estimates near zero, no trend
pre_coefs <- grep("rel_year::-[0-9]", names(coef(fit)), value = TRUE)
wald(fit, keep = pre_coefs)                                         # joint test that pre-period coefficients are zero
```

Not rejecting no pre-trends does not confirm parallel trends; pre-tests have low power (Roth 2022). Present pre-period coefficients openly, argue plausibility from how the policy was decided, and consider Rambachan & Roth (2023) sensitivity analysis (HonestDiD package).

## R fixest vs pyfixest for DiD

| Feature | R fixest | pyfixest |
|---|---|---|
| TWFE | `feols(y ~ treat \| fe)` | `pf.feols("y ~ treat \| fe")` |
| Sun-Abraham | `sunab()` in formula | `pf.event_study(estimator="saturated")` |
| did2s | `did2s` package | `pf.did2s()` |
| LP-DiD | not built in | `pf.lpdid()` |
| iplot | `iplot(fit)` | `fit.iplot()` |
| ATT aggregation | `summary(fit, agg = "ATT")` | `fit.aggregate(weighting="shares")` |
| panelview | not built in | `pf.panelview()` |

## References for the student

Sun & Abraham (2021), *Journal of Econometrics* 225(2); Goodman-Bacon (2021), *Journal of Econometrics* 225(2); de Chaisemartin & D'Haultfoeuille (2020), *American Economic Review* 110(9); Roth (2022), *AER: Insights* 4(3); Rambachan & Roth (2023), *Review of Economic Studies* 90(5); Staiger & Stock (1997), *Econometrica* 65(3); Stock & Yogo (2005), in *Identification and Inference for Econometric Models*; Kleibergen & Paap (2006), *Journal of Econometrics* 133(1); Cameron & Miller (2015), *Journal of Human Resources* 50(2).
