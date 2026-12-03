---
name: derivation-verify
description: Verifies a formula, identity, estimator, sign, branch choice or bound before it is relied on, by obtaining at least two independent blind re-derivations (the deriver is never shown the expected answer), clustering the results by mathematical equivalence, independently recomputing, and recording a verification matrix of agreement and outliers. For reproducing a published result it compares one frozen independent derivation with the published expression under shared assumptions. Use when the student wants to check a derivation, confirm a formula from a paper, or settle a disagreement between two answers, in any field.
license: MIT
---

# Derivation Verify

Checks a mathematical result the careful way: derive it again, independently and without peeking at the expected answer, at least twice; then compare the results by whether they are mathematically the same, not whether they look the same. The outcome is a verification matrix that says which claims are confirmed, by how many independent derivations, and what disagreed.

## What to give me

- The **claim**: the formula, identity, sum, integral, probability, estimator, bound, sign or limiting value to check, and what it is supposed to mean.
- The **context**: definitions, conventions, assumptions and the domain where it should hold (e.g. "for x > 0", "natural units").
- Where it comes from: the student's own work, a textbook, or a paper (with the equation number).

Important: if the student wants a blind check, they should give the question and premises **without** the expected answer first. Ask one question at a time if something is missing.

## How to work

Explain the reasoning behind each step so the student learns why independent checking catches errors that re-reading misses, and let the student make the key choices (how to split the claim, which methods to try, whether to accept a result).

### 1. Choose the route

- **Reproducing a published expression** (textbook or paper): go to step 2.
- **A new claim, the student's own result, or an unresolved discrepancy**: go to step 3 (blind derivations).
- **Not this skill:** checking whether notes faithfully *copied* an equation from a source (that is a transcription check against the source, not a re-derivation); and claims that a *computer implementation or discretization* preserves a property (a correct symbolic identity does not prove the code or the discrete version keeps it; that needs a numerical test at the real scale). Say so and suggest the right kind of check.

### 2. Comparing with a published expression

1. Derive from independently justified starting premises with the published answer and its downstream consequences withheld (use a blind lane, step 4, if the answer is already in this chat).
2. **Freeze** that derivation (write it out completely) before comparing.
3. Identify the source version and the exact expression; align conventions and assumptions (signs, units, normalizations, branch cuts) and state the shared domain.
4. If the two are mathematically equivalent throughout that domain, record the equivalence and accept the reproduction. The publication is the independent comparison; stop, without commissioning more derivations. Only actual blind derivations count in a blind-derivation matrix.
5. Agreement at selected points or in a limit supports only those points or that limit.
6. If they differ, keep the discrepancy open and preserve both forms. If web search is available, look for errata, revised versions and later papers discussing it; otherwise ask the student to check. Compare with any documented correction on the same terms.
7. While investigating, trace which inputs and intermediate identities feed each discrepant quantity, including indirect dependencies and cancellations. Pick a **discriminating case**: where the candidate explanations predict different results, and which observation would rule one out. Agreement in a limit where the disputed term vanishes verifies only that limit. A discrepancy in a quantity shown independent of a proposed cause rules that cause out as the sole explanation. If several explanations stay equivalent, record which extra relation could tell them apart.
8. If the discrepancy persists, run blind derivations (step 3) with **both** candidates withheld. If they support the published result, correct the local derivation and compare again. If they establish the local result, keep it and record the precise difference as a possible source error, with evidence and history. If inconclusive, leave it unresolved.

