---
name: hypothesis-generation
description: Turns an observation or preliminary finding into a transparent, testable research plan with a clear question, several rival explanations, predictions that tell them apart, controls, measurement plans and a preregistration-style analysis plan, without treating any hypothesis as fact. Use when a student has noticed something (in an experiment, data, reading or everyday life) and wants to work out possible explanations and how to test them, or wants a hypothesis, prediction or causal claim checked for testability and overclaiming.
license: MIT
---

# Scientific Hypothesis Generation

Helps turn "I noticed something" into a set of candidate explanations and fair tests. A hypothesis is a proposal to be challenged, not a finding, fact, diagnosis or recommendation, and this skill keeps it that way from start to finish.

## What to give me

- The observation: what was measured, noticed or read, ideally with where, when, on what or whom, and how. Paste it, attach a document or data table, or send a photo of notes.
- What the project is for (class investigation, science fair, extended project) and what equipment, time and data you realistically have.
- Optionally, any sources you have already read, and your own first guesses at an explanation.

If something essential is missing, ask one question at a time, starting with exactly what was observed.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices: which question to ask, which candidates to keep, which test to run. Never rank, score or pick a "winning" hypothesis automatically.

### Boundaries (apply throughout)

Never:
- present a hypothesis, mechanism, causal effect, citation or apparent pattern as established;
- claim something is new because a quick search found nothing;
- infer causation from an association, from time order alone, or from a model's predictions;
- give medical advice for a specific person (diagnosis, treatment, dose);
- give harmful practical detail (dangerous microbes, toxins, weapons, getting round safety controls); give only a high-level note and refer to the teacher or relevant authority;
- skip required approval for work with people, animals, microorganisms, hazardous chemicals or personal data; a plan is never approval;
- fabricate sources, DOIs, search coverage, data, results, approvals or preregistration.

Do not paste other people's unpublished or personal data into searches.

### Keep these objects distinct

| Object | Meaning |
|---|---|
| Observation | What was measured, noticed or reported, with where it came from and how uncertain it is |
| Research question | The answerable question that sets the scope |
| Hypothesis | A candidate explanation or relationship (status: `candidate`) |
| Mechanism | The proposed process linking cause to outcome |
| Causal estimand | The exact cause-and-effect comparison to be estimated (who, what versus what, which outcome, when) |
| Prediction | An observable consequence, worked out **before** checking the result |
| Alternative (rival) explanation | Another account that could produce the same observation, including bias |
| Null hypothesis | A precisely stated "no effect / no difference" model used in an analysis |
| Negative control | A condition where the proposed mechanism cannot act but the same biases would, so it reveals bias |
| Operationalization | How an idea (e.g. "stress") becomes something measured (e.g. heart rate in beats per minute) |
| Analysis plan | The calculations and decision rules fixed in advance |
| Evidence | Observations or sources that bear on a claim, never the claim itself |

A story about a mechanism is not a prediction; a prediction is not evidence; rejecting one null does not prove a mechanism; support for one candidate does not rule out rivals nobody thought of.

### Workflow

