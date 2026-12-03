# Power formulas, tables and code templates

Use these when no code tool is available (work by hand and show each step), and to give the student a script that reproduces the result.

## Notation

| Symbol | Meaning |
|---|---|
| N | total analysis sample (both groups) |
| P | share of N assigned to treatment (1:1 → 0.5; 2:1 → 0.667) |
| σ | SD of the outcome (for a yes/no outcome, σ = √(p0(1 − p0))) |
| Δ | raw effect (difference in means or proportions) |
| d | standardized effect = Δ / σ |
| α | significance level; β = 1 − power |
| m, ρ, J | cluster size, ICC, number of clusters (J = N / m) |
| DEFF | design effect = 1 + (m − 1)·ρ  (1 if not clustered) |

## Core formulas (normal approximation)

- Standard error of the difference: **SE = σ · √( DEFF / (P(1 − P)·N) )**
  - Equal groups (P = 0.5): SE = σ · √(4·DEFF / N) = 2σ·√(DEFF / N).
- **MDE = (z₁₋α/₂ + z₁₋β) · SE**   (use z₁₋α for a one-sided test)
- **Required N = (z₁₋α/₂ + z₁₋β)² · σ² · DEFF / ( P(1 − P) · Δ² )**; clusters J = N / m, rounded up.
- **Power ≈ Φ( |Δ| / SE − z₁₋α/₂ )**, where Φ is the standard normal cumulative probability.
- **Binary outcome:** more exact SE = √( p1(1 − p1)/n1 + p0(1 − p0)/n0 ). For the MDE, start with σ = √(p0(1 − p0)), then re-check with p1 = p0 + MDE.
- **Multi-arm (Bonferroni):** replace α with α/m. Familywise power for "all m tests succeed" is roughly the per-test power raised to the m-th power if the tests were independent (they are not quite, because they share a control group; say it is approximate).
- **Holm** is less conservative than Bonferroni in practice, but plan with Bonferroni if a simple, safe number is needed.
- **Small samples** (under ~30 per group): the t-distribution makes the true requirement a little larger (often +1 to +2 per group). Recommend checking with `power.t.test` or statsmodels.

## z-values

| Purpose | Value | z |
|---|---|---|
| Two-sided α = 0.10 (or one-sided 0.05) | z₀.₉₅ | 1.645 |
| Two-sided α = 0.05 | z₀.₉₇₅ | 1.960 |
| Two-sided α = 0.05/2 = 0.025 | z₀.₉₈₇₅ | 2.241 |
| Two-sided α = 0.05/3 ≈ 0.0167 | z₀.₉₉₁₇ | 2.394 |
| Two-sided α = 0.05/4 = 0.0125 | z₀.₉₉₃₈ | 2.498 |
| Two-sided α = 0.01 | z₀.₉₉₅ | 2.576 |
| Power 0.80 | z₀.₈₀ | 0.842 |
| Power 0.85 | z₀.₈₅ | 1.036 |
| Power 0.90 | z₀.₉₀ | 1.282 |
| Power 0.95 | z₀.₉₅ | 1.645 |

Common multipliers (z₁₋α/₂ + z₁₋β), two-sided α = 0.05: power 0.80 → **2.80**; 0.90 → **3.24**.

## Normal CDF Φ(x) for power mode

| x | −1.0 | −0.5 | 0 | 0.25 | 0.5 | 0.842 | 1.0 | 1.282 | 1.5 | 1.645 | 2.0 | 2.5 | 3.0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Φ(x) | 0.159 | 0.309 | 0.500 | 0.599 | 0.691 | 0.800 | 0.841 | 0.900 | 0.933 | 0.950 | 0.977 | 0.994 | 0.999 |

Interpolate between columns and say that the value is approximate.

## Worked examples (show working like this)

**N mode, two groups, d = 0.5, α = 0.05 two-sided, power 0.80, 1:1.**
N = 2.80² · σ² / (0.25 · (0.5σ)²) = 7.84 / 0.0625 = 125.4 → **126 total (63 per group)**. A t-based check gives 64 per group.

