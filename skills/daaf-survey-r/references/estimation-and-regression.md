# Estimation, domains and regression (survey 4.5)

## Means, totals, components

```r
mn <- svymean(~income, design = des, na.rm = TRUE)
mn; coef(mn); SE(mn); vcov(mn)
confint(mn)                       # Normal (df = Inf)
confint(mn, df = degf(des))       # t on design df (wider; matters with few PSUs)
confint(mn, level = 0.99)
svymean(~income + age + bmi, design = des, na.rm = TRUE)    # several at once
tot <- svytotal(~enrollment, design = des, na.rm = TRUE)
```

Totals = population sums; means = per-person averages; proportions = shares.

## Proportions

No `svyprop()`: use `svymean()` on a factor, one row per level.

```r
svymean(~factor(employed), design = des, na.rm = TRUE)
svymean(~factor(education_level), design = des, na.rm = TRUE)
svyciprop(~I(employed == 1), design = des, method = "logit")
# methods: "logit", "likelihood", "asin", "beta", "mean", "xlogit", "wilson"
```

The default Wald CI is fine for proportions between 0.1 and 0.9; use `svyciprop()` near 0 or 1. A 0/1 numeric variable's mean is the proportion but unlabelled; multi-category codes must be `factor()`.

## Ratios

```r
rat <- svyratio(numerator = ~total_expenditure, denominator = ~household_size, design = des, na.rm = TRUE)
confint(rat)
svyby(~expenditure, ~region, design = des, svyratio, denominator = ~hh_size, na.rm = TRUE)   # by domain
```

Never compute `expenditure / hh_size` as a column and average it: wrong SEs (ignores the numerator–denominator covariance).

## Quantiles

```r
svyquantile(~income, design = des, quantiles = 0.5, ci = TRUE, na.rm = TRUE)
svyquantile(~income, design = des, quantiles = c(0.10, 0.25, 0.50, 0.75, 0.90), na.rm = TRUE)
svyby(~income, ~gender, design = des, svyquantile, quantiles = 0.5, ci = TRUE, na.rm = TRUE)
```

Quantile SEs are larger than mean SEs; replicate designs handle them more straightforwardly.

## Domains

```r
svyby(formula, by, design, FUN, ...)     # FUN = svymean, svytotal, svyratio, svyquantile ...
svyby(~income, ~gender, design = des, svymean, na.rm = TRUE)
svyby(~income + age + bmi, ~gender, design = des, svymean, na.rm = TRUE)
svyby(~income, ~gender + education, design = des, svymean, na.rm = TRUE)   # cross-classified
svyby(~factor(employed), ~gender, design = des, svymean, na.rm = TRUE)     # proportions by group
confint(svyby(...))
des_adult <- subset(des, age >= 18)                                        # one subgroup
```

| Task | Use |
|---|---|
| Same statistic for every level of a variable | `svyby()` |
| Restrict to one subgroup | `subset()` |
| Regression in a subgroup | `subset()` then `svyglm()` |
| Compare groups | `svyby()` + `svycontrast()` |

Why not filter: in a design with 3 strata of 2 PSUs, if one PSU in stratum C has no males, filtering to males leaves stratum C with one PSU (lonely PSU, undefined variance). `subset()` keeps the original PSU count.

Explicit interaction groups:

```r
des$variables$group <- interaction(des$variables$gender, des$variables$education, drop = TRUE)
svyby(~income, ~group, design = des, svymean, na.rm = TRUE)
```

## Contrasts (svycontrast)

Delta-method SEs for linear and non-linear combinations.

```r
by_gender <- svyby(~income, ~gender, design = des, svymean, na.rm = TRUE)
# rows follow level order (Female, Male for alphabetical levels); c(-1, 1) = second minus first
diff <- svycontrast(by_gender, list(male_minus_female = c(-1, 1)))
coef(diff); SE(diff); confint(diff)

by_edu <- svyby(~income, ~education, design = des, svymean, na.rm = TRUE)   # levels HS, BA, MA
svycontrast(by_edu, list(ba_vs_hs = c(-1, 1, 0), ma_vs_hs = c(-1, 0, 1), ma_vs_ba = c(0, -1, 1)))

svycontrast(by_gender, quote(Female / Male))   # ratio of means
```

