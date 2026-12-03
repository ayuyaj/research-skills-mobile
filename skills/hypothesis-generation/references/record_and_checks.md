# Hypothesis record fields and checklists

These checks test structure, completeness and internal consistency. Passing them never means a hypothesis is true, novel, ethical, safe, feasible or should be selected. Report problems as **errors** (must fix) or **warnings** (point out), with the item ID.

General rules: every ID is unique within its list; every cross-reference points to an ID that exists; dates are real calendar dates written YYYY-MM-DD; all hypotheses have status `candidate` (never `true`, `proven` or `selected`).

## 1. Hypothesis record

| Section | Fields |
|---|---|
| Header | project ID, status (draft), updated on, accountable owner |
| Observation | statement, provenance (where it came from), source IDs, uncertainties |
| Research question | statement, framework (PICO, PECO, other), question type (`descriptive`, `associational`, `predictive`, `causal`, `mechanistic`), population or system, intervention or exposure, comparator, outcome, timeframe |
| Hypotheses | ID (H1...), statement, mechanism, status `candidate`, source IDs, assumptions, boundary conditions, uncertainties, prediction IDs, rival hypothesis IDs |
| Causal estimands | ID (E1...), linked hypotheses, population, intervention or exposure, comparator, outcome, time horizon, population summary (e.g. difference in means), intercurrent-event strategy, identification assumptions |
| Predictions | ID (P1...), hypothesis ID, statement, observable, conditions, expected pattern, falsifier, rival IDs, measurement IDs, analysis IDs |
| Alternative explanations | ID (ALT1...), statement, linked hypotheses, risk types (`confounding`, `selection_bias`, `collider_bias`, `reverse_causation`, `measurement_bias`, `other`), discriminating prediction IDs |
| Null hypotheses | ID (N1...), statement, linked predictions, rejection or compatibility rule |
| Negative controls | ID (NC1...), type, rationale, expected result, what failure would imply, linked predictions |
| Operationalizations | measurement ID, construct, variable, role, definition, instrument or method, unit, timing, population, validity sources, reliability plan, missingness plan, masking, threshold rationale |
| Analysis plan | per analysis: ID, prediction IDs, estimand IDs, analysis population, method, effect measure, uncertainty method, missing-data plan, multiplicity plan, sensitivity analyses, decision rule, `confirmatory` or `exploratory`; plus the HARKing control and deviation-reporting plan |
| Evidence | source IDs, search boundary ID, evidence limitations |
| Risk register | entries under confounding, selection bias, collider bias, reverse causation, measurement bias, other |
| Ethics and feasibility | gates for people, animals, biosafety, dual use, rules/regulation, data governance (`not_applicable`, `undetermined`, `requires_review`, `approved`, `blocked`); feasibility (`undetermined`, `feasible_for_planning`, `requires_pilot`, `infeasible`, `blocked`); required reviews; unresolved blocks |
| AI use | used (yes/no), sensitive data sent externally (should be no), local policy checked, citation verification required, human accountable, how idea diversity was protected |

Record checks:
- Error: a causal question with no causal estimand.
- Error: a hypothesis listed as its own rival; a prediction whose rival list includes its own focal hypothesis.
- Error: a rival hypothesis ID that does not exist.
- Error: a hypothesis with no prediction.
- Error: any link (prediction, measurement, analysis, control, estimand, source) pointing to a missing ID.
- Error: a gate that is `undetermined`, `requires_review` or `blocked` without an entry under unresolved blocks; required reviews missing.
- Warning: only one candidate hypothesis (rivals need review).
- Warning: an empty risk category with no reason given.
- Warning: a negative control whose type needs a human to confirm it is appropriate.
- Warning: AI use without the local (school) policy checked.

## 2. Prediction / rival matrix

Columns: prediction ID | hypothesis ID | rival hypothesis IDs | conditions | observable | expected if focal | expected if rivals | falsifier | indeterminate result | boundary conditions | measurement IDs | negative control IDs | analysis IDs | uncertainty

Example row:

| Field | Example |
|---|---|
| Prediction | P1 (for H1, rival H2) |
| Conditions | Random assignment, successful manipulation, calibrated measurements |
| Observable | Order of change in intermediate M and outcome Y |
| Expected if H1 | M changes before Y in the treated group only |
| Expected if H2 | Y and the negative-control reference shift together, with no change in M |
| Falsifier | Y changes without the expected change in M, after the manipulation and measurement checks pass |
| Indeterminate | A manipulation or measurement check fails, or uncertainty is too large to tell the patterns apart |
| Uncertainty | Magnitude not assumed; measurement resolution decides whether the patterns can be distinguished |

Checks:
- Error: duplicate prediction IDs.
- Error: the focal hypothesis appears among its own rivals.
- Error: "expected if focal" and "expected if rivals" are word-for-word the same (the test cannot discriminate).
- Error: an empty falsifier, indeterminate result, boundary condition, measurement, analysis or uncertainty field.
- Error: a prediction's hypothesis does not match the record; a negative-control link is missing.
- Remember: different wording does not prove the predictions are scientifically distinguishable; judge that separately.

## 3. Falsification and controls (per candidate)

