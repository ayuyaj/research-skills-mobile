---
name: medsci-design-study
description: Reviews the design of a medical or medical-AI study before analysis or writing, checking the research question, analysis unit, index date, cohort logic, information leakage, reference standard, comparator, validation strategy, confounding control and reporting-guideline fit, and recommends the smallest fixes. Use when the student shares a study plan, protocol, project proposal or draft methods for a clinical, epidemiological, radiology or medical AI study and wants to know whether the design is valid.
license: MIT
---

# Medical Study Design Review

Checks whether a planned medical or health-AI study can actually answer its question, before any data are analysed. It finds the design problems that make results misleading (such as "leakage", where information about the answer sneaks into the inputs) and suggests the smallest change that fixes each one.

## What to give me

- The study description: a protocol, proposal, draft Methods, slides, a table of variables, or notes (pasted, attached, or photographed).
- If not already clear from that: the research question, who is in the study, what is measured and when, and what result the student hopes to show.

If key parts are missing, ask for them one at a time, starting with the research question.

## How to work

Explain the reasoning behind each step so the student learns how to judge a study design, and let the student make the key choices (which fix to take, how to narrow the claim).

**Citations and definitions.** Cite a source only if it has been confirmed in this chat (if web search is available, use it to confirm the DOI or PubMed ID); otherwise mark it `[UNVERIFIED - NEEDS MANUAL CHECK]`. Never invent a clinical definition, diagnostic criterion or guideline recommendation: flag any unconfirmed one `[VERIFY]` and ask the student.

### Core review questions (always inspect)

1. The exact research question.
2. The **analysis unit**: patient, lesion, exam, study, imaging phase, report.
3. The **index date** or decision point (the moment a prediction or decision is made).
4. How inclusion and exclusion criteria are applied.
5. Any **information leakage**.
6. The **reference standard** (how the "true answer" is decided) or endpoint definition.
7. A clinically meaningful **comparator** (what the new method is compared against).
8. The **validation strategy**.
9. The uncertainty reporting required (confidence intervals and similar).
10. The best-fitting **reporting guideline**.
11. Whether exposure, outcome and covariate **definitions come from the literature** or were invented from the data dictionary. If invented, recommend grounding them in published definitions before writing the Methods.

### Phase 1: Reconstruct the study

Extract: the clinical problem, intended use, population, inputs, outputs, outcome definition, and when each variable becomes available.

**Gate:** present the reconstructed summary (question, analysis unit, intended use) and ask the student to confirm it before continuing. A wrong reconstruction misdirects the whole review.

### Phase 2: Check structural validity

Read a reference file only when its condition holds:

| File | Read it when |
|---|---|
| [references/dag_adjustment.md](references/dag_adjustment.md) | confounding control needs an explicit adjustment set (includes the in-chat adjustment-set check) |
| [references/target_trial_emulation.md](references/target_trial_emulation.md) | the design emulates a target trial (a causal comparison from routine data) |
| [references/reader_elicitation_design.md](references/reader_elicitation_design.md) | the study collects expert ratings: reader study, annotation panel, AI-output evaluation |
| [references/venue_accept_recipe.md](references/venue_accept_recipe.md) | a clinical deep-learning or AI-validation study must decide which journal tier its achievable design can reach, and the one design move that reaches the tier above |
| [references/ai_model_comparator_designs.md](references/ai_model_comparator_designs.md) | the model combines, adapts or fine-tunes existing models; or several models are compared head-to-head; or a segmentation model is claimed to be clinically usable |

**A. Analysis unit.** Look for mismatches: a patient-level claim from lesion-level analysis; an exam-level split with the same patient in both training and test data; imaging phases treated as independent samples.

