# Effect sizes, hand formulas and power

Effect sizes measure magnitude; p-values measure how incompatible the data are with a null model under its assumptions. Always report an effect size with a confidence interval for every test.

## Benchmarks (conventions, not laws)

| Analysis | Effect size | Small | Medium | Large |
|---|---|---|---|---|
| t-test | Cohen's d | 0.20 | 0.50 | 0.80 |
| ANOVA | eta-squared, omega-squared, partial eta-squared | 0.01 | 0.06 | 0.14 |
| ANOVA | Cohen's f | 0.10 | 0.25 | 0.40 |
| Correlation | r, rho | 0.10 | 0.30 | 0.50 |
| Regression | R-squared | 0.02 | 0.13 | 0.26 |
| Regression | f-squared | 0.02 | 0.15 | 0.35 |
| Chi-square, 2 x 2 | phi, Cramer's V | 0.10 | 0.30 | 0.50 |
| Chi-square, df* = 2 | Cramer's V | 0.07 | 0.21 | 0.35 |
| Chi-square, df* = 3 | Cramer's V | 0.06 | 0.17 | 0.29 |

df* = min(rows, columns) - 1. A "small" effect can matter a lot (side effects of a medicine); a "large" one can be trivial. Justify the smallest effect that would matter from the context.

## Formulas

**Group means**
- Sample SD: `s = sqrt( sum (x - mean)^2 / (n - 1) )`.
- Pooled SD: `sp = sqrt( ((n1 - 1) s1^2 + (n2 - 1) s2^2) / (n1 + n2 - 2) )`.
- Cohen's d (independent): `d = (M1 - M2) / sp`. Keep the sign and say which group was subtracted.
- Paired: say which standardizer. `d_z = M_diff / SD_diff`; `d_av = M_diff / sqrt((SD_pre^2 + SD_post^2) / 2)`. These are different effects.
- Hedges' g (small-sample correction, n < 20 per group, meta-analysis): `g = d x (1 - 3 / (4 df - 1))`, df = n1 + n2 - 2.
- Glass's delta: `(M1 - M2) / SD_control`, when treatment changes variability.
- Approximate 95% CI for d: `SE = sqrt( (n1 + n2)/(n1 n2) + d^2 / (2 (n1 + n2)) )`, CI = d +/- 1.96 SE (an approximation for pooled d only).

**Welch's t-test by hand**
- `SE = sqrt( s1^2/n1 + s2^2/n2 )`, `t = (M1 - M2) / SE`.
- Degrees of freedom (Welch-Satterthwaite): `df = (s1^2/n1 + s2^2/n2)^2 / ( (s1^2/n1)^2/(n1 - 1) + (s2^2/n2)^2/(n2 - 1) )`.
- 95% CI for the mean difference: `(M1 - M2) +/- t_crit x SE`, with t_crit from a t table at that df (about 2.0 for df near 60, 2.09 for df = 20).
- The exact p-value needs a t-distribution calculator; by hand, only bound it from a table (e.g. "p < .01") and say so. Do not invent an exact p.

**Paired t-test by hand**: compute each difference, then `t = mean_diff / (SD_diff / sqrt(n))`, df = n - 1.

**ANOVA**
- eta-squared = SS_effect / SS_total. Partial eta-squared = SS_effect / (SS_effect + SS_error); across factors partial values can add to more than 1.
- omega-squared = (SS_effect - df_effect x MS_error) / (SS_total + MS_error) (less biased; can be negative, so state any truncation to 0).
- Cohen's f = sqrt(eta^2 / (1 - eta^2)) (needed for power).

**Correlation and regression**
- r^2 = R^2 for simple linear regression with an intercept; Spearman rho^2 concerns ranks.
- Adjusted R^2 = 1 - (1 - R^2)(n - 1)/(n - k - 1), k = number of predictors; report it with R^2.
- f^2 for one predictor or block: (R^2_full - R^2_reduced) / (1 - R^2_full), same rows in both models.
- Standardized beta: change in SD units of Y per 1 SD of X, holding the others fixed; it has no universal benchmarks and is not Cohen's d.