Each candidate needs:
- assumptions and boundary conditions;
- a falsifier linked to a prediction ID: conditions, observable, incompatible result, and assumption-failure checks (verify assignment, manipulation, calibration, missing data and timing before calling a result a challenge);
- at least one discriminating test against a named rival: focal expected, rival expected, indeterminate result;
- at least one null hypothesis with a linked analysis and an interpretation limit (e.g. "failure to reject is not equivalence, absence of effect, or proof of the rival");
- controls, including **at least one negative-control type**: `negative_exposure`, `negative_outcome` or `procedural_negative` (other types: `positive_control`, `vehicle_or_sham`, `other`); each with rationale, expected result and failure implication;
- outcome interpretation for three cases: consistent with the candidate (focal pattern seen, rival pattern not, controls pass), challenges the candidate (incompatible result while manipulation, measurement and assumptions remain credible), supports neither or mixed (neither pattern, both patterns, or a control or assumption fails);
- human review status: `pending`, `complete` or `specialist_required`.

Checks: unknown hypothesis, rival, prediction, null, analysis or control IDs are errors; identical focal and rival expectations are an error; no negative control is an error; human review not complete is a warning. The checklist cannot tell whether a negative control is scientifically appropriate.

A good negative control cannot work through the proposed mechanism but shares the relevant bias pathways. It is not just an untreated group. For a negative-control outcome in observational data, explain why the exposure cannot cause it by any other pathway either. A non-null control can mean the control's own assumption failed; it does not measure the size of the bias.

## 4. Measurement (operationalization) checklist

For each measurement:
- Role: `intervention`, `exposure`, `outcome`, `mediator`, `confounder`, `selection`, `effect_modifier`, `negative_control`, `positive_control`, `other`.
- Yes/no items: construct defined; operational definition recorded; population scope recorded; unit or categories recorded; timing recorded; instrument or method recorded; validity applicability reviewed; reliability or repeatability plan recorded; missingness plan recorded; limitations recorded.
- Status items (`planned`, `complete`, `not_applicable`, `unresolved`): calibration or quality control; measurement invariance or comparability across groups; masking (blinding); threshold or cut-point.
- Reviewer status: `pending`, `complete`, `specialist_required`.

Checks:
- Error: validity reviewed but no validity source given.
- Error: any `not_applicable` without a reason.
- Report `planned`, `unresolved` and `pending` items as gaps (not as scores).
- Warning: no outcome measurement declared; no intervention or exposure declared; empty notes.

A precise measure can be precisely wrong. Technical repeats do not replace independent units.

## 5. Evidence ledger and search boundary

Search boundary fields: ID, searched on (date), searched by, purpose, databases or indexes, exact queries, date limits, language limits, inclusion scope, exclusion scope, known limitations, last result screened or stop rule, novelty status (`not_assessed`, `requires_specialist_review`, `supported_by_documented_comprehensive_search`).

Evidence ledger columns: source ID | claim IDs | title | authors or organization | publication date | source type | identifier (DOI, PMID...) | URL (https) | accessed on | relation | design or document type | limitations | notes

- Source types: `official_guidance`, `regulation_policy`, `reporting_guideline`, `primary_research`, `primary_method`, `systematic_review`, `consensus_report`, `book`, `dataset_or_registry`, `preprint`, `other`.
- Relations: `supportive`, `challenging`, `contextual`, `method`, `safety`, `mixed`.

Checks:
- Error: duplicate source IDs; malformed dates or URLs; unknown claim IDs; ledger and record source lists do not match; search boundary ID mismatch.
- Error: a source accessed after the recorded search date of its boundary.
- Warning: no challenging source declared (search for contrary evidence too).
- Warning: any novelty status other than `not_assessed` needs review by a qualified person, and still supports only a bounded statement.
- The audit cannot check that a URL exists or that a source says what is claimed. Only reading the source does that. Never fill the ledger from memory: every row must come from a source the student or the chat's web search actually located.

## 6. Causal-language check

Mark each claim sentence with a claim type: `causal`, `associational`, `descriptive`, `predictive` or `mechanistic`. For causal claims also record: estimand ID; identification (`randomized`, `quasi_experimental`, `observational_assumption_dependent`, `mechanistic_experiment`, `other_assumption_dependent`); and the state of confounding, selection, collider and reverse-causation risks (`assessed`, `unresolved`, `not_applicable`; "assessed" means someone evaluated it, not that the risk is absent).

Example annotation style:

```
[claim:associational] Exposure X was associated with outcome Y in the observed sample.
[claim:causal][estimand:E1][identification:randomized][confounding:assessed][selection:assessed][collider:not_applicable][reverse-causation:not_applicable] Under the stated assumptions, intervention X would reduce outcome Y over 12 weeks.
```

Causal trigger words: cause(s), caused, causal effect, causal impact, effect of, lead(s) to, result(s) in, increase(s), reduce(s), prevent(s), improve(s), worsen(s), drive(s), mediate(s), produce(s).
Associational trigger words: associated with, association, correlate(s) with, correlation, co-varies with, predict(s), linked to.

Rules:
- Error: causal words in an unmarked sentence, or in a sentence marked descriptive, associational or predictive. Fix by rewording ("was associated with") or by declaring a proper causal claim.
- Error: a causal claim missing any of estimand, identification, confounding, selection, collider or reverse-causation; an invalid value; the same tag twice.
- Warning: associational words in an unmarked sentence; a causal tag on a sentence with only associational words; any risk marked `unresolved`; an estimand tag on a non-causal claim.
- Skip headings and code blocks. This is a word-level check: it misses some causal language and flags some harmless phrases, and it cannot judge whether a design really identifies an effect.