Always print the `svyby` result first to check the row order before writing contrast weights.

## Design effects

```r
mn <- svymean(~income, design = des, na.rm = TRUE, deff = TRUE)
deff(mn)
n_eff <- nrow(des$variables) / deff(mn)
```

DEFF 1 = as efficient as simple random sampling; above 1 common with clustering (1.5–5 typical for household surveys); below 1 possible with stratification.

## Tables and tests

```r
svytable(~gender + education, design = des)              # estimated population counts
svymean(~interaction(gender, education), design = des)   # cell proportions
svychisq(~gender + education, design = des)                       # Rao-Scott F (default)
svychisq(~gender + education, design = des, statistic = "Chisq")  # first-order Rao-Scott adjusted X^2
# also statistic = "Wald", "adjWald"
```

## Results as a table

```r
mn <- svymean(~income + age, design = des, na.rm = TRUE)
data.frame(variable = names(coef(mn)), estimate = coef(mn), se = SE(mn),
           ci_low = confint(mn)[, 1], ci_high = confint(mn)[, 2])
```

`svyby()` results are already data frames. `broom::tidy()` is reliable for `svyglm` fits, less so for `svymean` objects.

## svyglm()

```r
fit <- svyglm(y ~ x1 + x2 + factor(x3), design = des, family = gaussian())
summary(fit)
```

| Family | Outcome | Code |
|---|---|---|
| Gaussian | continuous | `gaussian()` |
| Quasi-binomial | binary | `quasibinomial()` |
| Quasi-Poisson | count | `quasipoisson()` |
| Gamma | positive, right-skewed | `Gamma(link = "log")` |
| Inverse Gaussian | positive continuous | `inverse.gaussian()` |

Not available as design-based models: negative binomial (use `quasipoisson()`; `MASS::glm.nb()` ignores the design), multinomial logit (`nnet::multinom()` ignores the design).

```r
fit <- svyglm(y ~ x1 * factor(group), design = des)                      # main effects + interaction
fit <- svyglm(y ~ x1 + factor(group) + x1:factor(group), design = des)   # same, explicit
fit <- svyglm(y ~ x1 + I(x1^2), design = des)                            # polynomial
```

Interpretation: linear coefficients = change in Y per unit of X, holding others constant; SEs and p-values reflect the design; df are design-based.

### Logistic and Poisson

```r
# INTENT: probability of obesity by demographics; ASSUMES: outcome coded 0/1
fit <- svyglm(obese_flag ~ ridageyr + indfmpir + factor(riagendr) + factor(ridreth1),
              design = des, family = quasibinomial())
cbind(OR = exp(coef(fit)), exp(confint(fit)))           # odds ratios
broom::tidy(fit, conf.int = TRUE, exponentiate = TRUE)

fit <- svyglm(doctor_visits ~ ridageyr + factor(health_status) + factor(insurance),
              design = des, family = quasipoisson())
exp(coef(fit)); exp(confint(fit))                       # incidence rate ratios
```

Quasi-Poisson absorbs moderate overdispersion through its scale parameter, and the design-based SEs add robustness.

### Ordinal and survival models

```r
data$health_ordered <- ordered(data$health_status, levels = c("Poor", "Fair", "Good", "Excellent"))
# (rebuild the design after changing data, or add the column via des$variables)
fit <- svyolr(health_ordered ~ age + income + factor(gender), design = des)
summary(fit)   # log-odds of a higher category; one slope for all cut points (proportional odds); intercepts = cut points

library(survival)
fit <- svycoxph(Surv(time, event) ~ age + treatment + factor(stage), design = des)
exp(coef(fit))  # hazard ratios: >1 higher hazard (worse survival), <1 lower
```

### Extracting results and predictions

