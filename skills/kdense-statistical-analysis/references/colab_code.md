# Ready-to-run Python for Google Colab

Google Colab runs in a phone browser; numpy, pandas, scipy, statsmodels and matplotlib are already installed there. Open a new notebook, paste a block into a cell and press run. Paste the printed output back into the chat for interpretation.

Replace the example data with your own. To load a CSV, upload it with the file panel and use `df = pd.read_csv("yourfile.csv")`.

## 1. Data, descriptives, outliers and assumption screens

```python
import numpy as np, pandas as pd
from scipy import stats
import matplotlib.pyplot as plt

# Long format: one row per independent unit, a group column and a value column
df = pd.DataFrame({
    "group": ["A"] * 8 + ["B"] * 8,
    "score": [12, 15, 14, 10, 13, 16, 11, 14, 9, 11, 10, 12, 8, 13, 10, 9],
})
print(df.groupby("group")["score"].agg(["count", "mean", "std", "median"]).round(2))
print("Missing values:", df["score"].isna().sum())

for g, x in df.groupby("group")["score"]:
    x = x.dropna().to_numpy()
    q1, q3 = np.percentile(x, [25, 75]); iqr = q3 - q1
    flagged = x[(x < q1 - 1.5 * iqr) | (x > q3 + 1.5 * iqr)]
    w, p = stats.shapiro(x) if 3 <= len(x) <= 5000 else (np.nan, np.nan)
    print(f"{g}: IQR outliers {flagged.tolist()}, Shapiro-Wilk W = {w:.3f}, p = {p:.3f} (non-rejection is not proof)")

groups = [x.dropna().to_numpy() for _, x in df.groupby("group")["score"]]
print("Levene (median-centred):", stats.levene(*groups, center="median"))

fig, axes = plt.subplots(1, 2, figsize=(9, 3.5))
df.boxplot(column="score", by="group", ax=axes[0])
stats.probplot(groups[0], dist="norm", plot=axes[1]); axes[1].set_title("Q-Q plot, first group")
plt.tight_layout(); plt.show()
```

## 2. Welch t-test with Cohen's d and confidence intervals

```python
a, b = groups[0], groups[1]
res = stats.ttest_ind(a, b, equal_var=False)            # Welch
ci = res.confidence_interval(0.95)                        # CI for mean difference (SciPy >= 1.10)
n1, n2 = len(a), len(b)
sp = np.sqrt(((n1 - 1) * a.var(ddof=1) + (n2 - 1) * b.var(ddof=1)) / (n1 + n2 - 2))
d = (a.mean() - b.mean()) / sp                            # signed: A minus B
se_d = np.sqrt((n1 + n2) / (n1 * n2) + d**2 / (2 * (n1 + n2)))
print(f"Welch t({res.df:.1f}) = {res.statistic:.2f}, p = {res.pvalue:.3f}")
print(f"Mean difference = {a.mean() - b.mean():.2f}, 95% CI [{ci.low:.2f}, {ci.high:.2f}]")
print(f"Cohen's d = {d:.2f}, approx. 95% CI [{d - 1.96 * se_d:.2f}, {d + 1.96 * se_d:.2f}]")

# Bootstrap CI for d as a check (resamples within each group)
boot = stats.bootstrap((a, b), lambda x, y: (x.mean() - y.mean()) / np.sqrt(((len(x)-1)*x.var(ddof=1) + (len(y)-1)*y.var(ddof=1)) / (len(x)+len(y)-2)),
                       n_resamples=9999, method="BCa", random_state=42)
print("Bootstrap BCa 95% CI for d:", boot.confidence_interval)
```

Paired data: `stats.ttest_rel(before, after)`; effect size `d_z = diff.mean() / diff.std(ddof=1)` with `diff = before - after`.

## 3. Rank tests

```python
u = stats.mannwhitneyu(a, b, alternative="two-sided")
r_rb = 1 - 2 * u.statistic / (len(a) * len(b))   # rank-biserial; sign shows direction relative to group a
print(u, "rank-biserial =", round(r_rb, 2))
# Paired: stats.wilcoxon(before, after); 3+ groups: stats.kruskal(*groups); repeated: stats.friedmanchisquare(...)
```

