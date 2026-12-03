---
name: pedrohcgs-power-analysis
description: Computes statistical power, required sample size, and minimum detectable effect (MDE) for a planned study, then writes a power section ready to paste into a preregistration. Handles two-group experiments (including clustered designs with an ICC and unequal allocation), multi-arm corrections, and simulation-based power for non-standard designs. Use when the student asks for a power analysis, power calculation, MDE, how big a sample they need, or whether their study is powered.
license: MIT
---

# Power Analysis (Power, Sample Size, MDE)

Helps a student work out, before collecting any data, how many participants they need, how small an effect they could detect, or how likely their study is to find a real effect. Ends with a table and a paragraph they can paste into a preregistration or project plan.

**Core idea:** power is decided *before* the data exist. Fix any two of {effect size, sample size N, power} and solve for the third. Never work out "power" from a result already obtained (that is post-hoc power and tells you nothing new).

Key words, explained once:
- **Power**: the chance the study detects an effect if the effect is really there (usually aimed at 80% or 90%).
- **Alpha (α)**: the false-alarm rate you accept, usually 0.05.
- **MDE (minimum detectable effect)**: the smallest true effect the study has the chosen power to detect.
- **Effect size**: how big the difference is. A **raw** effect is in the outcome's units (e.g. 4 marks); a **standardized** effect (Cohen's d) is the raw effect divided by the outcome's standard deviation (SD, the typical spread around the mean).

## What to give me

- A short description of the study: what is compared, what is measured (the outcome), and how people or groups are assigned.
- What to solve for: the **MDE** (given N and power), the **N** (given an effect and power), or the **power** (given N and an effect). Default: MDE.
- Numbers typed or pasted: baseline mean and SD of the outcome (or the baseline percentage for a yes/no outcome), and the planned N or target effect. Say where the SD comes from (a pilot, a published paper, last year's class data).

I ask for missing pieces one at a time. I never guess the SD or the ICC.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the effect size, the power target, which correction to use).

### Step 0: Gather the design

Collect, asking for one missing item at a time:

1. **Estimand and test**: the primary outcome; difference in means, difference in proportions, or a regression coefficient; one- or two-sided test (default two-sided); alpha (default 0.05).
2. **Two of {effect, N, power}**. Record any effect both raw and standardized (d = effect / SD). Power default 0.80.
3. **Baseline mean and SD** (or baseline proportion p0 for a yes/no outcome), to convert raw and standardized effects.
4. **Allocation**: treated:control ratio (default 1:1). Unequal allocation costs power; say so.
5. **Clustering**: if whole groups are randomized (classes, schools, villages), get the **ICC** (ρ, intraclass correlation: how similar people in the same group are, from 0 to 1), the average cluster size m, and the number of clusters J. Compute the **design effect** DEFF = 1 + (m − 1)·ρ and the effective N = N / DEFF.
6. **Multiplicity**: number of arms or primary outcomes, the correction (Bonferroni, Holm, or none), and whether power is per comparison or familywise (for the whole set of tests).

Then show a **Pre-flight report** before computing:

```
Pre-flight
- Design: two-arm | clustered | multi-arm | simulation
- Fixed: <the two known quantities>   Solving for: <MDE | N | power>
- Alpha: 0.05 (two-sided)   Target power: 0.80
- Allocation T:C: 1:1  (P = share treated = 0.5)
- Clustering: ρ = …, m = …, J = …, DEFF = …
- Multiplicity: m comparisons, correction = …
- SD source: …
```

If the estimand or the SD source is unclear, stop and ask one specific question.

### Step 1: Analytical power (standard designs)

Use for two-group comparisons, clustered two-group comparisons and multi-arm comparisons. If a code or analysis tool is available, use it for the calculation; otherwise work it out step by step with the formulas in [references/formulas.md](references/formulas.md) and show the working.

- **MDE mode:** MDE = (z₁₋α/₂ + z₁₋β) · SE(effect), with SE built from the SD, N, allocation and DEFF. Report the MDE raw and standardized.
- **N mode:** invert the formula for total N (and number of clusters J = N / m when clustered).
- **Power mode:** given N and an assumed effect, report the power achieved.
- **Multi-arm:** divide alpha by the number of comparisons m (Bonferroni α/m). m = K − 1 for every arm vs control; m = K(K − 1)/2 for all pairs. Report per-comparison and familywise power.
- **Sweep a small grid** (several N or J values × several effect sizes) so the student can see a power curve and an MDE-vs-N curve. Show it as a table; if a code tool can draw charts, also draw the curves with reference lines at the target power and at the planned N.
- For small samples (under about 30 per group) note that the z-formula is a little optimistic; a t-based calculation (statistical software) gives a slightly larger N.

