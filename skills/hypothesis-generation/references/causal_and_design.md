# Causal claims, design patterns and review criteria

## Five kinds of target

- **Descriptive**: what is the pattern or distribution?
- **Associational**: how do measured variables vary together in these data?
- **Predictive**: how well does information predict an outcome in a target setting?
- **Causal**: what would differ under a specified intervention or exposure?
- **Mechanistic**: through which process would that causal change happen?

A model can predict well without identifying a cause. A randomized experiment can identify an effect without establishing the full mechanism.

## Defining a causal estimand

State, before choosing a method: population or system; intervention or exposure; comparator; outcome and how it is measured; time horizon; population summary (mean difference, risk ratio...); how events after assignment are handled (e.g. dropping out, taking another treatment); and whether the intervention is well defined (are there different "versions" of it?). The estimand is the target, the estimator is the method, the estimate is the number.

Causal effects compare what would happen to the same units under different conditions, but we only ever see one condition per unit, so identification depends on design and assumptions. For observational data state: the design logic (what randomized trial would this imitate?); a well-defined intervention; no unmeasured confounding (exchangeability); positivity (every kind of unit could have received either condition); no interference between units; measurement and missing-data assumptions. Never write "controlled for confounding" as if adjustment proves there is none left.

## Bias pathways

- **Confounding**: a common cause of exposure and outcome. Address by randomization where ethical and possible, restriction, matching, measuring and adjusting justified common causes, negative controls, sensitivity analysis, or combining different designs. Risks: unmeasured confounders; coarse categories leaving residual confounding; adjusting for mediators, colliders or instruments by mistake.
- **Selection bias**: who gets into the sample, stays in it, or has outcomes recorded depends on causes of exposure and outcome. Record eligibility, participation, exclusions, drop-out, complete-case restrictions.
- **Collider bias**: a collider is a common effect of two variables. Restricting to it (only hospital patients, only people who were tested, only survivors) can create a link that is not causal. More covariates are not automatically better.
- **Reverse causation**: the outcome (or its early signs) influences the exposure. Measuring both at the same time says little about direction; use timing, lagged measures, new cases, interventions or explicitly bidirectional candidates.
- **Measurement bias**: errors can shrink or inflate estimates, differ between groups, create fake interactions, and distort adjustment. Measurement planning is part of causal design.

Roles: a **mediator** lies on the causal path (adjusting for it changes the question to a direct effect); an **effect modifier** changes the size of an effect across groups; a **confounder** is defined relative to the specific causal question.

Negative controls: a negative-control **exposure** should not cause the outcome but should share the bias pathways; a negative-control **outcome** should not be caused by the exposure (by any pathway) but should share the biases. Specify why the mechanism cannot operate, which biases are shared, the expected result, and what failure would mean.

## Claim language

- Associational: "was associated with", "co-varied with", "predicted in the evaluated data", "the adjusted association". State design, population, timing, effect measure, uncertainty and limitations.
- Causal verbs only with an explicit estimand, stated design logic, visible assumptions and sensitivity, and addressed bias risks. For observational work, "estimated causal effect under the stated assumptions" is often the honest wording.
- Mechanistic: separate direct evidence for process steps, intermediate measurements, perturbation and rescue evidence, time order, and mere plausibility or analogy. An effect of an intervention does not by itself confirm the pathway.

## Design patterns

Link every test: candidate, mechanism, prediction, observable, measurement, design, analysis, interpretation. Choose the design that can tell candidates apart, not the one that is familiar.

Every design states: system and target population; experimental unit and analysis unit; sampling; interventions and comparators; allocation, randomization, concealment, masking; outcomes, timing, quality control; controls; inclusion, exclusion, drop-out and stopping; sample-size or precision rationale; analysis IDs; gates; replication plan.

**Experimental**
- *Randomized intervention*: check allocation sequence and concealment, adherence and contamination, masking of participants and assessors, the primary estimand, missing outcomes. Randomization does not fix measurement bias, non-adherence, post-randomization selection or poor generalizability.
- *Factorial*: check what an interaction means and on what scale, precision for interactions (not just main effects), safety of combined conditions, multiple comparisons.
- *Within-subject or crossover*: check period and order effects, washout, learning over time, missing periods, reversibility.
- *Perturbation and rescue* (switch something off, then restore it): check specificity and off-target effects, that the manipulation worked, time order, independent perturbations and measurements, controls. A rescue can still have non-specific explanations.
- *Time course*: check that sampling times suit the process, independent versus repeated units, baseline trends, measurement stability, multiple time points, feedback and reverse causation.