**Categorical**
- Chi-square: expected count = row total x column total / grand total; chi^2 = sum (O - E)^2 / E; df = (rows - 1)(cols - 1).
- Cramer's V = sqrt( chi^2 / (n (k - 1)) ), k = min(rows, cols).
- 2 x 2 table with cells a, b (exposed: outcome yes, no) and c, d (unexposed): phi = (ad - bc) / sqrt((a+b)(c+d)(a+c)(b+d)); odds ratio = ad / bc; risk ratio = (a/(a+b)) / (c/(c+d)). Use risk ratios for cohort studies, odds ratios for case-control and logistic regression.
- 95% CI for the odds ratio: exp( ln(OR) +/- 1.96 sqrt(1/a + 1/b + 1/c + 1/d) ) (not valid with a zero cell).

**Rank-based**
- Rank-biserial correlation for Mann-Whitney: r_rb = 1 - 2U / (n1 n2) (sign depends on which U is used; state the direction).
- Common-language effect size: probability a random value from group 1 exceeds one from group 2 (+ half the ties). 0.5 means no directional superiority.
- r = z / sqrt(N) when a z approximation is reported.
- Kruskal-Wallis epsilon-squared = H (n + 1) / (n^2 - 1).

**Bootstrap CIs** (when no formula fits): resample the sampling unit with replacement many times (e.g. 9999), recompute the effect each time, take the 2.5th and 97.5th percentiles (or BCa). Paired data must be resampled as pairs, clustered data as clusters. Needs code.

## Bayes factors (evidence, not an effect size)

BF10 = 1: equal support; 3: the data are 3 times more likely under H1 than H0 (moderate); 10: strong; 30 to 100: very strong; above 100: decisive. BF10 = 1/3 and 1/10 mean moderate and strong support for H0. Posterior odds = BF x prior odds; a Bayes factor is not a posterior probability of a hypothesis.

## Power analysis

Power is the probability of rejecting the null when a specified effect really exists, under the assumed design. Four linked quantities: sample size, effect size, alpha, power; fix three to solve for the fourth. Conventions: power 0.80, alpha 0.05.

**A priori (planning)**: choose the smallest meaningful effect, or one from the literature (published effects are often inflated), set alpha and power, solve for n.

Hand approximation for two independent groups, equal n, two-sided:
`n per group ~= 2 (z_(1-alpha/2) + z_(1-beta))^2 / d^2`, then add about 1 to correct for using z instead of t.
- z values: 1.96 (alpha .05 two-sided), 2.576 (alpha .01); 0.84 (power .80), 1.28 (power .90).
- Example: d = 0.5, alpha .05, power .80 gives 2 x (1.96 + 0.84)^2 / 0.25 = 62.7, so about 64 per group after rounding up and the t correction (software gives 64).
- d = 0.2 needs about 394 per group; d = 0.8 about 26 per group.

One-way ANOVA with Cohen's f = 0.25, 3 groups, alpha .05, power .80 needs about 158 in total (53 per group, 159 total after rounding up). Correlation r = 0.30 needs about 85 participants.

These formulas assume independent observations, equal variances and no drop-out. Clustering, unequal variances, drop-out or another estimand need design-specific calculations or simulation. Inflate for expected drop-out.

**Sensitivity analysis (after the study)**: given the n you actually have, what effect could you detect with 80% power? Invert the formula: `d ~= (z_(1-alpha/2) + z_(1-beta)) x sqrt(2 / n)` (n per group). Example: n = 50 per group gives d of about 0.56 (software 0.57).

**Post hoc "observed power"** is circular (a direct function of the p-value) and should not be used to explain a null result. Report the CI and a sensitivity analysis instead.

## Effect size pitfalls

Do not rely only on benchmarks; report CIs; separate statistical from practical significance; consider costs and benefits; report effect sizes for all outcomes and all planned analyses; remember published effects are often overestimated.
