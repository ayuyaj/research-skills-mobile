# APA write-up and Bayesian analysis

## Every write-up needs

1. Descriptive statistics: M, SD, n for every group or variable.
2. Test name, statistic, degrees of freedom, exact p (p = .034, not p < .05; write p < .001 only below .001; never p = .000).
3. Effect sizes with confidence intervals.
4. Assumption checks: which, results, and actions taken.
5. All planned analyses, including non-significant ones.
6. One- or two-tailed, alpha level, multiple-comparison correction, missing-data handling, outlier treatment, software and version.

Italicize statistical symbols (*M*, *SD*, *t*, *F*, *p*, *r*). Use "support" or "consistent with", not "prove" or "confirm". Do not call .05 < p < .10 "marginally significant".

## Templates (numbers are illustrative only; replace every number with the real result)

**Independent t-test**
> Group A (n = 48, M = 75.2, SD = 8.5) scored higher than Group B (n = 52, M = 68.3, SD = 9.2), Welch's t(98.0) = 3.90, p < .001, d = 0.78, 95% CI [0.37, 1.19], two-tailed. Shapiro-Wilk tests and Q-Q plots did not indicate departures from normality; non-rejection does not prove normality.

**One-way ANOVA**
> A one-way ANOVA showed a significant effect of condition on test scores, F(2, 147) = 8.45, p < .001, partial eta-squared = .10. Tukey's HSD indicated that Condition A (M = 78.2, SD = 7.3) scored higher than Condition B (M = 71.5, SD = 8.1), p = .002, and Condition C (M = 70.1, SD = 7.9), p < .001. B and C did not differ significantly (p = .52).

**Correlation**
> There was a moderate positive correlation between study time and exam score, r(148) = .42, p < .001, 95% CI [.28, .54].

**Multiple regression**
> Multiple linear regression predicted exam scores from study hours, prior grade and attendance, F(3, 146) = 45.2, p < .001, R-squared = .48, adjusted R-squared = .47. Study hours (B = 1.80, SE = 0.31, beta = .35, t = 5.78, p < .001, 95% CI [1.18, 2.42]) and prior grade (B = 8.52, SE = 1.95, beta = .28, p < .001) were significant predictors; attendance was not (B = 0.15, SE = 0.12, p = .21, 95% CI [-0.09, 0.39]). All VIF < 1.5.

**Chi-square**
> Preference was associated with year group, chi-square(2, N = 120) = 7.84, p = .020, Cramer's V = .26.

**Rank tests**: give medians and IQRs, the U, W or H statistic, and a rank-based effect size (rank-biserial correlation or epsilon-squared).

**Bayesian**
> A Bayesian model with Normal(0, 10) priors on the group means (in score points) gave a posterior mean difference of 6.8 points, 95% credible interval [3.2, 10.4]; the posterior probability that Group A's mean exceeded Group B's was .998. All R-hat values were at most 1.01 and bulk and tail ESS exceeded 1000.

## Null results

Do not say "there was no effect", "X and Y are unrelated" or "the groups are equivalent". Say "the difference was not statistically significant" or "we did not find evidence for a relationship". Include the exact p, the effect size, its CI (which may include meaningful values) and a planned power or sensitivity calculation. To claim equivalence, run an equivalence test (TOST: two one-sided tests against a pre-specified smallest effect of interest, e.g. +/- 0.5 points) or a Bayesian ROPE analysis.

> Contrary to the hypothesis, creativity scores did not differ significantly between the music (M = 72.1, SD = 8.3) and silence (M = 70.5, SD = 8.9) conditions, t(98) = 0.93, p = .36, d = 0.19, 95% CI [-0.21, 0.58]. With 50 per group the study had 80% power only for effects of d = 0.57 or larger; the CI shows which effect sizes remain compatible with the data.

## Methods section checklist

- Participants: total N including exclusions (with reasons), relevant demographics, recruitment, inclusion and exclusion criteria, drop-out.
- Design: between, within or mixed; independent variables and levels; dependent variables; covariates; randomization; blinding.
- Measures: instrument name, number of items, scale, scoring, reliability (e.g. Cronbach's alpha) and validity evidence.
- Procedure: step by step, timing, instructions, manipulations.
- Data analysis: software and versions, alpha, tails, assumption checks, missing data, outliers, multiple-comparison corrections, effect sizes.

Ideally written before collecting data (preregistration): hypotheses, sample-size justification, stopping rule, all variables, exclusion rules, planned primary, secondary and exploratory analyses.

## Figures and tables

- Tables for exact values; figures for patterns, distributions, interactions and trends.
- Figures: readable labels, colourblind-safe colours, error bars labelled as SE or 95% CI, raw points for small samples.
- Tables: clear labels, consistent decimals (usually 2), horizontal lines only, notes below.

## Final checklist

- [ ] Sample size and demographics
- [ ] Design described
- [ ] Measures with reliability
- [ ] Procedure
- [ ] Software and versions
- [ ] Alpha stated
- [ ] Assumption checks given
- [ ] Descriptives (M, SD, n)
- [ ] Statistics with df and exact p
- [ ] Effect sizes with CIs
- [ ] All planned analyses included
- [ ] Figures and tables labelled
- [ ] Multiple-comparison corrections described
- [ ] Missing-data handling explained
- [ ] Limitations discussed
- [ ] Data and code availability

## Bayesian analysis

Use when there is prior information to include, when direct probability statements are wanted ("95% probability the difference lies in this interval"), when evidence for the null is wanted, or for complex (hierarchical) models.

- Posterior is proportional to likelihood x prior. Every posterior statement depends on the model, prior, design and data.
- Set priors in meaningful units using outside knowledge; Normal(0, 10) is not automatically "weakly informative" (it depends on the scale of the data). A prior on sigma (e.g. HalfNormal) is on the SD, not the variance. Flat priors over all real numbers are improper.
- Check prior predictions (what data the prior alone implies), then refit with other plausible priors (sensitivity).
- Small samples can be weakly identified; Bayesian methods do not create information.
- Optional stopping still needs an explicit decision rule; Bayesian methods are not a blanket exemption.
- A continuous prior gives zero probability to an exact point null, so posterior samples alone do not give a Bayes factor. Give a Bayes factor only if actually computed under stated models.
- Intervals: equal-tailed (2.5% in each tail) or highest-density (HDI). Call them credible intervals (CrI), not confidence intervals.
- ROPE (region of practical equivalence): define a negligible difference in the parameter's units before looking at results; give the posterior probability inside it.
- Diagnostics for MCMC sampling: at least 4 chains; rank-normalized R-hat (commonly at most 1.01, a screen not a proof), bulk and tail ESS (effective sample size) large enough for the quantity of interest, no divergences; inspect trace and rank plots; fix model geometry rather than just adding draws. NaN diagnostics mean failed, not passed.
- Posterior predictive checks: compare simulated data with features that matter (spread, tails, zeros, groups), not only the mean.
- Model comparison with PSIS-LOO estimates predictive performance (higher ELPD is better); compare only models of the same outcomes and rows; investigate high Pareto-k values; small differences relative to their SE do not pick a unique best model.
- Write down the likelihood, priors with units, handling of missing data and dependence, chains, tuning and draws, software versions, interval type and probability, diagnostics, sensitivity checks and predictive discrepancies.
