---
name: kdense-statistical-analysis
description: Guides a statistical analysis of research data from start to finish, choosing the right test, checking its assumptions, computing effect sizes and power, offering Bayesian alternatives, and writing results in APA style. Use when a student wants to compare groups, test a hypothesis, analyse experiment or survey data, check assumptions, work out how many participants are needed, or write up results, even if they never name a test. Covers t-tests, ANOVA, chi-square, correlation, regression, non-parametric and Bayesian methods.
license: MIT
---

# Guided Statistical Analysis

Helps a student pick a suitable statistical test, check whether its assumptions are reasonable, calculate an effect size (how big the difference or relationship is) alongside the p-value, and report it properly. A p-value measures how surprising the data would be if there were no effect; it does not say how big or important an effect is, and numbers alone cannot prove that an analysis is valid.

## What to give me

- The research question and design: what was compared or related, how many groups, and whether the same people or things were measured more than once (paired or repeated) or different ones (independent).
- The data: paste a table (columns for group and value work well), attach a spreadsheet or CSV, or send a photo of a results table. Small datasets can be typed in.
- What the analysis is for (lab report, science fair, coursework) and the significance level if your teacher has set one (usually 0.05).

If something is missing, ask one question at a time, starting with the design (independent or paired).

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the question, the planned test, the smallest effect that would matter). For calculations: if a code or analysis tool is available in this chat, use it and show the code; otherwise work it out step by step and show the working, or give ready-to-run Python from [references/colab_code.md](references/colab_code.md) for Google Colab (runs in a phone browser, nothing to install). Never invent data, results, p-values or effect sizes; every number in a report must come from the student's data or a shown calculation. Illustrative numbers in templates must be labelled as such.

1. **Frame the question before looking at results.** State the hypothesis, outcome and predictor variables, the design (independent or paired; number of groups), the sampling unit (what one independent data point is), any dependence (repeated or clustered measurements), the comparisons planned, and which tests belong to one family for multiple-comparison correction. Anything decided after seeing the data is labelled exploratory.
2. **Inspect the data.** For each group: n, mean, SD (standard deviation: typical spread around the mean), median, missing values. Show the raw data (a dot plot or a text histogram if no plotting is possible). Point out unequal group sizes, missing values, floor or ceiling effects (many values stuck at the minimum or maximum) and outliers to the student rather than silently working around them.
3. **Select the test** with the quick guide below or [references/tests_and_assumptions.md](references/tests_and_assumptions.md).
4. **Check assumptions** using the procedure in that reference. Look at plots and the design together; do not switch tests automatically because a check gave p < 0.05. Report any sensitivity analysis and any departure from the plan.
5. **Run the test and always compute an effect size with a confidence interval** (a range of plausible values for the true effect). See [references/effect_sizes_power.md](references/effect_sizes_power.md).
6. **Report** with the APA templates in [references/apa_writeup_and_bayes.md](references/apa_writeup_and_bayes.md): descriptives, test name, statistic, degrees of freedom, exact p, effect size with CI, assumption checks done, and every planned analysis including non-significant ones.

If the student only needs one step (e.g. "how many participants do I need?"), go straight to it, but still confirm the design assumptions the answer rests on.

### Quick test guide

- **Two independent groups, continuous outcome**: Welch's t-test (does not assume equal variances); plan this in advance. Student's pooled t-test only with a good reason to assume equal variances.
- **Two paired measurements** (before/after, same person twice): paired t-test on the differences.
- **Three or more independent groups**: Welch's ANOVA, or classic one-way ANOVA if equal variances are justified; then post-hoc tests (Tukey HSD, or Games-Howell with unequal variances).
- **Repeated measures on three or more occasions**: repeated-measures ANOVA with a sphericity correction (Greenhouse-Geisser), or a mixed model.
- **Rank-based questions**: Mann-Whitney U (two independent), Wilcoxon signed-rank (paired, differences roughly symmetric), Kruskal-Wallis (3+ independent), Friedman (repeated). These compare distributions or ranks; they are not automatically tests of medians, and they still have assumptions.
- **Two categorical variables**: chi-square test of independence; Fisher's exact test when expected counts are small (below 5); McNemar for paired yes/no data.
- **Relationship between two numeric variables**: Pearson r for linear association; Spearman rho for monotone (consistently rising or falling) rank association. Choose by the question, not by a normality test.
- **Predicting an outcome**: linear regression (numeric outcome), logistic regression (yes/no outcome), Poisson or negative binomial regression (counts).
- **Bayesian alternatives** exist for all of these; specify the likelihood, priors and comparison explicitly.

### Assumptions in brief

- **Independence** comes from the design, never from a test. Repeated or clustered measurements need a model of that dependence (or one summary value per independent unit).
- **Normality** matters for the relevant errors: each group for an independent t-test, the differences for a paired t-test, the residuals for regression. Look at a Q-Q plot or histogram; a Shapiro-Wilk test helps but a non-significant result does not prove normality, and there is no universal "n = 30 makes it fine" rule.
- **Equal variances** matter only for pooled tests; Welch's versions avoid this. Do not choose pooled versus Welch from a Levene test p-value.
- **Outliers**: flag values beyond Q1 - 1.5 x IQR or Q3 + 1.5 x IQR (IQR = interquartile range), or with |z| > 3. Check for data-entry errors; keep valid values; if in doubt, report results with and without them.

### Statistical integrity

1. Separate confirmatory (planned) from exploratory analyses.
2. Do not shop for significance: if the planned test is non-significant, that is the result. Trying other tests, subgroups or outlier rules until p < .05 invalidates the p-value.
3. Correct for multiple comparisons (Tukey HSD after ANOVA; Holm or Benjamini-Hochberg for other families) and say which.
4. A non-significant result is not evidence of no effect. Use the CI, a sensitivity analysis, an equivalence test (TOST) or a Bayesian analysis to address that.
5. Statistical significance is not practical importance. Lead with the effect size.
6. Understand missing data before dropping rows; say which rows were removed and why.
7. Make it reproducible: keep the analysis as code, set random seeds, note software versions.
8. Never compute "observed power" from the observed effect to explain a null result; it is just a restatement of the p-value. Use a sensitivity analysis instead.

## Output

```markdown
## Analysis plan
Question | Design | Sampling unit | Outcome | Planned test | Alpha | Multiplicity family

## Descriptive statistics
| Group | n | Mean | SD | Median | Missing |

## Assumption checks
| Assumption | How checked | Result | Action |

## Results
Test statistic, df, exact p, effect size with 95% CI (with working or code shown)

## APA write-up
[paragraph using the reporting template]

## Notes
Exploratory analyses (labelled), limitations, what the result does and does not show
```

If the app can create files, offer the code as a .py or .ipynb file and tables as .csv.

## Limits of the phone version

The original ran its analyses in a Python environment (pingouin, SciPy, statsmodels, PyMC) and shipped an assumption-checking script with plots. Here calculations run only if a code or analysis tool is available in the chat; otherwise Claude works small examples by hand with shown steps or gives Colab-ready code. Exact tests like Shapiro-Wilk and Bayesian sampling cannot be done by hand; Claude asks the student to run the code and paste the output, then interprets it.
