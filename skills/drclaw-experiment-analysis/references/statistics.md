# Statistics reference for experiment results

Load this when choosing or carrying out a test. Show every calculation step when no code tool is available.

## Basic statistics

| Quantity | Formula | Use | Report as |
|---|---|---|---|
| Mean | x̄ = Σx / n | Typical value | "85.3%" |
| Standard deviation (SD) | √[Σ(x − x̄)² / (n − 1)] | How spread out the runs are | "85.3 ± 2.1 (SD, 5 runs)" |
| Standard error (SE) | SD / √n | How uncertain the mean is | "85.3 ± 0.9 (SE, 5 runs)" |
| 95% confidence interval (CI) | x̄ ± t* × SE, with t* for df = n − 1 | Likely range for the true mean | "85.3% [95% CI: 82.7, 87.9]" |
| Coefficient of variation (CV) | SD / x̄ × 100% | Stability across runs | "CV 1.4%" |

SD does not shrink with more runs; SE does (∝ 1/√n). **Always say which one is shown.**

### Two-sided t* critical values (α = 0.05)

| df | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 12 | 15 | 20 | 30 | 60 | ∞ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| t* | 12.706 | 4.303 | 3.182 | 2.776 | 2.571 | 2.447 | 2.365 | 2.306 | 2.262 | 2.228 | 2.179 | 2.131 | 2.086 | 2.042 | 2.000 | 1.960 |

For α = 0.01 (two-sided): df 4 → 4.604, 5 → 4.032, 8 → 3.355, 10 → 3.169, 20 → 2.845, ∞ → 2.576.
Without a code tool, give p as a range by comparing |t| with these values (e.g. "|t| = 3.4 > 2.306, so p < 0.05"). Do not state an exact p-value you did not compute.

## Assumption checks (before parametric tests)

| Check | Method | Rule |
|---|---|---|
| Normality (data roughly bell-shaped) | Shapiro-Wilk (n < 50); Kolmogorov-Smirnov (n ≥ 50); Anderson-Darling (sensitive to tails); Q-Q plot (points near a straight line) | p > 0.05 → no evidence against normality |
| Equal variances | Levene (default, robust); Bartlett (only if clearly normal); Brown-Forsythe (skewed data) | p > 0.05 → treat variances as equal |
| Independence | Think about the design | Repeated measures on the same item → paired test; time series → autocorrelation; clustered data → multilevel model |
| Outliers | IQR rule: below Q1 − 1.5×IQR or above Q3 + 1.5×IQR; z-score: \|z\| > 3; Grubbs (single outlier, normal data) | Check for a data error first; report it; run with and without (sensitivity analysis) |

With only 3–5 runs, normality tests have very little power (they rarely flag anything). Say so, and treat "p > 0.05" as "no evidence against", not proof.

If assumptions fail: transform (log, square root, Box-Cox), use Welch's version, use a non-parametric test, or collect more runs.

## Choosing the test

```text
Are the measurements paired? (same datasets / same seeds / same items under each method)
├─ Yes
│  ├─ 2 methods:  normal differences → paired t-test       else → Wilcoxon signed-rank
│  └─ 3+ methods: normal → repeated-measures ANOVA         else → Friedman (post-hoc: Nemenyi, or Wilcoxon + Bonferroni)
└─ No (independent groups)
   ├─ 2 groups:   normal → equal variances? yes → independent t-test, no → Welch's t-test
   │              not normal → Mann-Whitney U
   └─ 3+ groups:  normal → equal variances? yes → one-way ANOVA + post-hoc, no → Welch's ANOVA + Games-Howell
                  not normal → Kruskal-Wallis + Dunn (Bonferroni)
Only care which method wins on how many datasets? → sign test (most robust, least power)
Two factors (e.g. method × dataset size)? → two-way ANOVA (main effects + interaction)
```

Comparing several methods with one baseline → Dunnett. After a significant ANOVA → Tukey HSD (default), Bonferroni (strict), Scheffé (complex contrasts).

## Formulas for hand calculation

