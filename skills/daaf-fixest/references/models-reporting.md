# Other model families and reporting (fixest 0.14.0)

## fepois (Poisson, PPML)

```r
fit <- fepois(count_y ~ x1 + x2 | entity + year, data = df)
fit <- fepois(count_y ~ x1 | entity + year, data = df, glm.iter = 25, glm.tol = 1e-08)   # defaults

data(trade, package = "fixest")   # Santos Silva & Tenreyro (2006) gravity PPML
fit_ppml <- fepois(Euros ~ log(dist_km) | Origin + Destination + Year, data = trade, vcov = ~Origin + Destination)
fit_ols  <- feols(log(Euros) ~ log(dist_km) | Origin + Destination + Year, data = trade, vcov = ~Origin + Destination)
etable(fit_ols, fit_ppml, headers = c("Log-OLS", "PPML"))
```

Use for counts, log-linear/multiplicative models, and gravity models (even with a continuous outcome). Coefficient 0.05 ≈ 5% higher expected outcome per unit of x; exactly exp(β) − 1.

Many zeros: PPML handles them reasonably for gravity models; zero-inflated or hurdle models are not in fixest (`pscl::zeroinfl()`, `pscl::hurdle()`, without FE). Separation (a FE group with all zeros) can stop convergence: check `tapply(df$count_y, df$entity, sum) == 0`; drop such groups or simplify the FE.

## feglm (logit, probit, Gamma with FE)

| Family | Link | Use |
|---|---|---|
| `binomial` | logit | binary |
| `binomial(link = "probit")` | probit | binary |
| `Gamma` | inverse | positive continuous, heteroskedastic |
| `gaussian` | identity | same as feols |

```r
fit <- feglm(binary_y ~ x1 + x2 | entity, data = df, family = binomial)
fit <- feglm(binary_y ~ x1 + x2 | entity + year, data = df, family = binomial)
fit <- feglm(binary_y ~ x1 + x2 | entity, data = df, family = binomial(link = "probit"))
```

| Aspect | feols | feglm |
|---|---|---|
| Estimation | closed form | iterative (IRLS) |
| Speed | very fast | slower |
| Coefficients | linear effects = marginal effects | log-odds (logit), probit index |
| Marginal effects | the coefficients | `marginaleffects` package |

```r
library(marginaleffects)
avg_slopes(fit, variables = "x1", vcov = FALSE)                       # with FE: point estimate only, no SE
slopes(fit, variables = "x1", newdata = datagrid(x2 = c(0, 1)), vcov = FALSE)
fit_nofe <- feglm(binary_y ~ x1 + x2, data = df, family = binomial)
avg_slopes(fit_nofe, variables = "x1")                                 # without FE: estimate + SE
```

With absorbed FE, marginaleffects cannot propagate FE uncertainty and errors unless `vcov = FALSE`.

**Incidental parameters problem**: logit/probit with unit FE in short panels are biased by roughly O(1/T): about 100% at T = 2, 20% at T = 5, 10% at T = 10, 5% at T = 20, negligible at 50+. Alternatives: conditional logit (`survival::clogit()`), linear probability model (`feols` with robust/clustered SEs), bias correction (Fernandez-Val & Weidner 2016), or only use feglm with T above about 10–20.

## fenegbin (negative binomial)

```r
fit <- fenegbin(count_y ~ x1 + x2 | entity + year, data = df)
```

| Criterion | fepois | fenegbin |
|---|---|---|
| Variance = mean | assumed (equidispersion) | no (overdispersion) |
| Overdispersed counts | robust but maybe inefficient | more efficient |
| Robust to misspecification | yes (PPML consistent for the mean) | less |

PPML with clustered SEs is usually preferred; use fenegbin when the dispersion itself matters or Poisson fails to converge because of overdispersion.

## feNmlm (custom nonlinear predictor)

```r
fit <- feNmlm(y ~ x1 + x2, data = df, NL.fml = ~ a * exp(b * x3), NL.start = list(a = 1, b = 0.5))
```

`family` is one of `"poisson"`, `"negbin"`, `"logit"`, `"gaussian"`; the nonlinearity comes from `NL.fml`, not a user-supplied likelihood. Prefer the specialised functions for standard models.

## Model selection

```
Continuous → feols
Count / non-negative → fepois (overdispersed: fenegbin; gravity: fepois PPML)
Binary → LPM feols(..., vcov = "hetero") (fast, easy, but can predict outside 0-1)
       → logit feglm(family = binomial) / probit (proper bounds, incidental parameters with short panels)
Ordinal / multinomial → not in fixest: MASS::polr(), nnet::multinom() (no FE)
Custom nonlinear → feNmlm
```

| Function | Model | FE | IV |
|---|---|---|---|
| `feols()` | linear | yes | yes |
| `fepois()` | Poisson | yes | no |
| `feglm()` | GLM | yes | no |
| `fenegbin()` | negative binomial | yes | no |
| `feNmlm()` | nonlinear | yes | no |

## etable (regression tables)

