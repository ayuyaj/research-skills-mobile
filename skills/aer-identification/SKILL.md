---
name: aer-identification
description: Selects and stress-tests the causal identification strategy for an empirical economics project (how the design shows that X causes Y), covering difference-in-differences including staggered adoption, instrumental variables with weak-instrument-robust inference, regression discontinuity, synthetic control, shift-share (Bartik) instruments and randomised trials. Checks the design against modern estimators, required diagnostics and common referee red flags, and records a gate decision. Use when designing the empirical strategy, choosing between designs, or checking a design before writing the introduction or results.
license: MIT
---

# Causal Identification Strategy Check

In serious empirical economics, **identification is the paper**: the design that lets you say X *causes* Y, not just that they move together. This skill picks the right design, names the modern estimator, lists the diagnostics a referee (expert reviewer) will demand, and flags old practices that would get the paper rejected. If the design is fragile, no amount of good writing will save it; rethink the question instead.

## What to give me

- **The research question**: what is the cause (treatment) and what is the outcome?
- **The variation**: what changed, for whom, and when (a policy, a cutoff, a lottery, a shock).
- **The data**: unit (people, firms, regions), time span, number of units and periods, number of treated units.
- **The current strategy and results**, if any: the regression, tables or output pasted or photographed.

Ask one question at a time, starting with the research question.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which design, which identifying assumption to defend).

1. **Route with the decision tree** below. Say which branch the project falls on and why; if two designs are possible, compare them.
2. **State the identifying assumption in one sentence**, ready to go in the introduction (e.g. "Absent the policy, employment in treated and control counties would have followed parallel trends").
3. **Name the modern estimator** for the design and check that the student is not using an outdated one (see design sections and the [estimator playbook](references/estimator-playbook.md)).
4. **List every required diagnostic** for the design and mark each as done, not done, or failed, using what the student shows. Never assume a diagnostic was run if it is not shown.
5. **Check inference** (how uncertainty is measured): clustering level, weak-instrument-robust sets, wild bootstrap, permutation, as the design requires.
6. **Scan for red flags** (list below).
7. **Fill in the identification gate and the handoff record.** If something fails, say what to run next.
8. **Write code on request** for Stata, R or Python using the playbook calls. R and Python run free in Google Colab from a phone browser (Colab has an R runtime; its first cell installs the packages with `install.packages(...)`). Mark package calls "check against current package documentation"; if web search is available in this chat, check them.
9. **Read output the student pastes back** (first stages, event-study tables, density tests) and update the gate.

Never invent results, test statistics, p-values or citations. The method citations below come from the original skill; if the student needs full references and web search is available, look them up, otherwise mark them **[to verify]**.

### Master decision tree

```
Is treatment assignment plausibly random conditional on observables?
├── Yes, by design (RCT, lottery) → RCT analysis; register a pre-analysis plan
└── No → identification must come from variation
    ├── Sharp threshold in a running variable → RDD (sharp or fuzzy)
    ├── Policy change in some units, not others, over time → DiD
    │     ├── Single treatment date → canonical 2×2 DiD
    │     └── Staggered adoption → Callaway-Sant'Anna or Borusyak-Jaravel-Spiess
    ├── Endogenous regressor + plausibly exogenous shifter → IV
    │     ├── Shifter × pre-existing exposure shares → shift-share / Bartik
    │     └── Single instrument → weak-IV-robust inference if F < 50
    ├── One treated unit / aggregate intervention → synthetic control
    └── None of the above → reconsider the question
```

### Difference-in-differences (DiD)

DiD compares how outcomes change over time in treated units versus untreated units.

**Canonical 2×2** (one treatment date, two groups). Two-way fixed effects (TWFE, a regression with unit and time effects) is fine **only if** treatment timing is simultaneous for all treated units, the control group is never treated, and effects are plausibly the same for everyone. Otherwise TWFE gives biased, sometimes sign-flipped estimates.

**Staggered adoption** (units treated at different times; most modern cases). **Do not use TWFE.** Use one of: Callaway and Sant'Anna (2021), group-time effects ATT(g,t), doubly robust, with event-study aggregation; Borusyak, Jaravel and Spiess (2024) imputation; de Chaisemartin and D'Haultfœuille (2020); Sun and Abraham (2021) for event studies.

Required diagnostics:
1. Goodman-Bacon decomposition: how much TWFE weight comes from "forbidden" comparisons (already-treated units used as controls).
2. Event-study plot from the robust estimator, with 95% confidence intervals.
3. Pre-trends reported as a **joint test** (p-value), not just a picture.
4. Heterogeneity by treatment cohort.
5. Honest DiD (Rambachan and Roth 2023) sensitivity bounds for the post-period. A flat pre-trend is necessary but not sufficient.

### Instrumental variables (IV)

An instrument shifts the cause but affects the outcome only through it.

- The "first-stage F > 10" rule is **obsolete**. For just-identified models report **Anderson-Rubin (AR) confidence sets** as primary inference; they stay valid with weak instruments. With F < 50, 2SLS intervals are unreliable and AR is required. Use the Montiel Olea-Pflueger effective F, not the homoskedastic F; Stock-Yogo critical values rarely fit clustered data.
- **Exclusion restriction** (the instrument has no other path to the outcome) rests on a story, not a test. State it in one sentence and defend it with an institutional explanation, a placebo regression (the instrument should not predict an outcome it cannot affect), and a sensitivity analysis of how much violation would overturn the result (Conley, Hansen and Rossi 2012).

