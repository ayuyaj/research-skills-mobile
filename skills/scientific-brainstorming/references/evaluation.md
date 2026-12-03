# Transparent idea evaluation

Evaluation narrows a set of candidates; it does not turn ideas into evidence. Use explicit criteria, independent ratings, uncertainty, written reasons, adversarial checks and pass/fail gates.

## Define criteria before seeing any scores

For each criterion record: name and why it matters; direction (`higher` or `lower` is better); what a minimum, middle and maximum rating look like; weight and who set it; what evidence a rating needs; how uncertainty is shown; overlap with other criteria.

Possible criteria: information gain, ability to tell mechanisms apart, importance to the people affected, feasibility, reversibility, novelty relative to a documented search, rigour, cost, time, fairness, safety.

Avoid: "impact" or "quality" with no anchors; counting two closely related criteria twice; turning missing information into a zero; changing weights after seeing which idea wins; averaging away a safety, ethics or feasibility veto.

## Rating process

1. Practise on two neutral examples that are not real candidates.
2. Everyone rates independently and gives a reason or source.
3. "Not assessable" and abstaining are allowed; no forced precision.
4. Give a central rating plus plausible low and high values when unsure.
5. Reveal the distribution of ratings and the reasons.
6. Discuss disagreements; keep both the original and any revised ratings.
7. Separate factual errors from differences in preference.

Agreement between raters is not evidence that an idea is correct; it can reflect shared information or shared bias.

## Weighted additive matrix

For criterion j with rating x, scale minimum L, maximum U and positive weight w:

- higher is better: `n = (x - L) / (U - L)`
- lower is better: `n = (U - x) / (U - L)`
- normalized weight: `p = w / (sum of all weights)`
- displayed score: `100 x sum over criteria of (p x n)`, between 0 and 100

Rules carried over from the original calculator:
- Weights must be explicit, finite and positive; they need not add to 1.
- Every idea needs a central rating on every criterion. A missing rating (including an abstention) is not replaced by zero: defer the comparison, or make a separate matrix of only complete ideas and say so.
- Low and high values come as a pair with low <= rating <= high. If they are missing, the rating is held fixed for the calculation, and you must say "no uncertainty range given", not "certain".
- **Score range**: for each criterion, use the low and high values (for a lower-is-better criterion, the *high* rating gives the *low* normalized value), and add up as above. These ranges are judgements of plausibility, not confidence intervals.
- **Weight sensitivity** (default change 10%): for each criterion in turn, multiply its weight by 0.9, re-normalize all weights and recompute every score and rank; then do the same with 1.1. Report each idea's lowest and highest rank across these scenarios.
- **Ties** are ordered by idea ID for display only. A rank is not a decision; the matrix never selects an idea.

This formula is compensatory: a high value on one criterion can make up for a low one on another. That is why safety, ethics and feasibility are gates outside the formula.

### Worked example (shown so the student can check the method)

Criteria: information gain (weight 3, higher is better, scale 1 to 5) and resource burden (weight 2, lower is better, scale 1 to 5). Normalized weights: 3/5 = 0.6 and 2/5 = 0.4.

| Idea | Info gain (low-high) | Burden (low-high) |
|---|---|---|
| I001 | 4 (3-5) | 3 (2-4) |
| I002 | 3 (2-4) | 2 (2-3) |

- I001: info n = (4-1)/4 = 0.75; burden n = (5-3)/4 = 0.50; score = 100 x (0.6 x 0.75 + 0.4 x 0.50) = **65**.
- I002: info n = 0.50; burden n = (5-2)/4 = 0.75; score = 100 x (0.6 x 0.50 + 0.4 x 0.75) = **60**.
- Ranges: I001 from 100 x (0.6 x 0.50 + 0.4 x 0.25) = 40 to 100 x (0.6 x 1 + 0.4 x 0.75) = 90. I002 from 35 to 75. The ranges overlap a lot, so the ranking is **fragile**.
- Sensitivity: info weight x0.9 gives scores 64.4 vs 60.6; x1.1 gives 65.6 vs 59.4; burden weight x0.9 gives 65.6 vs 59.4; x1.1 gives 64.4 vs 60.6. Ranks never change (I001 rank 1 to 1, I002 rank 2 to 2), but the overlap in ranges means more evidence is needed before treating I001 as better.

If a code or analysis tool is available, use it for the arithmetic and show the table of inputs; otherwise do it by hand as above.