```r
fit1 <- feols(log(Euros) ~ log(dist_km), data = trade)
fit2 <- feols(log(Euros) ~ log(dist_km) | Origin, data = trade)
fit3 <- feols(log(Euros) ~ log(dist_km) | Origin + Destination, data = trade)
etable(fit1, fit2, fit3)                     # console
etable(fit1, fit2, tex = TRUE)               # LaTeX
etable(fit1, fit2, tex = TRUE, file = "regression_table.tex")
et_df <- etable(fit1, fit2)                  # data frame (class etable_df)

etable(fit1, fit2, fit3,
       keep = "log", drop = "Intercept", order = c("dist", "Intercept"),
       digits = 3, digits.stats = 3,
       signif.code = c("***" = 0.001, "**" = 0.01, "*" = 0.05),
       dict = c(log_dist_km = "Log Distance", Origin = "Origin FE", Destination = "Dest FE"),
       se.below = TRUE, coefstat = "se",       # or "tstat", "confint"
       headers = c("(1)", "(2)", "(3)"), caption = "Gravity Model Estimates",
       fitstat = ~r2 + r2.within + n,          # also r2.adj, f, rmse, aic, bic
       fixef.group = list("Geographic FE" = "Origin|Destination"))

etable(fit_ols, fit_pois, fit_logit, headers = c("OLS", "Poisson", "Logit"))   # mixed model types
```

FE indicator rows are added automatically (rename with `dict`). There is no `type = "markdown"`; `markdown = TRUE` only works in knitr documents. For a markdown table, print the data frame or use the `modelsummary` package. LaTeX styling: `style.tex = style.tex(depvar.title = "Dep. Var.:", fixef.title = "Fixed Effects:", fixef.suffix = " FE", yesNo = c("Yes", "No"))`, plus `notes`, `label`, `float`, `placement`.

## coefplot and iplot

```r
coefplot(fit1)
coefplot(list(fit1, fit2, fit3), keep = "log", main = "Model Comparison")
legend("topright", col = 1:3, pch = 20, lwd = 1, legend = c("No FE", "Origin FE", "Two-Way FE"))
coefplot(fit1, keep = "log", drop = "Intercept", main = "Coefficient Estimates", xlab = "Estimate",
         horiz = TRUE, ci_level = 0.95, col = "steelblue", pch = 20)
iplot(fit)    # models with i() or sunab() terms; see iv-did.md
png("coef_plot.png", width = 10, height = 6, units = "in", res = 300); coefplot(fit1); dev.off()
```

## fixef and predictions

```r
fe <- fixef(fit); fe$entity; fe$year; summary(fe); plot(fe)
year_df <- data.frame(year = as.integer(names(fe$year)), fe_year = as.numeric(fe$year))
yhat <- predict(fit)                          # full prediction including FE
fe_contrib <- predict(fit, fixef = TRUE)      # per-observation FE values (a data frame), NOT Xb without FE
xb <- yhat - rowSums(fe_contrib)              # linear predictor without FE
```

## R fixest vs pyfixest

| Task | R fixest | pyfixest |
|---|---|---|
| OLS + FE | `feols(y ~ x \| fe, data)` | `pf.feols("y ~ x \| fe", data)` |
| Cluster | `vcov = ~g`; two-way `~g1 + g2` | `vcov={"CRV1": "g"}`; `{"CRV1": "g1+g2"}` |
| Poisson | `fepois(...)` | `pf.fepois(...)` |
| GLM + FE | `feglm(..., family)` (logit, probit, Gamma, ...) | `pf.feglm(..., family="logit")` (logit/probit/gaussian) |
| IV | `feols(y ~ 1 \| fe \| x ~ z, data)` | `pf.feols("y ~ 1 \| fe \| x ~ z", data)` |
| Sun-Abraham | `sunab()` in formula | `pf.event_study(estimator="saturated")` |
| Tables | `etable(fit1, fit2)` | `pf.etable([fit1, fit2])` |
| Multiple outcomes | `c(y1, y2) ~ x` | `"y1 + y2 ~ x"` |
| Switch SE | `summary(fit, vcov = ...)` | `fit.vcov(...)` |
| Conley spatial | `conley()` | not supported |
| CRV3 jackknife | not built in | `{"CRV3": "g"}` |
| Negative binomial | `fenegbin()` | not available |
| Wild bootstrap | `fwildclusterboot` | `wildboottest` |
| Default SE | IID | IID |

Formulas are unquoted in R and strings in Python.

## Matching Stata

- `xtreg, fe vce(cluster state)`: `feols(y ~ x1 | fe, data = df, vcov = ~state)` with the default `ssc()` already matches.
- `reghdfe` two-way clustering: `vcov = ~state + year` with default `ssc()` (G.df = "min", t.df = "min").
- `lfe` two-way SEs: `ssc = ssc(G.df = "conventional")`.
- plm clustered SEs: `ssc(K.fixef = "none", G.adj = FALSE)`.
- With IID SEs, fixest and Stata match to high precision; remaining differences come from small-sample corrections (check `print(ssc())`).