**Shift-share / Bartik** has two valid, different justifications. Pick one explicitly:
1. **Exogenous shares** (Goldsmith-Pinkham, Sorkin and Swift 2020): report Rotemberg weights and inspect the top-5 industries driving identification.
2. **Exogenous shocks** (Borusyak, Hull and Jaravel 2022; Adão, Kolesár and Morales 2019): report shock-level inference.

### Regression discontinuity (RDD)

Compares units just above and just below a cutoff in a "running variable" (e.g. a test score).

Defaults: local linear regression with a triangular kernel (no polynomials above order 1–2; Gelman and Imbens 2019); MSE-optimal bandwidth with robust bias-corrected confidence intervals (Calonico, Cattaneo and Titiunik 2014, `rdrobust`); donut RDD if there is bunching at the cutoff; covariates only for precision, and the main result must hold without them.

Required diagnostics:
1. Manipulation density test at the cutoff (Cattaneo, Jansson and Ma 2020; McCrary 2008).
2. Balance of predetermined covariates at the cutoff.
3. Placebo cutoffs away from the real one.
4. Bandwidth sensitivity across at least three bandwidths.
5. RD plot (`rdplot`) with the binning method stated.

### Synthetic control (SCM)

Builds a weighted mix of untreated units that tracks the treated unit before treatment.

Appropriate with one or a few treated units, a long pre-treatment series (10+ periods), a large pool of comparable untreated donors, and an aggregate intervention (country, state, city). Extensions: generalised SCM (Xu 2017), augmented SCM (Ben-Michael, Feller and Rothstein 2021), synthetic DiD (Arkhangelsky et al. 2021).

Required diagnostics: in-time placebo (fake earlier dates); in-space placebo (treat every donor as if treated, report the distribution); permutation (Fisher exact) p-value; weight vector reported, with any donor above 10% weight discussed.

### Field experiments and RCTs

Register before the intervention starts (economics journals expect the AEA RCT Registry); post a moderate pre-analysis plan before unblinding (pre-specify primary outcomes and the analysis; label exploratory work); report power calculations; correct for multiple hypotheses if there is more than one primary outcome; document attrition (drop-outs) and test whether it differs by treatment arm.

### Mechanism versus identification

Identification answers *whether* X causes Y; mechanism answers *why*. Mechanism evidence must not weaken the main identification. Use subgroup heterogeneity (does the effect concentrate where theory predicts?), mediation analysis only if the mediator is itself plausibly exogenous (rare), and auxiliary outcomes consistent with the proposed channel.

### Red flags for referees

- TWFE on staggered data with no Goodman-Bacon decomposition.
- First-stage F = 12 cited as evidence of instrument strength.
- RDD with a polynomial of order 4.
- Synthetic control with no placebo inference.
- DiD with a "control group" of eventually-treated units.
- IV exclusion restriction defended only by "we control for X".
- Citing a textbook instead of showing the diagnostic.
- Hand-building an estimator (e.g. leads and lags on staggered data, eyeballing whether TWFE is "probably fine") when a validated package exists.

### Anti-patterns

- Defending an old design because "the prior literature used TWFE" when modern estimators exist.
- Reporting OLS-with-controls as the main result and IV or RD as "robustness".
- Presenting two strategies as independent confirmations when they share the same identifying variation.
- Putting the identifying assumption in a footnote instead of the introduction.

## Output

### Identification gate

Do not move on to robustness checks or writing until **all** are true for the chosen design:

- [ ] A modern estimator is used: no TWFE on staggered data, no first-stage-F-only IV, no high-order-polynomial RDD.
- [ ] Every required diagnostic for the design is run and reported.
- [ ] Inference matches the design: cluster-robust, AR, wild bootstrap or permutation, not default OLS standard errors by reflex.
- [ ] The identifying assumption is stated in one sentence, ready for the introduction.
- [ ] No red flag is present.

Gate record example:

```text
STRATEGY: IV
FIRST STAGE: effective F = 7.8; 2SLS CI is not primary
ROBUST INFERENCE: AR 95% CI = [-0.14, 0.52]
PLACEBO: beta = 0.003 (p = 0.71)
DECISION: advance with directional headline only
```

### Handoff record

```text
STRATEGY: <DiD | IV | RDD | SCM | shift-share | RCT>
IDENTIFYING ASSUMPTION: <one sentence>
MODERN ESTIMATOR USED: <yes / no / which>
REQUIRED DIAGNOSTICS REPORTED: <list, each done / missing / failed>
INFERENCE METHOD: <robust / cluster-robust / AR / wild bootstrap / permutation>
WEAK-IV / TWFE / POLY-ORDER RED FLAGS: <list or "none">
NEXT STEP: <what to run or fix next; if the gate passes, robustness checks>
```

Then a short plain-language summary for the student: what the design can and cannot claim.

## Limits of the phone version

The original ran estimators through a connected statistics tool server (StatsPAI) and pointed to repository templates in Stata, R and Python. This version explains and checks the design in the chat, writes code the student can run in Stata, or in R or Python on Google Colab, and interprets the output the student pastes back. It cannot run the estimations itself unless the chat's code tool has the needed packages.
