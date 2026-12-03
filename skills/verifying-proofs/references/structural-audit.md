# The structural audit

This is the half of proof checking no machine does well, and it is where most real referee findings come from. Work it against every load-bearing proof (the ones the result actually rests on), not all of them. Before starting, list for each proof: its claim, the claim's hypotheses, the symbols each step uses, and where each symbol's domain is stated.

## 1. Is each hypothesis used?

A theorem whose proof never touches one of its hypotheses is either stating more than it needs (harmless: the result is stronger than claimed) or proving less than it states (fatal).
- For each hypothesis, look through the proof for the symbols it constrains.
- A hypothesis whose symbols never appear in the proof is the finding. Ask the author which case it is; do not guess.
- **The reverse is the sharper check**: a condition the proof leans on (a sign, a range, non-zero, positivity, "for all large N") that appears in no hypothesis and no assumption in scope.

## 2. Does the induction cover its claim?

Checking that a base case exists is easy. Checking it is the *right* base case is where the defect usually is.
- Does the base case establish the claim, or a weaker statement?
- Does the inductive step assume the claim at n and prove it at n+1, or quietly assume it for all k ≤ n while the base case covers one value? (Strong induction with a weak base is common and usually fine, but say so.)
- Does the induction variable range over what the theorem quantifies over? An induction on depth proves nothing about width.
- Identify the induction variable from the proof's own phrase ("by induction on the depth L"), then look for the base value of *that* variable. If no variable is named, record "unknown, check by hand", not an accusation.

## 3. Quantifier order

The most common silent error in analysis proofs.
- "For every ε there is an N" and "there is an N for every ε" are different theorems. Check that the N produced does not depend on anything the statement quantifies *after* it.
- In "there exists C such that for all n …", confirm C is built before n is fixed and does not mention n.

## 4. Inequality direction

- Every chain has a direction the argument needs. Track it. Composing ≤ with ≥ proves nothing about the endpoints.
- Applying a *decreasing* function reverses an inequality: watch for log of something less than 1, a minus sign, 1/x, exp(−·) inside a chain, and check both sides.
- A named inequality has a direction: Jensen for a convex function points the opposite way from Jensen for a concave one. For convex f, E[f(X)] is the larger side.

## 5. Named results and their hypotheses

A result invoked without its hypotheses established is **MAJOR**: the algebra can be right and the theorem still unproved.

| Invoked | What must hold, and is usually unstated |
|---|---|
| Jensen | convexity *in the right direction*; integrability |
| Cauchy–Schwarz | both factors square-integrable |
| Markov / Chebyshev | non-negativity; finite moment |
| Dominated convergence | a dominating function that is *integrable*, exhibited |
| Fubini / Tonelli | σ-finiteness, or non-negativity for Tonelli |
| Fatou | non-negativity |
| Borel–Cantelli (second) | independence |
| Taylor with remainder | the stated smoothness on the *whole* interval |
| Contraction mapping | completeness of the space, and modulus strictly below 1 |
| AM–GM | non-negative terms |

## 6. Limits, sums and integrals interchanged

- Which theorem licenses the swap: dominated convergence, monotone convergence, uniform convergence, Tonelli?
- Is the dominating function exhibited, or merely said to exist?
- A *finite* sum interchanges unconditionally; an infinite one does not.
- Not an interchange: writing an improper integral as the limit of proper ones (that is its definition); Taylor's theorem with integral remainder (no differentiation under the integral happens).

## 7. Edge cases the statement admits

- Empty sums, empty sets, n = 0, n = 1.
- A denominator that vanishes at a boundary of the stated domain; a logarithm of a quantity whose stated range includes 0.
- A supremum that may not be attained, treated as a maximum.
- Equality cases in a strict inequality.

## 8. A proof of the wrong statement

Read the theorem, then the last line of its proof. They should be the same claim. Common drift:
- The theorem is for all x; the proof fixes one x and never generalises.
- The theorem claims a bound; the proof establishes it in expectation.
- The theorem claims convergence; the proof shows a subsequence converges.
- The appendix restatement is what was actually proved, and it differs from the main-text version (a hypothesis added, dropped or changed). Compare both statements yourself. A *sibling* theorem (same family, different conclusion, e.g. a conditional version) is not a restatement.

## 9. What the paper does not prove at all

- A claim in the abstract or introduction with no corresponding theorem.
- A theorem stated without proof and without a citation.
- A "proof sketch" doing load-bearing work.
- An assumption introduced mid-proof ("assume", "suppose", "we may assume") that is not in the theorem statement: anything after the first line is a hypothesis the theorem does not carry.
- Mathematics written as running prose rather than in a proof: check it too, and say if you could not tell where a proof starts and ends.

## Reporting

Findings from this audit use the same severity ladder as the step checks. Say which findings come from a concrete witness (values or algebra) and which from reading the argument: a reader who cannot tell the difference will trust the wrong ones.