```r
s <- summary(fit); s$coefficients           # estimate, SE, t, p
coef(fit); confint(fit); vcov(fit)
broom::tidy(fit, conf.int = TRUE)           # term, estimate, std.error, statistic, p.value, conf.low, conf.high
broom::glance(fit)                          # null.deviance, df.null, AIC, BIC, deviance, df.residual, nobs
broom::augment(fit)
predict(fit, newdata = data.frame(age = c(25, 45, 65), gender = c(1, 1, 2)), se.fit = TRUE)
predict(fit_logit, type = "response")       # probabilities; type = "link" for log-odds
```

### Model comparison

```r
fit1 <- svyglm(income ~ age + factor(gender), design = des)
fit2 <- update(fit1, . ~ . + factor(education))
fit3 <- update(fit2, . ~ . + age:factor(gender))
regTermTest(fit2, ~factor(education))       # design-based Wald test for a group of terms (primary tool)
anova(fit1, fit2)
```

AIC/BIC from survey GLMs are quasi-likelihood based; compare cautiously.

### Predicted means and marginal effects (without emmeans)

```r
fit <- svyglm(income ~ age + factor(education), design = des)
mean_age <- coef(svymean(~age, design = des))
pred_data <- data.frame(age = rep(mean_age, 3), education = factor(c("HS", "BA", "MA")))
p <- predict(fit, newdata = pred_data, se.fit = TRUE)
# Note: p is a svystat object; use coef(p) and SE(p) if p$fit / p$se.fit are not available
data.frame(education = pred_data$education, predicted_mean = coef(p), se = SE(p),
           ci_low = coef(p) - 1.96 * SE(p), ci_high = coef(p) + 1.96 * SE(p))

fit <- svyglm(income ~ factor(education), design = des)   # intercept = HS mean
svycontrast(fit, list(ba_vs_hs = c(0, 1, 0), ma_vs_hs = c(0, 0, 1), ma_vs_ba = c(0, -1, 1)))

fit <- svyglm(y ~ age + income, design = des, family = quasibinomial())
p_hat <- predict(fit, type = "response")
ame_age <- mean(coef(fit)["age"] * p_hat * (1 - p_hat))   # approximate AME (unweighted average, no SE)
```

For AMEs with delta-method SEs, the `marginaleffects` package supports `svyglm`; check that the design is carried through and note any approximation.

## svyglm vs lm(weights=) vs cluster-robust SEs

```r
fit <- svyglm(y ~ x1 + x2, design = des)                              # survey-aware
fit <- lm(y ~ x1 + x2, data = df, weights = wt)                       # WLS: NOT survey-aware
fit_ols <- lm(y ~ x1 + x2, data = df)
lmtest::coeftest(fit_ols, vcov = sandwich::vcovCL(fit_ols, cluster = df$psu))   # clustering only
```

| Aspect | svyglm | lm(weights=) | vcovCL |
|---|---|---|---|
| Weights in estimates | Yes | Yes | No |
| Stratification in SE | Yes | No | No |
| Clustering in SE | Yes | No | Yes |
| Unequal selection in SE | Yes | No | No |
| Degrees of freedom | design-based (PSUs − strata − (p − 1)) | n − p | large-sample |
| Correct for surveys | **Yes** | **No** | **No** |

## Complete regression example

```r
library(survey); library(broom)
options(survey.lonely.psu = "adjust")
data <- read.csv("nhanes_demo_exam.csv")
cat("Loaded", nrow(data), "rows,", ncol(data), "columns\n")

# INTENT: NHANES complex design; REASONING: masked design vars + exam weight
# ASSUMES: analysis restricted to examined participants aged 20+
des <- svydesign(ids = ~sdmvpsu, strata = ~sdmvstra, weights = ~wtmec2yr, data = data, nest = TRUE)
des_adult <- subset(des, ridageyr >= 20)

fit <- svyglm(bmxbmi ~ ridageyr + I(ridageyr^2) + indfmpir + factor(riagendr) + factor(ridreth1),
              design = des_adult, family = gaussian())
print(summary(fit))
print(tidy(fit, conf.int = TRUE))
cat("Design df:", degf(des_adult), "\n")
stopifnot(nrow(data) > 0, all(!is.na(coef(fit))))
```