**Observational**
- *Cross-sectional* (one point in time): prevalence and associations; usually cannot show direction.
- *Cohort or longitudinal*: shows measured time order and new cases; does not remove confounding. Check time zero, changing exposures, drop-out, competing events.
- *Case-control*: efficient for rare outcomes; check how controls were sampled, recall of exposure, selection.
- *Natural or quasi-experiment*: can strengthen causal claims if the assignment mechanism is credible; check its assumptions (e.g. parallel trends), spillovers, placebo tests. The label alone does not establish identification.

**Computational**
- *Simulation*: shows consequences of a model's assumptions, not that the model describes nature. Record the data-generating process, parameter ranges, seeds and versions.
- *Predictive model evaluation*: separate prediction from causation; check leakage, independent train/tune/test splits, calibration, subgroup performance, external validation.
- *Secondary data*: record provenance, version and what was already analysed; do not generate and confirm a hypothesis on the same data.

**Controls**: positive (a known response, shows the method can detect an effect); procedural (same handling without the active part); negative (mechanism cannot act, biases can); a "no-treatment" comparator is useful but is not the same as a negative control.

**Sample size**: no universal minimum. Base it on the primary estimand, the smallest effect or precision of interest, expected variability, allocation ratio, expected drop-out, multiplicity, and feasibility; report assumptions and how sensitive the answer is to them. Pilot data are often too unstable for planning effect sizes.

**Multiplicity**: list every hypothesis, outcome, time point, subgroup, model and interim look. Pre-specify a strategy (family-wise control, false discovery rate, hierarchical testing, or clearly labelled exploratory analysis). Never report only the favourable analyses.

**Missing data and deviations**: record missingness by variable, time and group, reasons, primary handling, assumptions and sensitivity analyses. Complete-case analysis is not automatically unbiased.

## Review criteria (no scores, no ranking)

For each criterion record the reasoning, uncertainty, sources, reviewer and date, and any revision needed.

Question level:
- **Feasibility**: data, equipment, skills, time; correct unit without pseudoreplication; enough precision; approvals realistically available; would a pilot test feasibility rather than the hypothesis?
- **Interest and relevance**: what decision or understanding could the answer inform? Is the effort proportionate?
- **Novelty**: a separate evidence claim needing a documented search; "not located within the documented search boundary" is the most a quick search supports.
- **Ethics**: people, animals, environment, privacy, biosafety; is there a less burdensome way to answer it? Are approvals in place before starting?

Hypothesis level:
- **Clarity**: a proposition, not an observation or question; population, conditions, variables, direction and timeframe explicit; mechanism kept separate; no vague escape clauses.
- **Testability**: observables and measurements exist; at least one prediction made in advance; a feasible design.
- **Falsifiability**: what result would be incompatible? Could it explain any outcome after the fact? A null result can be uninformative because of low precision, a failed manipulation or an insensitive measure; record these possibilities first.
- **Discriminability**: which rival predicts a different pattern, and is the difference bigger than measurement uncertainty? What result supports neither?
- **Mechanistic adequacy**: entities, activities, order, context; measurable intermediate steps; could a simpler bias or measurement explanation produce the observation? More detail is not more evidence.
- **Boundary conditions**: where, when and for whom it should apply; what is out of scope.
- **Assumptions**: scientific, measurement, design, statistical and practical, each marked testable, partly checkable or untestable with available data.
- **Evidence alignment**: the exact claim each source bears on; direct versus indirect; include challenging and null evidence; prestige or citation counts are not appraisal.
- **Uncertainty**: direction, size and interval kept separate; unknown alternatives visible; conclusions calibrated.

Prediction level: ID and parent; conditions; observable and measurement; expected pattern, direction and timing; rival and its expected pattern; falsifier; indeterminate outcome; linked analysis; assumptions.
