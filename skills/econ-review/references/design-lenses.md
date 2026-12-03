# Design lenses, inference, exhibits and conditional audits

Load only what the claim-to-burden map activates. These are candidate prompts, not mandatory checklists. A hybrid paper may need several.

## Design presets

- **Empirical causal and experimental:** reconstruct treatment, outcome, unit, timing, population, estimand, assignment, counterfactual, interference, anticipation, compliance, attrition, measurement, selection, and the uncertainty level implied by assignment and sampling. List every control and ask whether treatment could move it: a post-treatment or mediator control is a "bad control", and reading its coefficient (or the change in the treatment coefficient when it is added) as mechanism evidence needs its own design. Check which comparison units exist at each date: if every unit is eventually treated, there are no never-treated controls.
- **Descriptive, measurement, forecasting:** population and measurement target; frame, coverage, missingness, linkage, classification, revisions; index algebra and weights; validation benchmark; for forecasts, target, horizon, information set, loss and out-of-sample design. Audit construct validity, denominators, changing weights, index bases and chaining, look-ahead, and policy or mechanism language that outruns description.
- **Prediction and machine learning:** target, horizon, information at prediction date, train/tune/test split, preprocessing learned within each split, benchmark, loss, calibration, deployment population, how predictions enter decisions. Audit leakage, reuse of the test set, temporal or group dependence across splits, tuning on the holdout, imbalance, thresholds, distribution shift. Keep predictive performance separate from causal or policy claims.
- **Institutional, historical, archival, qualitative:** source universe, provenance, survival and access, case and document selection, chronology, coding rules, silent records, the inferential move to the economic claim. Audit source criticism, selection on survival, contemporaneous vs retrospective accounts, corroboration from sources with different failure modes, contrary evidence, and whether a case shows existence, plausibility, typicality or a broader causal claim. Do not impose sampling inference or a fixed source count.
- **Evidence synthesis and meta-analysis:** question, search universe and dates, inclusion rules, screening and coding, effect-size harmonization, dependence among estimates, synthesis model. Audit selective inclusion, duplicated samples, publication selection, incompatible outcomes, heterogeneity, weighting.
- **Structural and quantitative:** primitives, timing, information, equilibrium, parameter-to-moment links, calibration vs estimation, targeted vs untargeted moments, solution method, counterfactual, welfare criterion. Audit identification rather than fit, functional-form and calibration sensitivity, numerical stability, equilibrium selection, untargeted validation; trace welfare numbers to formulas, inputs and baselines.
- **Formal theory:** primitives, actions, timing, information, beliefs, solution concept, existence, assumptions, proof dependencies, domains, formal-to-verbal mapping. Audit logical validity, hidden assumptions, existence and selection, limit or expectation interchange, local vs global scope, circular mechanisms, results built into assumptions. Crosswalk assumptions to proof steps; check degeneracies, ties, zero denominators when the mathematics calls for it.
- **Macro and dynamic equilibrium:** states, stocks, flows, accounting, timing, expectations, market clearing, steady state, transition, determinacy, shocks and policy rules, units and horizon, filtering, solution method, impulse responses, welfare, what counterfactuals hold fixed. An accounting decomposition is not causal; an impulse response needs its shock, sign, units, horizon, information set and uncertainty.
- **Mixed:** check the bridges: which proposition motivates which specification, which data object disciplines which parameter, whether signs, margins, populations and units align.

## Difference-in-differences (DiD) lens

Record first: target estimand (often the ATT, average treatment effect on the treated) and its aggregation; cohorts, timing, reversals, anticipation, spillovers; comparison units at each event time; the parallel-trends condition and covariates; estimator, weights, base period, event window; inference level.

- **DID-01 Estimand, comparisons and estimator agree** (multiple periods or cohorts): which units are controls, how cohort-time effects are aggregated, whether already-treated units serve as controls; whether heterogeneous or dynamic effects make the coefficient differ from the target. A conventional two-way fixed effects (TWFE) coefficient is not automatically invalid; show the material problem for this design. With universal rollout, there is no never-treated group: never recommend never-treated controls, and ask how later horizons are identified once the last cohort is treated.
- **DID-02 Parallel trends and anticipation:** institutional argument, pre-period dynamics, composition, differential shocks. Insignificant pre-period coefficients are neither proof nor failure; consider power. Sensitivity analysis is useful when the data have informative pre-periods.
- **DID-03 Conditioning and sample stability:** are controls predetermined? Does treatment affect observation or group membership? Time-varying controls that treatment can move are bad controls.
- **DID-04 Dynamic presentation:** base period, omitted leads and lags, cohort composition by event time, simultaneous confidence needs. Without never-treated units, a fully dynamic specification with unit and period fixed effects is not identified (a linear trend in event time is absorbed) and needs an extra normalization or binning, which must be stated and justified; trimming the window does not fix it.
- **DID-05 Inference:** clustering level from the design, number and balance of clusters and treated clusters, serial correlation. No universal cluster-count cutoff.
- Do not: call negative weights material without showing they apply; treat pre-trends as automatic failure; prescribe a software package; require every modern estimator.

## Instrumental variables (IV) lens

Record: instrument construction and variation; endogenous variables, first stage, reduced form; target parameter and population; just- or over-identification; exogeneity argument; exclusion channels; monotonicity; error structure and weak-instrument procedure.