Also give the student a short script that reproduces the numbers, so the result is not a one-off figure (R `pwr` / `power.t.test` / `power.prop.test`; Python `statsmodels.stats.power`; Stata `power twomeans`, `power twoproportions`). They can run it in a free browser notebook such as Google Colab from a phone. Templates are in [references/formulas.md](references/formulas.md).

### Step 2: Simulation-based power (non-standard designs)

When the design is not a clean two-group comparison (difference-in-differences or event study, instrumental variables, panel data with correlation over time, skewed or censored outcomes, or any method with no simple SE formula), use simulation (Monte Carlo: create many fake datasets where you know the truth, analyse each one, and count how often the test succeeds).

1. A **seeded, parameterized data-generating process (DGP)**: code that makes fake data with the hypothesized effect built in, plus a null version with zero effect. Set the random seed once.
2. The **estimator** is the one the student will actually use on the real data, returning estimate, SE, confidence interval, p-value and reject (yes/no).
3. **Power** = share of replications rejecting H0 (the null hypothesis of no effect) at alpha. **Size** = rejection rate under the null DGP; check it is close to alpha before trusting power. Report each with its **Monte Carlo SE** = √(p(1 − p)/R), where R is the number of replications.
4. Sweep N (or clusters or periods) to trace the power curve; keep the per-replication results.

Write the simulation code for the student (template in [references/formulas.md](references/formulas.md)). If a code tool is available in this chat, run it here with a modest R (e.g. 500–1000); otherwise the student runs it in Colab and pastes the output back for me to interpret.

A simulated power number without an MCSE, or without a passed size check, is not yet an answer.

### Step 3: Write the power section

Fill in the template under Output. For a simulation, include the size check next to power.

### Step 4: Hand-off

If the power section is for a preregistration, give the methods paragraph and the MDE row ready to paste. Remind the student that the MDE is a design commitment to record before data collection.

### Stop conditions

- **Under-identified** (only one of effect, N, power given) or SD source unclear: stop in Step 0 with one specific question.
- **Simulation size check fails** (empirical size far from alpha under the null): label power **UNRELIABLE**, show the size value, and fix the estimator or DGP first.
- **Asked for post-hoc power** from a finished study: explain why it is uninformative (it is just a re-expression of the p-value) and offer instead the MDE the study had, or a confidence interval interpretation.

### Guardrails

- Do not pick the effect size for the student. Offer sources for it (a pilot, theory, a meta-analysis, the smallest effect that would matter in practice) and let them choose.
- Do not invent baseline means, SDs or ICCs, and do not claim a published value without a source. If web search is available, it may help find published values; quote the source and mark it for the student to check. Otherwise ask the student to find one.
- If the baseline numbers come from private or confidential data, use published or pilot values in anything shared publicly.
- The skill writes a document; the student submits it to any registry themselves.

## Output

```markdown
# Power Analysis: <study title>
**Date:** YYYY-MM-DD · **Design:** <two-arm | cluster | multi-arm | simulation> · **Method:** <analytical by hand | analytical in code | simulation>

| Quantity | Value |
|---|---|
| Alpha (sided) | 0.05 (two-sided) |
| Target power | 0.80 |
| Baseline mean (SD) | <m0> (<sd>) |
| Allocation (T:C) | 1:1 |
| ICC / cluster size / number of clusters | <ρ> / <m> / <J>  (DEFF = <…>) |
| Total N (analysis sample) | <N> |
| **MDE (raw / standardized)** | **<Δ> / <d>** |
| Achieved power at planned N | <…>  (± MCSE <…> if simulated) |

## Power grid
| N (or J) | MDE (raw) | MDE (d) | Power for effect <Δ> |
|---|---|---|---|
| … | … | … | … |

## Methods paragraph (paste into preregistration)
> Assuming a baseline outcome mean of <m0> (SD <sd>), 1:1 allocation, and a two-sided
> test at α = 0.05, a total sample of <N> [<J> clusters of <m>, ICC = <ρ>] yields 80%
> power to detect a minimum effect of <Δ> (<d> SD). [Simulation: under the hypothesized
> DGP, <P>% of <R> replications rejected H0 (MCSE <…>); size under the null was <…>.]

## Reproduce it
<short R / Python / Stata script>
```

## Limits of the phone version

- The original saved scripts, result files and PNG power curves into a project folder and reused a separate simulation-study harness. Here the calculation is done in the chat (by a code tool if one is on, otherwise by hand with shown working), curves are shown as tables, and scripts are given for the student to run in a browser notebook such as Google Colab.
- Large simulations cannot run on the phone without a code tool; the student runs the provided code elsewhere and pastes results back.
