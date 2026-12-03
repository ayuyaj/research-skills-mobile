# Checking rules: steps, domains, witnesses, verdicts

**Core principle: the checker may never report its own limitations as the paper's mistakes.** A checker that says "counterexample at x = −11/5" about a step that plainly meant x > 0 has not found an error; it has taught its reader to ignore the next twenty findings. Every rule below keeps that true.

## 1. Cutting a proof into steps

The unit to check is one inference, which matches no single line of text.
- Ignore commented-out material: it is not in the paper.
- A period inside a formula, or in "i.e.", "e.g.", "w.l.o.g.", "s.t.", "i.i.d.", does not end a step.
- **A justification attaches to the display that follows it.** "By Jensen's inequality," followed by a displayed line is one inference, not two.
- A multi-row display is one step per row. A chain inside one row (a ≤ b = c) is one claim per relation.
- Each remaining sentence is one step: an assertion, a prose move, a case opening, narration, or the end of the proof. Narration ("Recall the setting of Section 3") merges into the inference it introduces.
- For chains, check two readings: **adjacent** (row k−1's right side REL row k's right side: the inference the author made) and **anchored** (first left side REL* last right side, where REL* composes the relations so far). = then ≥ then = gives ≥. ≤ then ≥ gives **nothing** about the endpoints; never invent a claim the paper did not make.

## 2. Domains of symbols

Each symbol's domain has a source: **declared** (the paper states it; keep the quote), **inferred** (a fact the paper wrote down implicitly, e.g. the index of Σ_{t=1}^{T} is a whole number ≥ 1), **student-supplied** (the student told you), or **unknown**.
- Only declared, inferred-from-the-text, or student-supplied domains may license a counterexample. **An unknown domain can never refute a step.** Instead report "refutation blocked by unknown domain" naming the symbols, and ask the student (or the author) for them. A blocked decisive check is one of the most useful things to report.
- **Resolve a domain where the step is**, not where the letter first appeared. The latest declaration before the step, within the enclosing proof and statement, wins. Long documents reuse letters: t is a round index in one chapter and a weight in another.
- A declaration belongs to the symbol it is about: "y_t ∈ [0,1]" says nothing about t; "a, b ≥ 0" covers both a and b; one "x ≥ 0" does not declare every symbol in the passage; "ε ≤ 0.006" is not "ε ≤ 0".
- ℕ: say whether it includes 0 when it matters; if the paper doesn't say, the domain is ambiguous at 0.
- An inference drawn *from* an expression never discharges that expression's own condition (seeing A⁻¹ does not prove A is invertible).

## 3. Side conditions: three states

For each condition a step needs (non-zero denominator, positive argument of a log or even root, invertibility, integrability):

| Status | Meaning | Severity |
|---|---|---|
| established | a stated domain discharges it (keep the quote) | none |
| unstated | the domain is known and does **not** discharge it | MAJOR |
| undetermined | no domain can be read | UNVERIFIED |

Do not report a condition as missing when you simply could not read the domain. Dividing by a count (n, m, N, T, K, batch size) in an average is fine without comment. A scalar's inverse needs non-zero, not "invertibility". Report the same obligation once per proof, not once per row.

## 4. Witnesses by exact sampling (can refute, never confirm)

To test an equality or inequality step numerically:
- Substitute exact fractions for the free symbols, **inside their stated domains**, and evaluate both sides exactly (fractions, not decimals, where possible).
- **Never use 0, 1 or −1 as sample values**: they satisfy too many false identities (x^a = x^b at x = 1 for every a, b).
- For inequalities, also test the **endpoints** of the domain: they fail at boundaries and hold in the interior.
- Discard degenerate points (division by zero, etc.) and count them. If half or more were discarded, the check means nothing: UNVERIFIED.
- Both sides zero at every point is not evidence: UNVERIFIED.
- Report the **smallest refuting point**, one a reader can check by hand in thirty seconds, with both sides' values.
- A non-polynomial function applied to the identical argument on both sides (exp(u), log(u), softmax(u)) can be treated as one fresh variable; say so.
- A passing sample is never "verified". Write: "NOT REFUTED at k sample points inside the stated domain."
- Derivative claims: check by central finite differences at two step sizes h and h/2; the error should shrink about four-fold. If it doesn't, the disagreement is numerical, not mathematical: UNVERIFIED (numerically inconclusive).

If a code or analysis tool is available, use it for the arithmetic (exact fractions, SymPy-style simplification, or a solver for polynomial inequalities); otherwise work it out step by step and show the working.

## 5. What can confirm

- An **equality** is confirmed only by exact algebra showing the difference is identically zero (shown line by line, or by a symbolic tool).
- An **inequality** is confirmed only by a proof (a short derivation, or a solver showing the negation has no solution under the stated domains, for polynomial real arithmetic).
- Expectations over an unspecified measure, integrals, limits and asymptotic (O(·)) claims are outside what can be confirmed mechanically: **cannot check** unless a full argument is written out.

## 6. Composition