## 4. ANOVA, Welch ANOVA and post-hoc tests

```python
import statsmodels.formula.api as smf
import statsmodels.api as sm
from statsmodels.stats.oneway import anova_oneway
from statsmodels.stats.multicomp import pairwise_tukeyhsd

model = smf.ols("score ~ C(group)", data=df).fit()
aov = sm.stats.anova_lm(model, typ=2)
aov["eta_sq"] = aov["sum_sq"] / aov["sum_sq"].sum()
print(aov.round(3))
print(anova_oneway(df["score"], df["group"], use_var="unequal"))   # Welch's ANOVA
print(pairwise_tukeyhsd(df["score"], df["group"]))                 # all-pairs, family-wise control
```

## 5. Chi-square and Fisher's exact test

```python
table = np.array([[20, 15], [10, 25]])        # rows: groups, columns: outcome yes/no
chi2, p, dof, expected = stats.chi2_contingency(table, correction=False)
print(f"chi2({dof}) = {chi2:.2f}, p = {p:.3f}"); print("Expected counts:\n", expected.round(1))
print("Cramer's V =", round(stats.contingency.association(table, method="cramer"), 3))
print("Fisher's exact:", stats.fisher_exact(table))
print("Odds ratio CI:", stats.contingency.odds_ratio(table).confidence_interval(0.95))
```

## 6. Correlation

```python
x = np.array([2, 4, 5, 3, 6, 8, 7, 9]); y = np.array([50, 55, 61, 52, 64, 70, 66, 75])
r = stats.pearsonr(x, y)
print(r, r.confidence_interval(0.95))
print(stats.spearmanr(x, y))
```

## 7. Linear regression with diagnostics

```python
from statsmodels.stats.diagnostic import het_breuschpagan
from statsmodels.stats.outliers_influence import variance_inflation_factor

data = pd.DataFrame({"hours": x, "prior": [3, 4, 4, 3, 5, 5, 4, 5], "exam": y})
X = sm.add_constant(data[["hours", "prior"]])
fit = sm.OLS(data["exam"], X).fit()
print(fit.summary())
print("Breusch-Pagan p =", round(het_breuschpagan(fit.resid, X)[1], 3))
print("VIF:", {c: round(variance_inflation_factor(X.values, i), 2) for i, c in enumerate(X.columns) if c != "const"})
print("Shapiro on residuals:", stats.shapiro(fit.resid))
print("Max Cook's distance:", round(fit.get_influence().cooks_distance[0].max(), 3), "(flag if > 4/n =", round(4 / len(data), 3), ")")
robust = fit.get_robustcov_results("HC3")    # use only if planned for heteroscedastic independent errors
```

## 8. Power and sensitivity

```python
import math
from statsmodels.stats.power import TTestIndPower, FTestAnovaPower

n = TTestIndPower().solve_power(effect_size=0.5, alpha=0.05, power=0.80, ratio=1.0, alternative="two-sided")
print("n per group:", math.ceil(n))
n_total = FTestAnovaPower().solve_power(effect_size=0.25, k_groups=3, alpha=0.05, power=0.80)
print("ANOVA total n:", math.ceil(n_total), "->", math.ceil(n_total / 3), "per group")
d_min = TTestIndPower().solve_power(effect_size=None, nobs1=50, alpha=0.05, power=0.80, ratio=1.0)
print("Detectable d with 50 per group:", round(d_min, 2))
```

## 9. Equivalence test (TOST)

```python
from statsmodels.stats.weightstats import ttost_ind
# Is the difference within +/- 2 points (bounds chosen BEFORE seeing data)?
p_overall, lower, upper = ttost_ind(a, b, -2, 2, usevar="unequal")
print("TOST p =", round(p_overall, 3), "(equivalence supported if below alpha)")
```

## 10. Optional: pingouin

The `pingouin` package gives many of these with effect sizes in one call. In Colab, add a first cell that installs it (`%pip` followed by `install pingouin`), then for example `pg.ttest(a, b, correction=True)`. Its `ttest` reports the absolute value of d, and its power column is observed power, which should not be used to interpret a null result.

For Bayesian models in Colab, see the PyMC approach (install `pymc` the same way); check R-hat, ESS, divergences and posterior predictive checks before interpreting.
