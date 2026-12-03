# Evidence synthesis and specialised analyses

These analyses mostly need R packages. Write the R code for the student to run (Google Colab offers
an R runtime in the browser, or posit.cloud), then interpret the pasted output. Never produce pooled
estimates without running code on the student's extracted study data.

## 1. Pairwise meta-analysis

- R `meta` / `metafor`. `metabin()` for binary outcomes (OR/RR); `metacont()` for means and SDs
  (MD/SMD); `metagen()` when only estimates and SEs are reported.
- Random effects: `method.tau = "REML"` (or `"PM"` if REML fails; not DL), with
  `method.random.ci = "HK"` and `adhoc.hakn.ci = "se"` (plain Hartung-Knapp can give a CI narrower
  than the common-effect CI when τ² = 0). Report the classic Wald CI as a sensitivity analysis and
  name the estimator.
- Ratio measures are pooled on the log scale and back-transformed; never exponentiate a difference.
- Rare events (< 1% or zero-event arms): Peto, Mantel-Haenszel without continuity correction, or
  `method = "GLMM"`.
- Use current argument names (`common`, not `comb.fixed`; `method.random.ci`, not `hakn`).
- Heterogeneity: I², Q, τ² and a **95% prediction interval**.
- Forest plot; funnel plot plus a measure-matched asymmetry test only when k ≥ 10 studies: OR →
  Harbord or Peters; RR → Peters; SMD → Pustejovsky; MD → Egger. Asymmetry means small-study
  effects (publication bias is one possible cause); trim-and-fill is a sensitivity analysis only.
- Leave-one-out (`metainf()`); subgroups `update(res, subgroup = var)`.

## 2. Single-arm pooled proportion

- `metaprop(event, n, sm = "PLOGIT", method = "GLMM", method.ci = "CP", prediction = TRUE)`; report
  the crude rate beside the pooled one, τ² on the logit scale and the prediction interval.
- **No Egger or Begg test** for proportions: the SE depends on the proportion, so the funnel is
  asymmetric without any bias. A funnel plot is descriptive only.
- Per-patient, per-lesion and per-session proportions are different estimands; pool separately.
  Lesions within a patient are not independent trials; use cluster-adjusted estimates.

## 3. Diagnostic test accuracy (DTA) meta-analysis

- **Bivariate model** (Reitsma; R `mada::reitsma()`), not separate pooling of Se and Sp. With zero
  cells, a bivariate binomial GLMM (`lme4::glmer`) as primary.
- Outputs: pooled Se and Sp (95% CI); LR+, LR− and DOR derived from the bivariate fit; SROC curve
  with confidence and **prediction** regions (`plot(fit, predict = TRUE)`).
- Heterogeneity: between-study SDs of logit(Se) and logit(FPR), their correlation, and the
  prediction region; not univariate I². A correlation of ±1 or SD near 0 is a boundary fit.
- Threshold effect: from the SROC plot and Se-FPR correlation; a non-significant Spearman test
  does not exclude it.
- Paired forest plots (`mada::forest(madad(data), type = "sens")` and `"spec"`).
- Publication bias: **Deeks' funnel test** (k ≥ 10), not Egger:
  `metabias(metabin(TP, TP + FN, FP, FP + TN, sm = "DOR"), method.bias = "Deeks")`.
- Fewer than 10 studies: the bivariate model may not converge; consider narrative synthesis.
- Quality tools: QUADAS-3 (or QUADAS-2) for DTA, RoB 2 for RCTs, ROBINS-I for non-randomised
  interventions, NOS for observational; use each tool's own judgement labels.
- Study-characteristics table columns: Author/Year, Country, Design, N, Population, Index test,
  Reference standard, Quality/risk of bias.

## 4. Network meta-analysis (NMA, 3+ treatments)

- **Transitivity** (effect modifiers similar across comparisons): assess and report with tables or
  box plots; it is a judgment, no test replaces it.
- **Consistency**: global (design-by-treatment) and local (node-splitting). A star network with no
  closed loops cannot be checked; say so.
- Network plot (node size ∝ sample, edge thickness ∝ trials); global τ².
- **Ranking (SUCRA, P-scores) is not a superiority test**: show it with a league table of effects,
  intervals and certainty; never "X is best" from SUCRA alone. Set `small.values` correctly
  ("desirable" when smaller is better) or the ranking reverses.
- Certainty per estimate with CINeMA or GRADE-NMA; downgrade indirect-only comparisons.
- Component NMA assumes additive component effects; state and check it.
- Report to PRISMA-NMA.