- **IV-01** The instrument identifies the claimed object: who changes treatment because of the instrument (a local effect), and does the policy claim apply to them?
- **IV-02** Relevance and inference: inspect the first-stage object appropriate to the model, not only a printed F statistic. "F > 10" or "F > 104.7" are not universal rules (104.7 concerns conventional 5% t-ratio inference with a single instrument). Consider weak-instrument-robust inference (e.g. Anderson–Rubin) where supported.
- **IV-03** Independence and exclusion: name the strongest direct channel, common cause or selection mechanism. Placebos, balance and over-identification tests can challenge specific violations but do not prove exclusion.
- **IV-04** Monotonicity and interpretation: are defiers plausible? Heterogeneous first stages alone do not show failure.
- **IV-05** Many instruments or several endogenous variables: only when triggered.

## Regression discontinuity (RDD) lens

Record: running variable, cutoff, assignment rule, treatment jump; sharp, fuzzy or kink; estimand at the cutoff; support, mass points, heaping; bandwidth, kernel, polynomial order, bias correction, uncertainty method; institutional basis for no precise manipulation.

- **RD-01** The cutoff generates the claimed local comparison; interpretation stays local (fuzzy RD is IV-like).
- **RD-02** Continuity and sorting: can agents manipulate the running variable precisely? A density test is one piece of evidence, not proof.
- **RD-03** Estimation: local polynomials with robust bias-corrected inference when assumptions fit; global high-order polynomials driving the result are a serious risk.
- **RD-04** Visual and sensitivity evidence: RD plot, raw support, estimates across reasonable bandwidths and orders.
- **RD-05** Placebo cutoffs, covariate continuity or donut designs only when they target a credible threat. Discrete running variables need design-specific uncertainty.

## Inference audit (whenever there is sampling, assignment, dependence, simulation or posterior uncertainty)

| Fact | Check |
|---|---|
| Dependence within groups, time, space, networks | Reconstruct assignment and sampling level before judging the standard errors |
| Few clusters or few treated clusters | Report counts and size concentration; small-sample corrections or a suitable bootstrap; no fixed cutoff |
| Persistent outcomes over time | Is serial correlation reflected in the variance? |
| Many outcomes, arms, subgroups, horizons, specifications | Define confirmatory families; familywise or false-discovery control where joint claims are made; label exploratory results |
| Treatment affects who is observed (attrition, survival, employment) | Compare observation rates by arm; define the observed-sample estimand; bounds only if their assumptions fit |
| Claims about a population broader than the sample | Separate sample and target estimands; otherwise narrow the claim |
| Randomized estimates with covariates | Prespecified, pre-treatment adjustment set; no post-treatment adjustment |
| Low power or significance-selected estimates | Ask for a design-based minimum detectable effect; a null is not evidence of absence without an equivalence region |
| Clustering of p-values near thresholds | Only with a complete, comparable set of tests; a diagnostic, never proof of manipulation |
| Robustness argued from coefficient stability | Make the selection-on-observables sensitivity explicit (e.g. Oster); conventional parameter values are scenarios, not pass/fail |
| Known random assignment | Prefer inference that respects the actual assignment mechanism |
| Structural, simulation or Bayesian uncertainty | Simulation error, tolerances, posterior interval definition, prior sensitivity; do not conflate sampling and model uncertainty |

## Table audit (each table separately)

Inspect the rendered table (the page image), not only extracted text; never admit a blank-cell, shifted-row or symbol finding from extracted text alone. Check: numbering, titles, panel and continuation labels; row and column alignment and counts; completeness and all statistics the notes promise; units, transformations, normalization, sign conventions; sample, denominator, weights, missingness; uncertainty definition, clustering, stars, multiplicity language; abbreviations and labels; consistency of repeated objects across tables; checkable identities, totals, differences; match with the prose, abstract and conclusion. Check that prose references to columns, rows and panels match the table's actual size. Distinguish a visible defect, an internally inconsistent calculation, an untraceable calculation and something that cannot be assessed; only the first two justify categorical error language.

## Figure audit (each figure separately)

Confirm the figure's identity (label, caption, axis text). Read: plotted object, population, comparison, horizon; axes, scales, units, transformations, baselines, sign convention; panels, series, legend, reference lines; uncertainty (pointwise or simultaneous); truncated, log or dual axes, smoothing, binning; legibility (font size, contrast, overlap, colour-only coding). Reconcile figure, caption, text and analytical object: numbers and directions, object and population, whether prose describes the full path fairly, whether the caption is self-contained, whether the figure supports the claimed mechanism or robustness. If an image is too low-resolution to read, say so and do not criticize its content.

## Research integrity and governance (only when facts trigger it)

Triggers: human participants, surveys, experiments, deception, sensitive topics; personal, confidential or restricted data; registrations the paper says govern the analysis; third-party data or reuse rights; funding, sponsor role or conflicts. Search the whole paper before calling anything missing. Classify: documented and claim-bounded; disclosure needed; claims or sharing promises exceed governance; bounded; not applicable. Never infer misconduct or intent from missing prose. Registration is not universal; transparent deviations are not automatically defects. Genuine, disclosed data restrictions are not a criticism.

## Code and replication (when the student supplies code)

Read code only; it is not run here. Inventory the README, data statement, environment files, entry points, paths, manual steps and the code producing each headline exhibit; check that the implementation matches the stated sample, estimand, units and labels. Static reading can show that a step appears to be implemented; it cannot show that the code runs or that results reproduce. If the student runs it elsewhere and pastes output, classify: reproduced; reproduced with documented variation; package failure; result mismatch; bounded. A failed run is not automatically a scientific error. When an economics venue is named or data availability is asserted, check the data availability statement against the Data and Code Availability Standard (DCAS).
