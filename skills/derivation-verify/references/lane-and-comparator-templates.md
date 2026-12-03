# Lane and Comparator Templates

## 1. Claims file (keep it with the matrix)

```json
{
  "context": "Shared definitions, conventions and raw inputs. No expected answer, no 'show that', no downstream consequences.",
  "max_iter": 3,
  "claims": [
    {
      "id": "T1_sum",
      "statement": "Compute 17 + 25.",
      "report_format": "a single integer, e.g. 42",
      "method0": "add the two numbers directly",
      "method1": "add by regrouping"
    },
    {
      "id": "T2_deriv",
      "statement": "Differentiate f(x) = x^3 with respect to x.",
      "report_format": "a single expression, e.g. 3*x^2",
      "method0": "apply the power rule",
      "method1": "use the limit definition and simplify"
    }
  ]
}
```

Note the format example uses a generic placeholder shape, not the answer. If the example would reveal the answer (as "42" does in this toy case), choose a neutral example instead.

Optional per-claim fields: `"requires_method_diversity": true` and `"method_diversity_risk": "a concrete shared failure, e.g. both routes use the same series that diverges for q > 2m"`.

### Contamination audit (tick before sending any lane)

- [ ] No expected answer or candidate expression anywhere in the context or statement.
- [ ] No later equation, numerical target or constraint that was derived from the disputed result.
- [ ] No "show that", "verify that", or phrasing that hints at the form of the answer.
- [ ] Report format example is neutral.
- [ ] Lemmas used as premises were established independently of the conclusion under test.

## 2. Lane packet (paste into a NEW chat; one chat = one lane)

```text
CONTEXT:
[context]

BLIND TASK (do NOT assume the answer; derive it from scratch):
[statement]

METHOD HINT (optional): [method0 or method1]

OUTPUT, as JSON:
{
  "canonical_answer": "<answer in EXACTLY this format: [report_format]>",
  "derivation": "<the full written derivation, as it would appear in a paper appendix: every mathematical step stated explicitly, with conventions, raw inputs, why the method applies and its diagnostic limits; do not abbreviate. If you used computation, include the complete code and its actual output; never invent execution.>",
  "confidence": "<low | medium | high, with one line why>",
  "derivation_summary": "<optional short navigation summary>",
  "checkable_form": "<optional: the answer as a plain expression a computer algebra system can parse>"
}
```

Tip for the student: if the app has memory or "reference past chats", switch it off for lane chats, or the lane may inherit the conclusion under test.

When pasting back, include the lane number, how it was run (fresh Claude chat, another model, a person), and the whole reply unedited.

## 3. Comparator record (per claim)

```json
{
  "majority_answer": "an actual canonical_answer copied from a lane in the cluster",
  "majority_indices": [0, 1],
  "majority_size": 2,
  "all_equivalent": true,
  "equivalence_method": "sympy simplify(a-b)=0 and numeric checks at 5 random points in the domain / hand algebra shown",
  "correct_answer_adjudicated": "Claude's own recomputation result",
  "adjudicated_matches_majority": true,
  "outliers": "none / lane 2: differs by sign of second term",
  "independence_assessments": [
    {
      "index": 0,
      "observed_method": "what the lane actually did, grounded in its steps",
      "input_independent": true,
      "execution_independent": true,
      "construction_independent": true,
      "method_applicable": true,
      "diagnostic": true,
      "unresolved_defects": [],
      "evidence": {
        "input": {"source_span": "exact quote from the lane request or record", "reason": "why this shows the lane saw only neutral input"},
        "execution": {"source_span": "exact quote", "reason": "why this shows separate execution"},
        "construction": {"source_span": "exact quote from the derivation body", "reason": "why these steps were constructed, not copied"},
        "applicability": {"source_span": "exact quote from the derivation body", "reason": "why the method's preconditions hold"},
        "diagnostic": {"source_span": "exact quote from the derivation body", "reason": "which error this step could have caught"}
      }
    }
  ],
  "method_risk_assessments": [
    {
      "indices": [0, 1],
      "addresses_shared_failure": true,
      "methods_distinct": true,
      "risk": "the declared shared failure",
      "method_analysis": "why the actual mechanisms independently test or avoid it",
      "evidence": [
        {"index": 0, "source_span": "exact quote", "reason": "..."},
        {"index": 1, "source_span": "exact quote", "reason": "..."}
      ]
    }
  ]
}
```

### Acceptance rules (all must hold)

1. Booleans are literal true/false; "yes-ish" or "probably" counts as false.
2. Exactly one assessment per lane index; duplicates or missing ones count as zero.
3. Every `source_span` is one contiguous, exact copy of text that actually appears in that lane's derivation body (construction, applicability, diagnostic) or in its request or run record (input, execution only). No ellipses, joined passages or paraphrase. The `derivation_summary` and the answer fields are never quotable as derivation steps.
4. Every `reason` is substantive (at least a full explanatory sentence).
5. `unresolved_defects` is empty for an accepted lane.
6. `majority_indices` has no duplicates and `majority_size` equals its length exactly.
7. `majority_answer` is copied from a lane inside the cluster.
8. At least two accepted lanes are in the cluster.
9. `adjudicated_matches_majority` is true; an adjudication veto cannot be overridden by symbolic equality.
10. If `requires_method_diversity` is true, a passing method-risk assessment covers a pair of accepted cluster lanes.

Empty, single-lane or contradictory clusters give zero confirmations. A lane whose material is missing, refused, cut off or changed after comparison counts as zero, and the comparison must be redone if any lane's text changes.

## 4. Matrix row

```json
{
  "claim": "A1",
  "status": "converged | unconverged | unavailable",
  "converged": true,
  "independent_confirmations": 2,
  "independence_evidence": {
    "accepted_evidence_indices": [0, 1],
    "method_diversity": ["observed method of lane 0", "observed method of lane 1"],
    "method_hints": ["method0", "method1"],
    "model_family_diversity": ["Claude (fresh chat)", "other model / person"],
    "execution_independence": "assessed",
    "input_independence": "assessed"
  },
  "total_derivations": 2,
  "iterate_rounds": 0,
  "agreed_answer": "...",
  "adjudicated_correct": "...",
  "outliers": "none",
  "failure_reason": null
}
```

Summary block: `total_claims` (original count), `converged`, `unconverged` (ids), `clean_first_pass` (converged with 0 rounds), `needed_iteration` (claim and rounds).

## 5. Worked mini-example

Claim `T2_deriv`: lane 0 (fresh chat, power rule) returns `3*x^2`; lane 1 (fresh chat, limit definition, expands (x+h)^3) returns `3x^2`. Comparator: forms equivalent (difference simplifies to 0); own recomputation via the product rule on x·x² gives 3x², which agrees; lane 1's quote "((x+h)^3 - x^3)/h = 3x^2 + 3xh + h^2" shows constructed steps and is diagnostic (an expansion error would change the limit). Both accepted: status converged, 2 confirmations, 0 rounds, outliers none.
