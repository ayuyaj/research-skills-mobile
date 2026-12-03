---
name: daaf-survey-r
description: Helps analyze complex survey data (surveys with strata, clusters and weights, such as NHANES, ACS PUMS, CPS, BRFSS, MEPS, ECLS-K or DHS) in R with Thomas Lumley's survey package, covering svydesign and svrepdesign set-up, weighted means, totals, proportions, ratios and quantiles, subgroup (domain) estimates with svyby and subset, chi-squared tests, survey-weighted regression (svyglm, svyolr, svycoxph), replicate weights (BRR, Fay, jackknife, bootstrap, ACS/SDR) and lonely-PSU problems. Use when the student works in R and needs correct survey estimates and standard errors, wants R code written or checked, or needs survey output explained. For Python, use the daaf-svy skill.
license: LGPL-3.0
---

# Complex Survey Analysis in R (survey package)

National surveys sample areas, then households, then people, and give everyone a weight. Plain averages and ordinary regressions get the margins of error wrong for such data. This skill helps a student describe the survey design to R's `survey` package, write the analysis, and understand the results.

## What to give me

- **The survey and the question**, e.g. "ACS 2022: median income by state" or "NHANES: is BMI linked to age, by sex?"
- **The design variables** (strata, PSU, weight, or replicate weight columns) from the survey documentation, or the survey name and years so we can look them up. A pasted or photographed documentation page is ideal.
- **Optionally**: a few rows of the data, R code you already have, or output and error messages copied from your R session.

Ask for missing items one at a time, starting with: which survey, which years, which variables?

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (variables, subgroups, model).

1. **Understand the design.** Identify the survey, cycle and documentation. If web search is available in this chat, use it to find the official analysis guidelines; otherwise ask the student to paste them. Use the quick-reference tables in [references/design-and-replication.md](references/design-and-replication.md) only as a starting point and tell the student to confirm names against current documentation. Never guess variable names.
2. **Choose the weight**: the one for the most restrictive data component used (e.g. NHANES exam variables need `wtmec2yr`; mixing interview income with exam BMI still needs the exam weight).
3. **Build the design object**: `svydesign()` for strata/PSU/weights (with `nest = TRUE` when PSU numbers restart in each stratum), `svrepdesign()` for producer replicate weights (e.g. ACS with `type = "ACS"`). Add `fpc` only if a large share (over about 5–10%) of the population was sampled. Set `options(survey.lonely.psu = "adjust")` at the top.
4. **Pick the estimator** from the decision tree below; details in [references/estimation-and-regression.md](references/estimation-and-regression.md).
5. **Write the code** with comments stating intent, reasoning and assumptions for each design choice (why these strata, PSU, weight, variance method and subgroups).
6. **Run the gotcha checklist** below on the plan or code.
7. **Explain how to run it**: Google Colab can run R from a phone or computer browser (change the runtime type to R), and posit.cloud offers a free RStudio in the browser. Install the `survey` package in the first cell with `install.packages("survey")` (and `broom` if used); upload data through the Files panel. The skill was written for survey 4.5 on R 4.5.
8. **Interpret the output** the student pastes back in plain words: estimate, SE, confidence interval, design degrees of freedom, DEFF, test results. Flag unreliable estimates (tiny subgroups, few PSUs, very wide intervals).

If a code or analysis tool is available in this chat, it may be used for small checks (data shapes, arithmetic such as effective sample size), but full analyses should run in the student's R session. Never invent estimates, standard errors or variable names; if code has not been run, say so.

### Key ideas (explain the first time they come up)

- **Weight**: how many people in the population each respondent represents.
- **Stratum**: a group sampled separately (usually makes estimates more precise). **PSU (primary sampling unit)**: the cluster picked first, such as a county (usually makes estimates less precise).
- **Standard error (SE)** and **confidence interval (CI)**: how uncertain an estimate is, and a range likely to contain the true value.
- **Design degrees of freedom**: number of PSUs minus number of strata (`degf(des)`), often far smaller than the number of people.
- **Design effect (DEFF)**: variance under the real design ÷ variance under simple random sampling; effective sample size = n ÷ DEFF.
- **Replicate weights**: extra weight columns; the spread of the estimate across them gives the SE.
- **Domain**: a subgroup analysed using the whole design (via `svyby()` or `subset()` on the design).

### Decision tree