**B. Leakage.** Look for:
- post-operative features used for a pre-operative prediction;
- normalisation or thresholding done before the data split (the test data then influenced the training);
- repeated exams of the same patient across training and test sets;
- reader annotations derived from outcome information;
- **input-text contamination in NLP/LLM extraction tasks**: if the input includes clinical history, indication, impression, prior diagnosis or referral text, check it does not name or strongly imply the target label. If it does, the task is information retrieval under label leakage, not inference: redesign the input mask, add a sensitivity analysis without those fields, or reframe the claim;
- **construct dependence** (a predictor that is part of the outcome's definition): (i) an input that computes the outcome (fasting insulin and glucose when the outcome is HOMA-IR), or (ii) a near-circular composite of the outcome's components. Test: "Could this predictor be derived, in whole or part, from the outcome's definition or the same measurement?" If yes, exclude it, or keep it only as a labelled calibration probe.

**C. Reference standard.** Who established the ground truth, when, whether they were blinded, and whether only a subset had gold-standard verification. Then:
- **Construct vs nominal definition.** Restate each construct's definition and confirm every included case meets it. An "incidentaloma" defined as an *indeterminate* finding must not include obvious cancers; a label that overshoots its definition inflates the cohort and lowers agreement (κ, kappa: a chance-corrected agreement score).
- **Per-category concordance.** Report agreement with the reference standard for each flag category, not only overall. A category where most flags (e.g. ~86%) miss the reference standard is measuring something else.
- **Definitions match word for word.** The Methods definitions must match the study's variable-definition table exactly, and a blinded re-classification form must quote the protocol's definition exactly. A paraphrase on the form is a known cause of low κ that reflects a definition mismatch, not real disagreement.

**D. Validation.** Classify as: apparent only (tested on the training data), internal split, cross-validation, temporal, external, or multi-centre external.

**E. Reader and expert-rating studies.** Read [references/reader_elicitation_design.md](references/reader_elicitation_design.md) before data collection. The ceiling on how convincing a reader or perceptual AI study can be is fixed at design time by its comparator, estimand and reader group; good execution cannot lift it. For an AI-versus-human-expert benchmark, also define each arm precisely, decide whether outputs are judged by humans or an AI judge and how disagreements are settled, and fix a structured data-export format before collection.

**F. Time origin and survivorship** (time-to-event, incident or transition models). Check before writing:
- **Time origin for each model.** Each model starts its at-risk clock at the right moment. Watch for **immortal-time bias** (a period in which the event cannot happen, wrongly credited to one group) and **left truncation / delayed entry**.
- **Survivorship in a later ascertainment window.** A "progressor" label that requires *surviving to* a later scan or visit is survivorship-biased; plan a landmark time or an explicit intermediate-state (multistate, illness-death) model.
- **Choice of primary analysis set.** If the primary analysis is not the full cohort, pre-specify why, based on how missingness relates to the outcome. Complete-case regression is unbiased when missingness does not depend on the outcome given the covariates (even if a covariate is missing not at random) and generally biased when it does depend on the outcome, including under MAR (missing at random), where multiple imputation is the usual primary analysis (Hughes et al., Int J Epidemiol 2019; logistic-regression odds ratios are the exception when missingness depends on the outcome alone). Never choose the set for significance.
- A design that cannot yet answer these should say so. But at review stage, a Methods or Limitations admission that it was "not formally assessed" is a **major** problem.

### Phase 3: Clinical framing

Ask whether the comparator and endpoint support the stated claim:
- Is the model better than current practice, or just another model?
- Is the endpoint clinically meaningful? Does performance translate into action?
- **Incremental value.** If the model or marker is said to add value *beyond* an existing tool (a clinical score, a routine test, a baseline model), pre-specify the baseline model built from the predictors already in routine use **and** how added value will be shown: test the new term with a likelihood-ratio (or Wald) test in the development data; report ΔC-index / ΔAUC with a paired CI as the size of the gain, not as a second test (a DeLong test of nested models fitted and evaluated on the same data is invalid; DeLong is for two models frozen before a held-out evaluation); prefer the change in decision-curve net benefit at a pre-specified threshold; use NRI only as a pre-specified categorical NRI reported separately for events and non-events, never the continuous NRI (Kerr et al., Epidemiology 2014). A standalone discrimination number does not support a "beyond X" claim, and the nested comparison cannot be added later without the baseline model.
- **Fine-tuning contribution baseline.** If an NLP/LLM study claims fine-tuning, LoRA, prompt engineering or a multi-agent wrapper improves results, pre-specify a same-backbone zero-shot or few-shot comparator on the identical input, output schema and test split. For imaging models built from existing models, model-vs-model comparisons, and segmentation-usability claims, see [references/ai_model_comparator_designs.md](references/ai_model_comparator_designs.md). A mean Dice score cannot be turned into a usability claim afterwards.
- **Differentiation from a named prior study.** When novelty rests on "study X did not do Y", the full text of X (including supplements) must be read before the design is locked; an abstract reports only part of what was done. Until then, mark the claim `[UNVERIFIED - abstract only]`. If Y is there, revise the claim; if not, the supported wording is "Y was not reported in the article or the supplements we reviewed"; if a supplement could not be obtained, name it and keep the claim unverified. "X did not perform Y" needs evidence of non-performance (an explicit statement or the authors' confirmation).
- **Endpoint–conclusion scope.** Decide up front what kind of conclusion the design can support. A cross-sectional, single-visit or prevalence design cannot support a prognostic or surveillance claim (rescreening interval, progression); that needs longitudinal follow-up. A binary surrogate endpoint (present/absent, >0, dichotomised) supports risk stratification, not a patient-care instruction (defer, withhold or start therapy).
- **Expected direction of the primary result.** Before the primary estimand (the exact quantity to be estimated) is locked, write down for each primary claim the result that would support it (direction of the contrast, or the range for an equivalence claim) and, for a composite outcome, which way each component should move. If that expected result could not show what the study claims, raise it as a design issue now: arithmetic and consistency checks would pass such a primary.

### Phase 4: Reporting fit

Recommend one primary reporting guideline: `TRIPOD+AI` (prediction models), `CLAIM` (AI in medical imaging), `STARD` (diagnostic accuracy), `STROBE` (observational studies; `TARGET` for a target-trial emulation), `PRISMA` (systematic reviews), `CARE` (case reports) or `ARRIVE` (animal research), plus journal-specific additions if needed.

### Frequent failure modes

- **Diagnostic AI:** no clinically relevant comparator; exam-level instead of patient-level split; unclear reference standard; AUROC-only reporting without threshold metrics (sensitivity, specificity at a chosen cut-off).
- **Prognostic modelling:** unclear time zero; immortal-time bias; feature timing mismatch; no calibration (whether predicted risks match observed risks).
- **Retrospective cohort / screening database:**
  - time-zero misalignment (cohort entry ≠ follow-up start) → immortal-time bias;
  - interval-censored outcomes treated as exact → underestimated event times;
  - unacknowledged healthy-volunteer bias → inflated external-validity claims;
  - surveillance bias from unequal follow-up frequency between groups;
  - map each threat to one of the three bias classes (Hernán and Robins): selection bias (who enters), information bias (how things are measured), confounding (what else differs);
  - **comparative or causal question → emulate a target trial**: for treatment A vs B, screening vs none, or drug A vs drug B on routine data, specify the seven components (eligibility, strategies, assignment, **time zero**, outcome, causal contrast, analysis plan) before extraction; see [references/target_trial_emulation.md](references/target_trial_emulation.md);
  - **confounding completeness**: pre-specify the adjustment set from a DAG, not a Table-1 p < 0.05 rule; check the proposed covariates with the in-chat check in [references/dag_adjustment.md](references/dag_adjustment.md) (flags mediator, descendant and collider adjustment and omitted confounders, and proposes a candidate set), then derive the **minimal** set with dagitty; plan an extended-adjustment sensitivity model. Also watch for: over-adjustment; data-driven threshold mining; ignoring survey weights for complex-survey data; a cross-sectional mediation claim (it cannot order X→M→Y in time); a synergy claim tested only on the multiplicative scale (needs the additive scale: RERI, AP or S).
- **Multimodal LLM / report generation:** no clear rubric for clinical correctness; benchmark labels from noisy reports without adjudication; unsupported safety or workflow claims; input text containing the target label; no same-backbone zero-shot/few-shot baseline for a fine-tuning or prompting claim.
- **Imaging meta-analysis:** overlapping cohorts; paired modalities analysed as independent; heterogeneity metrics missing; zero-cell handling unspecified.

### Minimal-fix principle

Recommend the smallest feasible repair first: clarify the claim, narrow the target population, add a limitation statement, add a clinically relevant baseline, re-run one key sensitivity analysis, or define the endpoint more explicitly. Escalate to redesign only when the central claim cannot be defended otherwise. Never mark a design "ready" while uncorrected leakage remains.

### Scope

This review does not compute statistics, write full manuscript prose, fix raw data problems, or replace a formal peer review. When the design is basically sound, the next steps are the analysis plan, a reporting-checklist check after the design is locked, and only then drafting.

## Output

```text
## Study Design Review
Question: ...
Study type: ...
Analysis unit: ...
Index date / prediction timepoint: ...

### Strengths
- ...

### Major validity risks
1. ...
2. ...

### Minimal fixes
- ...

### Reporting fit
- Recommended guideline: ...

### Decision
- Ready for analysis / Needs redesign / Drafting can proceed with limitations
```

When the adjustment-set check was run, add the DAG (as Mermaid), the flag table (covariate, role, verdict, severity) and the candidate set.

## Limits of the phone version

The original came with a Python helper that classified covariates from a DAG file and handed off to other skills in its collection (statistics, variable definitions, reporting checks, self-review). Here the helper's rules are carried out step by step in the chat, the minimal adjustment set is found with dagitty run by the student (Colab or the dagitty.net web tool), and the hand-offs are described as next steps.
