# Test selection and assumption checking

Choose a model for the question (the estimand), the sampling unit and the dependence structure. A Shapiro-Wilk or Levene p-value is not an automatic switch between tests. The routes below are candidates whose assumptions must match the study.

## Decision tree

### Comparing groups

**Two independent groups**
- Mean difference: Welch's t-test; pooled Student's t only with justified equal variances.
- Rank or distribution difference: Mann-Whitney U; reading it as a median difference needs similar distribution shapes.
- Binary outcome: chi-square, or Fisher's exact test if expected counts < 5.
- Ordinal outcome (ranked categories, e.g. Likert): Mann-Whitney U.

**Two paired groups**
- Mean difference: paired t-test on the within-pair differences (check the differences, not each group).
- Wilcoxon signed-rank if the differences are meaningful and roughly symmetric; otherwise a sign test.
- Binary outcome: McNemar's test.

**Three or more independent groups**
- Normal, equal variances: one-way ANOVA. Unequal variances: Welch's ANOVA.
- Ranks: Kruskal-Wallis H. Categorical outcome: chi-square.

**Three or more paired / repeated groups**
- Repeated-measures ANOVA with a sphericity correction (Greenhouse-Geisser), or a mixed model.
- Friedman test for complete blocks of ranks. Binary outcome: Cochran's Q.

**Several factors**: two-way (factorial) ANOVA; with a covariate, ANCOVA; with both within- and between-subject factors, mixed ANOVA.

### Relationships

- Two numeric variables: Pearson r (linear) or Spearman rho / Kendall tau (monotone, ranks).
- Numeric outcome: simple or multiple linear regression; curved relationships with polynomial terms.
- Binary outcome: logistic regression (Firth or exact methods for rare events).
- Counts: Poisson regression; negative binomial if overdispersed (variance much larger than the mean). Many zeros alone do not justify a zero-inflated model.
- Time until an event: Kaplan-Meier curves with a log-rank test; Cox regression with covariates.

### Agreement and reliability

- Two raters, categories: Cohen's kappa; more raters: Fleiss' kappa or Krippendorff's alpha.
- Numeric ratings or test-retest: intraclass correlation (ICC); state which ICC model. Pearson r alone does not measure agreement.
- Internal consistency of a questionnaire: Cronbach's alpha.
- Two measurement methods: Bland-Altman analysis.

### Categorical tables

- 2 x 2: chi-square or Fisher's exact. Larger: chi-square when expected counts are adequate.
- Ordered categories: Cochran-Armitage trend test. Paired categories: McNemar (2 x 2) or McNemar-Bowker.

### Design considerations

- Randomized experiments: standard tests. Observational studies: think about confounding (regression, matching).
- Clustered or nested data (pupils in classes, plants in trays): mixed models or GEE, or analyse one summary per cluster.
- Time series: time-series methods.
- Small samples: assumptions matter more; consider exact or permutation tests. Large samples: tiny effects become "significant", so focus on effect sizes.
- Missing data: complete-case analysis, multiple imputation or maximum likelihood; understand why data are missing (MCAR: completely at random; MAR: at random given observed variables; MNAR: not at random).

## Assumption-checking procedure

Use visual checks first and formal tests second. Document every check and every action taken.

**1. Independence (most serious if violated).** Check the design: one value per independent unit? Repeated measurements, pupils in the same class, readings over time? If violated: mixed models, GEE, time-series methods, or average to one value per unit. No test certifies independence.

**2. Normality** (of the right thing: each group for independent t-tests and ANOVA, the differences for paired t-tests, the residuals for regression).
- Visual: Q-Q plot (points should lie near the diagonal), histogram, look for strong skew, outliers, two peaks.
- Formal: Shapiro-Wilk (needs at least 3 values; above 5000 values its p-value is unreliable, so give no yes/no verdict). Lilliefors or Anderson-Darling are alternatives; a plain Kolmogorov-Smirnov test is invalid when the mean and SD come from the data.
- Read "not rejected", never "normal": small samples have little power to detect departures, large samples flag trivial ones.
- If clearly violated: consider a transformation (log, square root), a robust method, bootstrapping, or a rank test (which changes the question). Decide based on the design and estimand, ideally in advance.

**3. Equal variances** (only for pooled t-tests and classic ANOVA).
- Visual: box plots by group; for regression, residuals against fitted values (look for a funnel shape).
- Formal: Levene's test (median-centred version = Brown-Forsythe); Breusch-Pagan for regression. Bartlett's test is too sensitive to non-normality.
- No variance-ratio cut-off certifies validity. Prefer Welch's t-test or Welch's ANOVA by default; for regression, robust (HC3) standard errors, weighted least squares, or a transformation. HC3 does not fix clustering or confounding.

**4. Repeated measures: sphericity.** Apply a Greenhouse-Geisser correction (planned in advance) or use a mixed model.

**5. Linear regression** also needs:
- a correct mean model (check scatter plots of Y against each X and residuals against fitted values for curves);
- independent residuals (Durbin-Watson only if the row order is meaningful, e.g. time; no universal cut-off);
- full-rank design; multicollinearity via VIF (variance inflation factor): above 5 moderate, above 10 severe. Collinearity reduces precision but is not bias; do not drop confounders just to lower VIF;
- residual normality matters mainly for small-sample exact inference.

**6. Logistic regression**: independence; linear relationship between log-odds and numeric predictors (Box-Tidwell check); no perfect collinearity; enough events and non-events (check for separation and convergence; no fixed events-per-variable rule guarantees validity); check influential points (Cook's distance) and calibration (predicted versus observed rates) rather than relying on the Hosmer-Lemeshow test.

**7. Outliers**
- Box plot or IQR rule: below Q1 - 1.5 x IQR or above Q3 + 1.5 x IQR.
- z-score rule: |z| > 3. Modified z-score with the median absolute deviation is more robust.
- Regression: high leverage, Cook's distance > 4/n, studentized residuals beyond +/-3.
- Action: check for data-entry errors; keep valid observations; report a sensitivity analysis with and without; use robust methods if outliers are real.

## Doing simple checks by hand

When no code tool is available and the dataset is small:
- **Descriptives**: compute n, mean, SD (sample SD with n - 1), median and quartiles step by step.
- **Outliers**: compute Q1, Q3 and IQR, then the fences, and list any values beyond them.
- **Shape**: draw a text histogram or dot plot in a code block, e.g.

```
Group A  | 10-14 ##
         | 15-19 #####
         | 20-24 ###
```

- **Variance comparison**: report each group's SD and the ratio of largest to smallest variance as a description, not a test.
- Shapiro-Wilk, Levene and regression diagnostics need software; give the Colab code and interpret the pasted output.

## Reporting assumption checks

State which assumptions were checked, the methods (visual and formal), the results (statistics and p-values), the assessment (no detected departure is not proof) and the actions taken. Example (illustrative numbers):

> Normality was assessed with Shapiro-Wilk tests and Q-Q plots; no departure was detected for Group A (W = 0.97, p = .18) or Group B (W = 0.96, p = .12). Levene's test did not detect unequal variances (F(1, 58) = 1.23, p = .27). Non-rejection does not prove these assumptions; the planned Welch test was retained.