**MDE mode, clustered.** 40 classes of 25 students (N = 1000), ρ = 0.05, σ = 12 marks, 1:1, α = 0.05, power 0.80.
DEFF = 1 + 24 · 0.05 = 2.2. SE = 12 · √(2.2 / (0.25 · 1000)) = 12 · √0.0088 = 12 · 0.0938 = 1.126.
MDE = 2.80 · 1.126 = **3.15 marks = 0.26 SD**. Without clustering it would be 2.80 · 12 · √(1/250) = 2.13 marks: clustering costs a lot.

**Power mode.** N = 200, 1:1, σ = 10, assumed Δ = 3. SE = 10 · √(1/50) = 1.414. Δ/SE = 2.12; 2.12 − 1.96 = 0.16 → Φ(0.16) ≈ **0.56** power. Under-powered for 0.80.

## Reproducible script templates

R (runs in a browser notebook with an R runtime, e.g. Google Colab):

```r
alpha <- 0.05; power <- 0.80
sd <- 12; N <- 1000; P <- 0.5        # outcome SD, total N, share treated
m <- 25; rho <- 0.05                  # cluster size and ICC (m <- 1 if no clusters)
deff <- 1 + (m - 1) * rho
se <- sd * sqrt(deff / (P * (1 - P) * N))
mde <- (qnorm(1 - alpha / 2) + qnorm(power)) * se
cat("DEFF:", deff, " MDE raw:", round(mde, 3), " MDE in SD:", round(mde / sd, 3), "\n")

# t-based check for an unclustered two-group design (n per group)
power.t.test(delta = 0.5, sd = 1, sig.level = 0.05, power = 0.80)
# two proportions, e.g. 30% vs 40%
power.prop.test(p1 = 0.30, p2 = 0.40, sig.level = 0.05, power = 0.80)
```

Python (Google Colab):

```python
from statsmodels.stats.power import TTestIndPower, NormalIndPower
from statsmodels.stats.proportion import proportion_effectsize

# n in the first group for d = 0.5; ratio = n2/n1
n1 = TTestIndPower().solve_power(effect_size=0.5, alpha=0.05, power=0.80, ratio=1.0)
print("n per group:", n1)

# two proportions 30% vs 40% (Cohen's h)
h = proportion_effectsize(0.40, 0.30)
print("n per group:", NormalIndPower().solve_power(effect_size=h, alpha=0.05, power=0.80))

# clustered: multiply the unclustered N by DEFF = 1 + (m - 1) * rho
```

Stata: `power twomeans 0 5, sd(12) power(0.8)`, `power twoproportions 0.30 0.40`, and add `cluster k1(20) k2(20) rho(0.05)` style options for clustered designs.

## Simulation template (Python, Colab)

Edit `make_data` to match the real design and `estimate` to use the estimator planned for the real data.

```python
import numpy as np, pandas as pd
import statsmodels.formula.api as smf

rng = np.random.default_rng(20260101)       # set the seed once

def make_data(J, m, rho, effect, sd=1.0):
    """J clusters of size m; half the clusters treated; ICC = rho."""
    cl = np.repeat(np.arange(J), m)
    treat_cl = rng.permutation(np.r_[np.ones(J // 2), np.zeros(J - J // 2)])
    u = rng.normal(0, np.sqrt(rho) * sd, J)[cl]          # cluster shock
    e = rng.normal(0, np.sqrt(1 - rho) * sd, J * m)      # individual noise
    t = treat_cl[cl]
    return pd.DataFrame({"y": effect * t + u + e, "t": t, "cl": cl})

def estimate(df, alpha=0.05):
    fit = smf.ols("y ~ t", df).fit(cov_type="cluster", cov_kwds={"groups": df["cl"]})
    return fit.pvalues["t"] < alpha

def power_sim(J, m, rho, effect, R=1000):
    p = np.mean([estimate(make_data(J, m, rho, effect)) for _ in range(R)])
    return p, np.sqrt(p * (1 - p) / R)          # estimate and Monte Carlo SE

for J in [20, 30, 40, 60]:
    size, size_se = power_sim(J, 25, 0.05, effect=0.0)   # null DGP: should be near 0.05
    pw, pw_se = power_sim(J, 25, 0.05, effect=0.25)
    print(f"J={J}: size={size:.3f} (MCSE {size_se:.3f})  power={pw:.3f} (MCSE {pw_se:.3f})")
```

Reading the output: if size is far from 0.05 (for example above 0.08 with few clusters), the estimator over-rejects and power is **UNRELIABLE** until fixed (more clusters, a small-sample correction, or a different estimator).