```r
library(netmeta)
nm <- netmeta(TE, seTE, treat1, treat2, studlab, data = d, sm = "OR", common = FALSE)
netsplit(nm); decomp.design(nm); netrank(nm, small.values = "desirable")
```

## 5. Health economic evaluation

- Types: cost-effectiveness (natural units), **cost-utility** (QALYs, quality-adjusted life years),
  cost-benefit, cost-minimisation (only with demonstrated equivalence), budget impact.
- ICER = ΔC / ΔE (extra cost per extra unit of health). With 3+ options, remove dominated and
  extended-dominated options and compute ICERs along the efficient frontier.
- Net benefit at willingness-to-pay λ: INMB = λΔE − ΔC; INHB = ΔE − ΔC/λ.
- QALY = time × utility (0 = dead, 1 = full health) from a named instrument (EQ-5D, SF-6D, HUI) and
  country value set.
- State and justify: perspective (payer vs societal), time horizon (lifetime for chronic disease),
  discount rate for costs and outcomes (commonly 3–3.5%), unit costs and quantities separately with
  currency and price year, model structure (decision tree, Markov with cycle length and half-cycle
  correction, simulation).
- Uncertainty: one-way and tornado diagrams; scenario analyses; **probabilistic sensitivity
  analysis** (beta for probabilities and utilities, gamma or log-normal for costs, Dirichlet for
  transition sets), cost-effectiveness plane and **acceptability curve**; optional value of
  information. Report net benefit with uncertainty, not a bare ICER.
- Report to CHEERS 2022; make "cost-effective" conditional on the stated threshold.

## 6. Mendelian randomization (MR)

Genetic variants used as instruments for an exposure.
- Three assumptions: **relevance** (report F-statistic and R²; mean F well above 10), **independence**
  (ancestry-matched data, principal components), **exclusion restriction** (no horizontal
  pleiotropy; addressed by sensitivity methods).
- Instruments: P < 5 × 10⁻⁸, LD clumping (e.g. r² < 0.001, 10 Mb), harmonise effect alleles (an
  error flips the sign), handle palindromic SNPs; select instruments in a GWAS independent of the
  one estimating their effect (winner's curse).
- Prespecify IVW (random effects) as primary **and** MR-Egger (intercept tests directional
  pleiotropy), weighted median, weighted mode, MR-PRESSO; Cochran's Q; leave-one-out. Robustness =
  agreement across methods.
- Reverse causation: Steiger filtering or bidirectional MR. Report sample overlap and ancestry.
- MVMR: conditional F. Drug-target MR: colocalisation, positive control. Non-linear MR shapes can be
  artefacts.
- Interpret as a lifelong genetic-proxy effect direction, not an intervention size. Report to STROBE-MR.

## 7. Polygenic risk scores (PRS)

- Discovery and target samples independent; cite the PGS Catalog ID or document weights, build and
  alignment; tune on a separate set and evaluate out of sample.
- **Report performance separately per ancestry**; do not transfer a European-derived score without
  validation.
- OR/HR per SD with CI; quantile groups with absolute risk; C-statistic with CI **and** calibration
  in the target population.
- Clinical claims need **added value over the guideline clinical model** (ΔC with CI, net benefit;
  see diagnostic-and-prediction.md), and screening claims need detection rate at a fixed
  false-positive rate. Prevalent case-control data overstate prediction of incident disease.

## 8. Burden of disease, decomposition, trends, forecasting

- Add one analytic layer: decomposition (Das Gupta: population growth vs ageing vs rate change),
  attribution (population-attributable fraction against a theoretical minimum-risk exposure),
  trend break (joinpoint, average annual percent change before and after a datable event),
  forecasting (age-period-cohort projection with back-testing), life-expectancy decomposition
  (Arriaga).
- PAF = Σ P(exposure level)(RR − 1) / [1 + Σ P(exposure level)(RR − 1)]; attributable burden =
  PAF × total burden; avoid double counting through mediators.
- Model-based estimates carry **uncertainty intervals** from the 2.5th–97.5th percentiles of
  simulation draws propagated through every step; never translate a UI into P-value language.
- APC per segment = 100(exp(slope) − 1) on a log-linear model; AAPC = length-weighted average.
- Back-test forecasts (hold out the last years, forecast them, report accuracy).
- These are descriptive or associational unless a causal design is in place. Report to GATHER.