```
any check may refute
only exact algebra may confirm an equality; only a proof/solver may confirm an inequality
refuted by one check + confirmed by another   -> UNVERIFIED (checks disagree), never CRITICAL
translation not faithful                      -> severity capped at WEAK
unknown domain on any symbol                  -> refutation suppressed (report it as blocked)
could not compute / timed out / no tool       -> UNVERIFIED, never a refutation
```

## 7. Two translations before a CRITICAL

Turning LaTeX into something checkable (algebra or code) can quietly drop a term, producing a counterexample against correct mathematics. Guard against it:
- Write the translation down next to the source so the student can compare (e.g. "I read line 3 as: (1−β)Σ g_t² / √t ≤ …").
- For any step you are about to call false, **translate it a second time independently** (re-read the source from scratch, without looking at the first translation) and re-run the check. A CRITICAL needs **both** translations to refute. If one refutes and one does not, the verdict is UNVERIFIED.
- Record translation confidence: faithful or approximate. Approximate caps the severity at WEAK.

## 8. Severity ladder

| Level | Meaning for a proof |
|---|---|
| **CRITICAL** | A reproduced counterexample under a faithful translation at a point inside the **stated** domain; or a structural break (induction with no base case, a cycle of claims each relying on the other). **Says the step as written is false. Does not say the theorem is.** |
| **MAJOR** | Not refuted, but the **licence is missing**: a side condition nowhere assumed, an unjustified limit interchange, a named result's hypotheses not established, a restatement whose hypotheses differ from the original, a refutation blocked by an unknown domain. |
| **LOCAL** | Refuted where it stands, and the failure was not observed to travel: the step is a chain row that is not the last, and *every* later row was independently confirmed. Does not say the result is safe. A refutation on a chain's last row, or outside a chain, is never LOCAL. |
| **MINOR** | Impedes checking: undefined symbol at first use, reference to a non-existent equation, notation slip. |
| **WEAK** | Not refuted by sampling alone, or refuted under a translation that was not faithful. Not verified. |
| **UNVERIFIED** | Nothing could reach it: opaque operator, unreadable domain, checks disagree, could not compute. **A finding, not a pass.** |
| **SKIP** | Not an inference, or confirmed by exact algebra. |

A dense cluster of UNVERIFIED inside one proof is a headline, not a footnote.

**A CRITICAL can be real and the result still fine.** Real case: a monograph stated a tolerance ε ≤ 1/4 where the inequality it establishes needs about ε ≲ 0.05; the refutation was correct, but downstream the quantity is only used at ε ≤ 0.006, so the theorem stands. Always ask: *is the refuted step's conclusion used downstream at a point where it still fails?* Answer by reading the paper, and say what you found.

## 9. Lessons from false alarms

Every one of these fired on correct mathematics in real papers:
- Looking for a base case for "n" when the proof inducts on depth L.
- Reading comma-separated definitions (a = 1, b = 2) as a chain a = 1 = b.
- Reading ⟨x, y⟩ as two inequalities.
- A proof that refers to its own theorem ("recall the hypotheses of Theorem 1") called circular. Genuine cycles between two or more claims are still real.
- 1/√t or 1/t flagged when t is the index of the enclosing sum starting at 1.
- ρ⁻¹ on a scalar step size reported as needing matrix invertibility.
- Sibling theorems in a family read as restatements with drifted hypotheses.
- Taylor's theorem with integral remainder read as differentiating under the integral.
- An improper integral written as a limit of proper ones read as an unjustified interchange.
- A domain stated on page 12 applied to the same letter on page 300, where the proof had redefined it.
- Every side condition reported as unmet because domains could not be read (the reason for three states).

## 10. Certifying in Lean (optional)

For up to five serious findings, most consequential first, the defect can be certified in Lean 4 with Mathlib (a computer proof checker). Two classes qualify: **the step is false**, and **a missing assumption a main result depends on**.
1. Certify the defect itself, on the paper's own objects: the counterexample that makes the step false, or an instance satisfying every stated hypothesis and violating the conclusion. A specialised instance is fine. Proving a corrected statement instead is not a certificate of the finding. If the conclusion may still hold (only the proof has a gap), the finding stays **not certified**, with the reason.
2. The file must compile with no `sorry` and only the standard axioms (`propext`, `Classical.choice`, `Quot.sound`; check with `#print axioms`).
3. Write the **fidelity list**: every place the formal statement departs from the paper (scalars for vectors, a toy class, a step done by hand). A clean proof of the wrong statement is the failure Lean cannot catch.

Kinds of certificate that worked in practice: a counterexample instance (a Dirac or Gaussian measure, a box in Rᵈ, an explicit function); a bound that does not follow (the paper's own intermediate bound as a hypothesis, the claimed conclusion shown not to follow); a missing licence (the premises as stated shown not to entail the conclusion); refuting a wrong finding (proving the paper's statement, so the finding is withdrawn). Measured by the original authors: 9 of 11 real findings certified in 1 to 7 minutes each; 23 plausible but wrong findings were all rejected when checked against the paper first. Spend a bounded effort per finding; if it does not close, report the informal witness and say the certificate did not close. Notation findings need no certificate.
