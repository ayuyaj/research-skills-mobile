# Paper-Type Lenses

Pick one primary lens by how the paper's argument and evidence work (not by its subject). Add one secondary lens only when a second contribution has substantial independent evidence that would otherwise go unchecked. Default: `methods`.

- `methods`: algorithm, model, tool, framework or system.
- `discovery`: empirical discovery or biological/physical mechanism.
- `resource`: dataset, benchmark, atlas, database or community resource.
- `clinical`: patient, population, diagnostic, prognostic or intervention study.
- `materials`: material design, synthesis, characterization or engineering performance.
- `review`: review, perspective, commentary or meta-analysis.

Keep all 16 section headings regardless of lens, but adapt their content: a review may have no modules or ablations; a theory paper may have no dataset; a clinical paper may have no component-removal study. Use `Not applicable` with a reason rather than forcing a methods template on every paper. The primary lens drives the card; the secondary lens adds missing checks without duplicating the card.

## Methods / algorithm / system

Focus: the problem-to-solution chain.

- Reconstruct inputs, outputs, modules, training requirements, external tools, feedback loops and cost at use time.
- Separate the core insight from the implementation bundle.
- Map each ablation to one component; check that the comparison changes only that component.
- Check baseline fairness, backbone parity (same underlying model for all compared methods), data leakage (test data seeping into training), compute budget, oracle inputs and whether it runs end to end.
- Treat a component's intended role as an author claim until an isolation experiment supports it.
- Section 16: ideas that change a specific assumption, mechanism or bottleneck, with a budget-fair validation.
- If a dataset drives much of the gain, add the `resource` lens.

## Discovery / mechanism

Focus: the question-to-evidence chain.

- Identify the observation, the causal or mechanistic claim, interventions, controls, replication and alternative explanations.
- Separate association, necessity, sufficiency and mechanism.
- Map each figure to how it narrows down the proposed mechanism.
- Check biological or physical scale, limits of the model system, order of events in time, measurement validity and independent replication.
- Do not infer causation from correlation, or a mechanism from an observed trait alone.
- Section 16: experiments that discriminate between competing explanations.

## Resource / dataset / benchmark

Focus: the construction-to-validation chain. Also used as a secondary lens when a methods paper's new dataset drives its results.

- Describe collection, inclusion and exclusion, annotation, preprocessing, splits, licensing, access and intended use.
- Analyse representativeness, missing data, label quality, contamination, leakage, demographic or domain coverage and update policy.
- Separate evidence that the resource is large from evidence that it is useful, valid and generalizable.
- Check what the benchmark rewards and whether its metric measures the claimed capability.
- Treat downstream model improvements as conditional on the evaluation design.
- Section 16: validation, extension, stress-test or governance ideas with measurable criteria.

## Clinical / population

Focus: the design-to-inference chain.

- Record population, setting, enrolment, exposure or intervention, comparator, outcomes, follow-up, missing data and analysis set.
- Distinguish pre-specified from exploratory outcomes, and relative from absolute effects.
- Check randomization, blinding, confounding, multiple comparisons, calibration, external validation, drop-out, adverse events and clinical relevance.
- Separate statistical significance from effect size and practical benefit.
- Do not generalize beyond the studied population, or turn an observational association into a causal effect.
- Section 16: ethically feasible validation, naming the target population.

## Materials / chemistry / engineering

Focus: the design-to-performance and property-to-mechanism chains.

- Record composition, synthesis or fabrication, processing conditions, characterization, operating environment and comparator.
- Link structure, property, mechanism and performance without skipping evidential steps.
- Check batch-to-batch variation, measurement uncertainty, durability, scale-up, realistic conditions and how performance metrics are normalized.
- Distinguish a demonstrated mechanism from an after-the-fact interpretation.
- Compare against fair state-of-the-art baselines under matched conditions.
- Section 16: mechanism-discriminating or scale-up experiments with failure criteria.

## Review / perspective / meta-analysis

Focus: the evidence-map chain.

- Identify scope, search or selection method, inclusion and exclusion rules, taxonomy (how the field is classified), synthesis method and intended contribution.
- For systematic reviews or meta-analyses: protocol, heterogeneity (how much studies disagree), risk of bias, publication bias and sensitivity analysis.
- For narrative reviews or perspectives: separate evidence synthesis from the authors' framing and advocacy.
- Replace module and ablation questions with taxonomy robustness, coverage, counterexamples and omitted literatures.
- Do not treat the number of citations as evidence quality.
- Section 16: questions from unresolved disagreements, missing comparisons or thinly covered evidence, not invented system modules.