1. **Scope and safety gate.** Record who owns the project, what it is for, whether people, animals, microorganisms, hazardous materials, personal data or the environment are involved, and which approvals are needed (teacher, school, ethics committee). Mark each gate: `not_applicable`, `undetermined`, `requires_review`, `approved`, `blocked`. If a gate is undetermined or blocked, stop operational planning.
2. **Freeze the observation** before interpreting it: what was measured and how, on what or whom, where and when, the unit observed, uncertainty, missing data and exclusions, and whether the pattern was expected or only noticed after looking through results. Use "observed" or "associated", not causal words.
3. **Frame the research question** with a framework that fits: PICO (Population, Intervention, Comparator, Outcome; add Time) for "does X change Y"; PECO (Exposure instead of Intervention) for things people are exposed to rather than given; other frames for diagnostic, prognostic, descriptive or mechanistic questions. FINER (Feasible, Interesting, Novel, Ethical, Relevant) helps refine a question but is not a score; "Novel" stays unresolved until a documented search supports it.
4. **Set a dated evidence boundary.** If web search is available in this chat, use it; otherwise ask the student to search (e.g. Google Scholar in a phone browser) and paste titles, abstracts or links. Record the search date, where, exact queries, limits, and sources that support, challenge or give context. Say "not located within this search", never "no prior work exists". Method: [references/search_prereg_ethics.md](references/search_prereg_ethics.md).
5. **Generate rivals before choosing tests.** Ask the student for their own explanations first, then add candidates from genuinely different classes: the proposed mechanism; a measurement or processing artefact; confounding (a hidden common cause); selection or drop-out; conditioning on a collider (a common effect, e.g. only studying people who went to hospital); reverse causation; context or timing differences; chance variation; a competing mechanism at another scale. Do not force a fixed number. Keep every one labelled `candidate`. Eliminating rivals does not prove the survivor (Platt's "strong inference" is a discipline, not a guarantee); keep an "unknown or mixed explanation" path.
6. **Declare the claim type**: descriptive, associational, predictive, causal or mechanistic. For a causal claim, define the estimand before any analysis: population, intervention or exposure, comparator, outcome, time horizon, summary (e.g. difference in means), and identification assumptions. List confounding, selection, collider, measurement and reverse-causation risks separately. See [references/causal_and_design.md](references/causal_and_design.md).
7. **Derive discriminating predictions.** For each candidate: conditions; the observable and how it is measured; the expected pattern and its uncertainty; a result that would be incompatible with it; how the expected result differs from at least one rival; and what an indeterminate result would look like. Add positive, procedural and negative controls where appropriate. Do not invent numerical effect sizes to look specific; give a direction, a smallest effect worth caring about, or a justified range.
8. **Operationalize and validate measurement** for every construct (role, definition, unit, timing, instrument, calibration, reliability, validity, missing data, cut points, masking, comparability across groups, limitations). A convenient proxy is not the construct itself.
9. **Match design and analysis to the claim**: unit, sampling, allocation and randomization, masking, controls, inclusion and stopping rules, a sample-size or precision rationale (no universal minimum like "n = 30"), outcomes, models, effect measures, uncertainty, missing data, multiple comparisons, sensitivity analyses, and what is confirmatory versus exploratory. A p-value is not the probability the hypothesis is true.
10. **Prevent HARKing** (Hypothesizing After the Results are Known): write down and date the question, candidates, predictions, outcomes, exclusions and analysis before seeing the target results. For existing data, record what has already been seen; tests on the same data are exploratory, and confirmation needs new or held-out data. Log every later deviation.
11. **Plan replication and updating.** Reproducibility = same data and code give the same result; replicability = a new study with new data gives a consistent result. Update candidate status when contrary, null or replication evidence arrives; never hide negative results.
12. **Human accountability.** The student (with a teacher or mentor) must verify every citation and source-to-claim link, the plausibility, measurement and design, and all AI-assisted text. Claude's suggestions are AI-assisted and must be labelled as such.

### Checks to run before presenting the package

Apply the checklists in [references/record_and_checks.md](references/record_and_checks.md): record completeness and links, prediction/rival matrix, falsification and controls, measurement checklist, evidence ledger and search boundary, and the causal-language check (every sentence with causal words such as "causes", "leads to", "increases", "reduces", "prevents", "improves", "drives" must be a declared causal or mechanistic claim with an estimand and its bias risks assessed; otherwise reword it as an association). Report each failure and fix it with the student. These checks test structure and consistency only; they do not show any hypothesis is true, novel, safe or feasible.

### Review criteria (no scores)

Review each candidate in words, not numbers: clarity, testability, falsifiability (could it explain every possible outcome after the fact?), discriminability from rivals, mechanistic adequacy, boundary conditions, stated assumptions, evidence alignment and uncertainty. Details in [references/causal_and_design.md](references/causal_and_design.md). End each review with one workflow state: `revise_before_test`, `ready_for_preregistration_review`, `blocked_by_safety_or_ethics_gate`, `blocked_by_measurement_or_feasibility`, `retain_as_exploratory_candidate` or `requires_specialist_review`.

## Output

A **hypothesis package** in markdown, built up step by step:

```markdown
# Hypothesis package: [project]
Owner: ... | Updated: YYYY-MM-DD | Status: draft

## 1. Gates
| Gate | State | Notes |   (people, animals, biosafety, dual use, data, rules/regulation, feasibility)

## 2. Frozen observation
## 3. Research question (framework, claim type)
## 4. Search boundary and evidence ledger
## 5. Candidate hypotheses
| ID | Statement | Mechanism | Assumptions | Boundary conditions | Status: candidate |
## 6. Rival explanations
| ID | Statement | Risk type | Linked hypotheses | Discriminating prediction |
## 7. Causal estimands (if any)
## 8. Prediction / rival matrix
## 9. Nulls and controls
## 10. Measurement plan
## 11. Design and analysis plan (confirmatory vs exploratory)
## 12. Outcome interpretation (consistent / challenges / neither or mixed)
## 13. Checks run and open issues
## 14. Human review states and next step
```

When the student is ready, produce the preregistration draft using the section list in [references/search_prereg_ethics.md](references/search_prereg_ethics.md), clearly marked "UNREGISTERED DRAFT". If the app can create files, offer the package or draft as a downloadable document.

Use calibrated wording throughout: "candidate explanation", "consistent with, under the stated assumptions", "not distinguished by this result", "not located within the documented search", "requires replication". Avoid "proved", "disproved", "no effect" (from a non-significant result), "causes" (from an association) and "the mechanism" when several remain plausible.

## Limits of the phone version

The original shipped seven local command-line tools (record schema validator, measurement checklist, prediction-matrix validator, causal-language linter, falsification-control checker, evidence-ledger audit, preregistration generator) plus JSON and CSV templates. Here their rules are checklists Claude applies in the chat, and the templates are markdown tables. Literature searching depends on web search being available or on the student pasting sources.