## When a ranking is fragile

- Rank changes under small, plausible weight changes.
- Score ranges overlap substantially.
- One criterion dominates.
- Ranks change under a reasonable alternative definition of a criterion.
- Missing evidence is driving optimistic ratings.
- Written reviews or a gate disagree with the numeric order.

Never "fix" fragility by choosing weights that stabilize a preferred result. Use it to find value judgements, missing information, or ideas that need a closer comparison.

## Adversarial review template

```text
Idea ID:
Reviewer (not the originator; "Claude (AI)" if Claude does it):
Strongest version of the idea:
Observation that would count against it:
At least two alternative explanations:
Measurement or analysis failure:
Sampling or generalizability failure:
Prior evidence that challenges it:
Potential harm, unfairness or misuse:
Mitigation:
Residual uncertainty:
Disposition: retain / revise / pause / stop / ask an expert
```

Review the strongest version before attacking it. Every challenge needs a response, an owner and a status, not just "devil's advocacy".

## Literature check

1. Turn the idea into search terms and alternative wording.
2. Search primary studies, reviews, methods guidance, null findings and neighbouring fields.
3. Record where you searched, exact queries, date, filters and limits.
4. Verify each source: title, authors, year, journal, DOI, sample, design and the relevant result.
5. Sort what you found into: directly relevant evidence; indirect analogy; conflicting or null evidence; expert opinion; no direct evidence located in this search.
6. Update assumptions and ratings without overwriting the original record.

Citation counts are not a measure of validity. An AI summary does not replace reading the source.

## Feasibility and rigour gate

Check (with a teacher or someone who knows the methods if possible): the question and what is being compared; predictions that distinguish explanations; sampling, controls, randomization, blinding and replication; whether the measurement really measures the thing; nuisance variables and missing data; how much data is needed; time, cost, skills and what happens if something fails; whether a null or contradictory result would still be informative. Passing this gate means "ready to write a plan", not "approved to collect data".

For biomedical work with animals or people, rigour also means considering relevant biological variables such as sex in the question, design and analysis, with a reason for any single-sex scope.

## Ethics, safety and rules gate

Does the idea involve people (surveys, interviews, measurements), personal or sensitive data, under-18 participants, animals, microorganisms, hazardous chemicals, release into the environment, or anything that could be misused? Record one status: `not-assessed`, `not-applicable`, `review-required`, `approved (by whom, reference)`, `redesign-required` or `stop`. Only the teacher, school or relevant authority can approve. A high creativity score never overrides a gate.

## Decision log

Record while the alternatives and uncertainty are still visible: date, decider and scope; candidate IDs; criteria, anchors, weights and sensitivity settings; raw ratings, ranges, dissent, missing ratings and abstentions; evidence-check results; adversarial reviews and responses; gate statuses; the next action and why; rejected or deferred alternatives and why; when to revisit. Do not rewrite the log after results are known; add corrections with reasons.

Example entry:

| Field | Value |
|---|---|
| Decision ID | D001 |
| Date | 2026-03-10 |
| Decider | P01 |
| Candidates | I001, I002 |
| Decision | Advance I001 to a bounded literature search; no study approved |
| Rationale | Clearer discriminating prediction; linked to criteria and reviews |
| Dissent | P02 preferred I002 because it is cheaper |
| Uncertainties | Feasibility with school equipment not yet checked |
| Gate status | ethics: not-assessed; safety: not-applicable |
| Next action | Run and record the search |
| Revisit when | Search and teacher consultation are done |

## Small pilot record for a shortlisted idea

```text
Idea ID and source/target mapping (if it came from an analogy):
Current explanation or baseline in the target area:
Competing explanations and how their predictions differ:
What is measured, units, comparison, measurement limits:
Feasibility dependencies and required approvals:
Advance / revise / stop rule, fixed before seeing pilot results:
Results that would be inconclusive (including failed controls):
Next evidence needed if the pilot works:
```

A successful pilot shows only what happened under the tested conditions; it does not prove a transferred mechanism.

## Handing off to a real study

Brainstorming is exploratory. When an idea becomes a real test: separate hypotheses formed before and after seeing any data; write down design, main outcome, exclusions and analysis before collecting results; note any later changes and label extra analyses as exploratory. If ideas came from looking at an existing dataset, tests on that same data are exploratory; a confirmatory test needs new data. Writing a plan in advance improves transparency, but it is not approval or proof.