```
What task?
+-- Set up the design (Taylor, FPC, nest, federal surveys)  --> design-and-replication.md
+-- Replicate weights (BRR, Fay, JK1, JKn, bootstrap, ACS/SDR) --> design-and-replication.md
+-- Descriptive statistics
|   +-- mean / total: svymean, svytotal
|   +-- proportion: svymean(~factor(x)) or svyciprop
|   +-- ratio: svyratio;  median/quantiles: svyquantile
|   +-- by subgroup: svyby (all groups) or subset(des, ...) (one group)
|   +-- difference between groups: svyby + svycontrast
|   +-- cross-tab + test: svytable, svychisq
+-- Regression
|   +-- continuous Y: svyglm(family = gaussian())
|   +-- binary Y: svyglm(family = quasibinomial())
|   +-- count Y: svyglm(family = quasipoisson())
|   +-- positive skewed Y: svyglm(family = Gamma(link = "log"))
|   +-- ordered categories: svyolr()
|   +-- survival time: svycoxph()
|   +-- negative binomial / multinomial: no design-based version; quasipoisson as an approximation
+-- Something isn't working --> gotcha checklist below
```

### Core workflow

```r
library(survey)
options(survey.lonely.psu = "adjust")   # REASONING: safe default for single-PSU strata

data <- read.csv("nhanes_demo.csv")      # uploaded file

# INTENT: NHANES complex multi-stage design
# REASONING: sdmvstra = pseudo-strata, sdmvpsu = pseudo-PSU, wtmec2yr = exam weight
# ASSUMES: analysis variables come from the exam
des <- svydesign(ids = ~sdmvpsu, strata = ~sdmvstra, weights = ~wtmec2yr,
                 data = data, nest = TRUE)

mn <- svymean(~bmxbmi, design = des, na.rm = TRUE)
mn; confint(mn, df = degf(des))                      # t-based CI on design df
svyby(~bmxbmi, ~riagendr, design = des, svymean, na.rm = TRUE)

fit <- svyglm(bmxbmi ~ ridageyr + factor(riagendr), design = subset(des, ridageyr >= 20))
summary(fit)
cat("Design df:", degf(des), "\n"); stopifnot(nrow(data) > 0)
```

### Core operations

| Operation | Code |
|---|---|
| Design (Taylor) | `svydesign(ids = ~psu, strata = ~strat, weights = ~wt, data = df, nest = TRUE)` |
| Design (replicate) | `svrepdesign(weights = ~wt, repweights = "wt[0-9]+", type = "BRR", data = df)` |
| Mean / total | `svymean(~v, des, na.rm = TRUE)`, `svytotal(~v, des, na.rm = TRUE)` |
| Proportion | `svymean(~factor(v), des, na.rm = TRUE)`; `svyciprop(~I(v == 1), des, method = "logit")` |
| Ratio | `svyratio(~num, ~denom, des)` |
| Quantile | `svyquantile(~v, des, quantiles = 0.5, ci = TRUE, na.rm = TRUE)` |
| Domains | `svyby(~v, ~group, des, svymean, na.rm = TRUE)` |
| One subgroup | `subset(des, age >= 18)` |
| Group difference | `svycontrast(svyby(...), list(diff = c(-1, 1)))` |
| Chi-squared test | `svychisq(~a + b, des)` (Rao-Scott F by default) |
| Regression | `svyglm(y ~ x1 + factor(x2), design = des, family = quasibinomial())` |
| Ordinal / Cox | `svyolr(ordered(y) ~ x, des)`, `svycoxph(Surv(time, event) ~ x, des)` |
| CIs | `confint(est)` (Normal) or `confint(est, df = degf(des))` (t) |
| Tidy output | `broom::tidy(fit, conf.int = TRUE)` |
| Taylor → replicate | `as.svrepdesign(des, type = "JKn")` |
| Calibrate | `postStratify()`, `rake()`, `calibrate()` |

Formula syntax: `~income` (one variable), `~income + age` (several), `~factor(education)` (proportions), `y ~ x1 * factor(x2)` (interaction), `I(x^2)` (protected arithmetic).

### Gotcha checklist (check every plan and script)