**Independent t-test (equal variances)**
- pooled SD: sₚ = √[((n₁ − 1)s₁² + (n₂ − 1)s₂²) / (n₁ + n₂ − 2)]
- t = (x̄₁ − x̄₂) / (sₚ × √(1/n₁ + 1/n₂)), df = n₁ + n₂ − 2

**Welch's t-test**
- t = (x̄₁ − x̄₂) / √(s₁²/n₁ + s₂²/n₂)
- df = (s₁²/n₁ + s₂²/n₂)² / [ (s₁²/n₁)²/(n₁ − 1) + (s₂²/n₂)²/(n₂ − 1) ]

**Paired t-test**
- dᵢ = A − B for each pair; t = d̄ / (s_d / √n), df = n − 1

**Effect sizes** (how big the difference is, independent of sample size)

| Effect size | Use with | Small / medium / large |
|---|---|---|
| Cohen's d = (x̄₁ − x̄₂) / sₚ (paired: d̄ / s_d) | t-tests | 0.2 / 0.5 / 0.8 |
| η² = SS_between / SS_total | ANOVA | 0.01 / 0.06 / 0.14 |
| r = Z / √N | Non-parametric tests | 0.1 / 0.3 / 0.5 |

Always report the p-value **and** the effect size.

**Small-sample limits of rank tests** (worth telling the student before they run them):
- Wilcoxon signed-rank with n = 5 pairs: the smallest possible two-sided p is 0.0625, so it can never reach p < 0.05. Need at least 6 pairs.
- Sign test with 10 datasets, 8 wins: p ≈ 0.11 (two-sided); 9 wins: p ≈ 0.021.
- Mann-Whitney U with 5 vs 5: smallest two-sided p ≈ 0.008.

## Multiple comparisons

Running k tests at α = 0.05 gives P(at least one false positive) = 1 − (1 − 0.05)ᵏ (10 tests → about 40%).

| Method | Rule | Strictness | When |
|---|---|---|---|
| Bonferroni | α' = α / k | Most strict | A few tests |
| Holm-Bonferroni | Sort p-values smallest first; compare the i-th with α / (k − i + 1); stop at the first that fails | Strict, more power | A moderate number |
| Benjamini-Hochberg (FDR) | Sort p-values; largest i with pᵢ ≤ (i / k) × α, reject 1..i | Lenient | Many tests, exploratory |

Prefer ANOVA plus a post-hoc test over many separate t-tests.

## Consistency checks on reported statistics

- The degrees of freedom must fit the test: paired t with n pairs → df = n − 1; independent t with n₁ and n₂ → df = n₁ + n₂ − 2. "Paired t-test, t(8)" with 5 runs per method is inconsistent.
- A claimed p-value must fit t and df (compare with the critical values above).
- Cohen's d must be roughly consistent with the means and SDs given.
- "Mean ± x" must say SD or SE, and the number of runs.

## Experiment design

- Runs: at least 3–5, recommended 5–10, 10+ for high-variance tasks. Fix the number before running.
- Random seeds: report every seed used.
- Cross-validation: k-fold with k = 5 or 10 to estimate generalisation.

## Reporting templates

- Assumptions met: "Before parametric testing we checked normality with Shapiro-Wilk (A: W = 0.96, p = 0.23; B: W = 0.95, p = 0.18) and equal variances with Levene's test (F = 1.23, p = 0.31)."
- Assumptions failed: "Shapiro-Wilk indicated non-normal data (A: W = 0.87, p = 0.01), so we used the Mann-Whitney U test."
- t-test: "Method A (85.3 ± 2.1) outperformed B (82.1 ± 1.8), t(18) = 3.45, p = 0.003, d = 1.6."
- Welch: "Welch's t(16.3) = 3.21, p = 0.005."
- ANOVA: "F(3, 36) = 8.45, p < 0.001, η² = 0.41; Tukey HSD showed A > B (p = 0.003) and A > C (p = 0.012)."
- Non-parametric: "Wilcoxon signed-rank, Z = 2.81, p = 0.005"; "Mann-Whitney U = 45, p = 0.012"; "Kruskal-Wallis H(3) = 15.23, p = 0.002"; "Friedman χ²(3) = 18.45, p < 0.001".
- Correction: "After Bonferroni correction (α' = 0.05 / 3 = 0.017), all differences remained significant."