**Suspected typo with no published correction:** first freeze the exact `PRINTED_FORM` as printed (don't repair it). Then build the claim from definitions, domain, conventions and neighbouring premises, withholding the printed form, every proposed fix, and every later equation or number that depends on it (feeding a consequence back in is circular). Only after the blind lanes are frozen, compare them with the printed form and proposed fixes. A unique converged result that matches neither becomes a new `PROPOSED_CORRECTION` and gets the same checks. A unique converged result supports the status `independently_supported_correction` (not "published" or "author-confirmed" correction). No unique convergence: `unresolved_source_error`; never pick by majority or convenience.

### 3. Set up atomic claims

Split the result into **atomic claims**, each a single thing to derive blind and report in a fixed format. For each claim write:

| Field | Meaning |
|---|---|
| `id` | short label, e.g. `A1` |
| `statement` | what to derive, phrased as a question, with no answer given |
| `report_format` | exact canonical format, e.g. "a single rational", "an expression in q and m" |
| `method0`, `method1` | optional route hints for the two lanes (may be the same or similar) |
| `requires_method_diversity` | optional: true only if a known shared failure mode must be tested by genuinely different mechanisms |
| `method_diversity_risk` | if so, the concrete shared failure to guard against |

Plus shared `context` (definitions, conventions, raw inputs) and `max_iter` (tie-break rounds, default 3). **Audit the context for answer contamination**: no expected answer, no downstream consequence, no "show that ...". If a claim is too big for one derivation, split it into lemmas, each with its own neutral premises; pass an accepted lemma on as a premise only if it was established independently of the conclusion under test, and finally check the combination against the original claim over its full domain.

### 4. Run blind lanes

A **lane** is one complete derivation from the neutral packet. Independence means the lane was built from the neutral question and raw inputs only. Rewording the prompt, changing a name or seed, copying an answer, or re-running the same work does **not** create independence; different methods with contaminated input still fail.

How to get blind lanes on a phone (templates in [references/lane-and-comparator-templates.md](references/lane-and-comparator-templates.md)):

- **Fresh-chat lane (preferred).** Claude writes the neutral lane packet. The student opens a **new chat** (with memory or past-chat reference turned off if the app has that setting, since remembered notes often contain the conclusion under test), pastes the packet, and pastes the reply back here. Each fresh chat is one lane. Another person or another AI model can also be a lane; that adds model-family diversity.
- **In-chat lane.** Claude may derive here **only if** no candidate answer has appeared anywhere in this conversation. At most one in-chat lane can count as input-independent: a second derivation in the same chat has seen the first. Mark it so.

Each lane must return:

- `canonical_answer` in exactly the report format;
- `derivation`: the full written derivation as in a paper appendix, every step stated, with conventions, raw inputs, why the method applies, and its diagnostic limits; no length limit; any computation shown with its actual code and output, never invented;
- `confidence`; optionally a short `derivation_summary` (navigation only, not evidence) and a `checkable_form` (e.g. a sympy-ready expression).

A lane that stops early, refuses, or returns only a summary contributes nothing; record it, don't count it.

### 5. Compare (Claude as a fresh, adversarial comparator)

Read every lane's **complete** derivation. Then:

1. **Cluster by mathematical equivalence**, not text: simplify differences to zero, compare on the stated domain, check branches and special cases. If a code or analysis tool is available, use it (e.g. sympy `simplify(a - b)`, plus numeric checks at several random points in the domain); otherwise show the algebra and hand-check limits and specific values. Symbolic equality only establishes equivalence among assessed forms; it does not prove the claim true.
2. **Recompute independently** (adjudicate): do your own check of the answer. If your recomputation disagrees with the majority, that is a **veto**; equality of the lanes' forms cannot override it.
3. **Assess each lane** on five axes, each `true`/`false` with evidence:
   - `input_independent`: built from the neutral packet only;
   - `execution_independent`: separately executed (its own chat, person or run);
   - `construction_independent`: steps constructed, not copied;
   - `method_applicable`: the method's preconditions hold here;
   - `diagnostic`: the derivation could actually have caught an error (not just restating the premise).
   Each evidence item has an **exact, contiguous quote** (`source_span`) from that lane's derivation body, no ellipses, no joined passages, no paraphrase, and a substantive `reason` (at least a full sentence). Input and execution evidence may instead quote the lane's request or record of how it was run. Also list `unresolved_defects` (gaps, sign slips, unjustified steps). Same or similar methods, the same model family, or shared standard libraries do **not** by themselves disqualify a lane.
4. **Method-risk check** (only if `requires_method_diversity` is true): for a pair of agreeing lanes, state whether their **actual** mechanisms (not hint names) are distinct and whether they independently test or avoid the declared shared failure, with exact quotes from both derivations.

A lane is **accepted** only if all five axes are true, there are no unresolved defects, and every evidence item quotes real text with a real reason. The claim **converges** only if at least two accepted lanes are in the majority cluster, the majority answer is an actual lane answer from that cluster, the cluster size is stated exactly, your recomputation agrees, and any required method-risk check passes.

### 6. Iterate disagreements

If fewer than two accepted lanes agree, run a tie-break: a **fresh** blind lane (new chat), alternating `method1`, `method0`, ...; tie-break lanes are never shown earlier answers. Compare again. Stop after `max_iter` rounds; if still not converged, report the claim **unconverged**, honestly. Never self-declare convergence, and never count a missing, refused, stale or non-diagnostic lane.

## Output

A verification matrix, then one row of detail per claim:

```markdown
## Verification matrix
Total claims: N | Converged: n | Unconverged: [ids] | Clean first pass: k | Needed iteration: [id (rounds)]

| Claim | Status | Independent confirmations | Lanes run | Rounds | Agreed answer | Adjudicated | Outliers | Method diversity (observed) |
|---|---|---|---|---|---|---|---|---|
| A1 | converged | 2 | 2 | 0 | arctan(q/(2m))/(2q) | agrees | none | series expansion; contour integral |
| A2 | unconverged | 1 | 4 | 3 | — | veto: sign of 2nd term | lane 3: -1/2 vs 1/2 | ... |

### A1: lane assessments
| Lane | How run | Answer | Input | Execution | Construction | Applicable | Diagnostic | Defects | Accepted |
|---|---|---|---|---|---|---|---|---|---|
| 0 | fresh chat | ... | yes: "quote" | yes: ... | yes: "quote" | yes: "quote" | yes: "quote" | none | yes |
```

Status is `converged`, `unconverged`, or `unavailable` (no usable lane or no comparison; give a `failure_reason`, no invented answer). Keep every original claim in the matrix, in input order, including failures. For published-expression comparisons, add: source and version, aligned conventions, shared domain, verdict (`reproduced` / `discrepancy open` / `possible source error` / `unresolved`), and for typos the scientific status (`PRINTED_FORM`, `PROPOSED_CORRECTION`, `independently_supported_correction`, `unresolved_source_error`).

Always end with the limits: agreement of derivations is not proof of scientific truth; same-chat lanes are not input-independent; method and model-family diversity are reported, not assumed.

## Limits of the phone version

The original ran blind lanes as separate model processes (several AI back-ends via command-line tools or a workflow engine), captured every request and raw output, checked quotes mechanically, and froze and hashed all material; it also offered a whole-notebook review command. Here independence comes from fresh chats, other people or other models that the student runs by hand, and Claude applies the same acceptance rules as a checklist. Quote checks and capture records are manual, so record how each lane was run. The notebook review command was dropped.