- [ ] **`lm(weights = )` is not survey analysis.** Point estimates match, but SEs, p-values and CIs are wrong (usually too small) because it ignores strata and clusters. Use `svyglm()`. WLS is only right when weights fix unequal variance in non-survey data.
- [ ] **Never filter raw data for a subgroup** (`dplyr::filter`, `df[df$x == ..., ]`) and then build a design. Use `svyby()` or `subset()` on the design object. Filtering drops PSUs, gives wrong SEs and creates lonely PSUs. Exception: dropping a completely separate population sampled with its own design (rare).
- [ ] **No dplyr verbs on design objects.** Add variables with `des$variables$age_sq <- des$variables$age^2`, or create them before `svydesign()`.
- [ ] **`nest = TRUE`** when PSU numbers repeat across strata (NHANES, BRFSS, MEPS).
- [ ] **Lonely PSUs**: error "Stratum (...) has only one PSU at stage 1" → `options(survey.lonely.psu = "adjust")` before building the design. Options: `"adjust"` (centre at the grand mean; safest general choice), `"remove"` and `"certainty"` (stratum adds zero variance; smallest SEs; certainty only for true certainty selections), `"average"`. On a toy design SEs ordered remove = certainty < adjust < average. Report the choice.
- [ ] **Degrees of freedom**: `svyglm()` uses t on `degf(des)` − (p − 1) automatically, and `svyciprop()` defaults to `df = degf(design)`; but `confint()` on `svymean`, `svytotal` and `svyby` results is Normal unless you pass `df = degf(des)`. With fewer than about 30 df, use t-based intervals and be cautious near p = 0.05. Subset designs count only PSUs and strata containing domain members.
- [ ] **Right weight** for the most restrictive data component.
- [ ] **`na.rm = TRUE`** in estimation functions (otherwise one NA makes the result NA). Report the missing share; above about 10% or non-random, state it as a limitation.
- [ ] **Quasi-families** for binary and count outcomes (`quasibinomial()`, `quasipoisson()`); same estimates and SEs as `binomial()`/`poisson()` in svyglm without the "non-integer successes/counts" warnings. Gaussian needs no quasi version.
- [ ] **Proportions**: wrap in `factor()`; never take the mean of a multi-category code.
- [ ] **Ratios**: `svyratio()`, not the mean of a pre-computed ratio column.
- [ ] **Calibration**: public-use weights are usually already calibrated; only calibrate raw weights or when documentation says so; calibration variables must have no NAs.
- [ ] **Combining cycles**: divide weights by the number of cycles; only cycles with the same design.
- [ ] **No unweighted summaries** (`mean(df$x)`, `table(df$x)`) reported as population figures.
- [ ] **emmeans may not be available**: use `predict(fit, newdata, se.fit = TRUE)` and `svycontrast()` for predicted means and pairwise comparisons.

### Boundaries

The survey package covers design-based description and regression, Taylor and replicate variance, domains, calibration, `svyolr` and `svycoxph`, and works with `broom::tidy()`. It does not do fixed-effects or panel models, difference-in-differences, machine learning, or sample-size design.

### Reporting and citation

State the design (strata, PSU, weight), variance method, lonely-PSU option, design df, and missing-data handling; report estimates with SEs and CIs; give odds ratios, incidence rate ratios or hazard ratios for exponentiated models; report DEFF where useful. When the package is the main tool, cite: Lumley, T. (2004). Analysis of complex survey samples. *Journal of Statistical Software*, 9(8), 1–19; and Lumley, T. survey: Analysis of Complex Survey Samples, R package (give the version used, from `packageVersion("survey")`).

## Output

- **Plan**: a short table — survey and cycle, design call, weight and why, variance method, lonely-PSU option, estimates or models, subgroups — then open questions.
- **Code**: fenced R blocks ready to paste, with INTENT / REASONING / ASSUMES comments on design choices and a final validation block (rows above zero, design df printed, no NA coefficients).
- **Interpretation of pasted output**:

```markdown
## Results in plain words
| Quantity | Estimate | 95% CI | SE | Design df | Reliable? |
|---|---|---|---|---|---|
[one sentence per row: what it means for the population]
## Checks
[weight, design, nest, lonely PSU, missing data, small subgroups]
## Next step
[one concrete suggestion]
```

- **Code review**: the gotcha checklist with each item ✅ / ❌ / not applicable, then corrected code.

## Limits of the phone version

The original skill runs inside a data-analysis framework that writes R scripts to files, executes them, and logs their output. On the phone, Claude does not run R: it plans, writes code for Google Colab's R runtime, posit.cloud or a school computer, reviews code, and interprets the output the student pastes back.
