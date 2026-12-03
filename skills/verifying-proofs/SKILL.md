---
name: verifying-proofs
description: Checks the mathematics of a paper or a student's own work step by step - theorem proofs, algebraic derivations, bounds, appendices of lemmas - reading every relation in every chain, tracing where each hypothesis is used, checking that cited results apply, and backing each finding with a concrete witness. Reports missing hypotheses, absent base cases and false steps on a severity ladder, and marks a step unverified rather than refuted when the paper never states a symbol's domain. Use for "check this proof", "verify the derivation", "is Lemma 3 correct", "does the algebra work", or a referee-style question about whether a mathematical argument holds.
license: MIT
---

# Verifying Proofs

Helps you check whether a proof or derivation actually holds, one step at a time. You get each problem with the exact line it is in, a concrete example showing what goes wrong, and an honest statement of how much was actually checked.

## What to give me

- The proof or derivation: pasted text or LaTeX, an attached PDF, or clear photos of the pages (handwritten work is fine).
- The statement being proved, with all its assumptions (from the main text, and the appendix restatement if there is one).
- Optionally: which result the work depends on most, and the meaning or range of any symbol the text leaves unclear (e.g. "β is between 0 and 1").

If the statement or its assumptions are missing, ask for them first. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which proofs matter most, which symbol domains to supply). **You are the checker**: careful reading finds most real errors; the method below makes the reading systematic and the report honest. Detailed rules are in [references/checking-rules.md](references/checking-rules.md); the non-mechanical checklist is in [references/structural-audit.md](references/structural-audit.md).

1. **Pick the load-bearing proofs.** The ones the main result rests on, not all of them. Say which you chose and why.
2. **Cut each proof into steps** (one inference each; a justification like "By Jensen," belongs to the display after it; each row of a multi-line display is a step; each relation in a chain is a claim). Number them so findings can point to them.
3. **Record symbol domains.** For each symbol, note where its range is stated (quote it), whether it is implied by the text (e.g. a summation index), supplied by the student, or **unknown**. Read the domain where the step is, not where the letter first appeared. List unknown domains that matter and ask the student about the most important ones.
4. **Check every displayed chain, one relation at a time.** Each =, ≤, < must follow from the line before plus something stated. The middle relations of long chains are where slips hide: a lost factor, a constant halved, a square dropped, ≤ where only ≥ holds. Check both the step the author made (row to row) and what the chain claims overall (first to last; = then ≥ gives ≥, but ≤ then ≥ gives nothing).
5. **Trace every hypothesis.** For each hypothesis of the statement, find the step that uses it. Then the reverse: for every step that needs a condition (a sign, a range, non-zero, positivity, "for all large N"), find where it was assumed. A condition used but never stated, or stated in the main text and lost in the appendix restatement, is the most common real defect. Work the structural audit: hypothesis use, induction coverage, quantifier order, inequality direction, edge cases, proof-of-the-wrong-statement.
6. **Check every cited result.** Are its hypotheses met where it is applied? (A theorem applied at one width when it needs all large widths; at β ≠ 0 when it needs β > 0; Jensen in the wrong direction.)
7. **Back each finding with a witness**: concrete values satisfying every stated hypothesis that make the step false (show both sides' values), or the one-line derivation of the correct form. Use exact fractions, never 0, 1 or −1 as sample values, stay inside stated domains, test endpoints for inequalities, and report the smallest counterexample. If a code or analysis tool is available, use it for the arithmetic; otherwise work it out step by step and show the working.
8. **Translate twice before calling a step false.** Write your reading of the step next to the source. Before reporting a step as false, re-read and re-translate it independently and re-check; both must refute. If they disagree, the verdict is UNVERIFIED.
9. **Never report a counterexample at a point the work excludes.** A symbol whose domain was never stated cannot refute a step: report "refutation blocked: domain of β not stated", ask for it, and re-check once supplied.
10. **Decide what each finding does to the result** and grade it (below). For a false step, ask whether its conclusion is used downstream at a point where it still fails; a false step is a claim about the step, not the theorem.
11. **Optional Lean certificate.** For serious findings, offer to write a Lean 4 + Mathlib file that certifies the defect (procedure and fidelity list in the rules reference). The student can compile it in the official Lean 4 web editor in a phone browser; ask them to paste back any errors. Mark the finding certified only once they report it compiles with no `sorry` and only standard axioms.

### Verdicts for each finding

- **The step is false**: and whether the result survives (the false step's conclusion may only be used where it still holds).
- **The licence is missing**: the step may be true, but a condition it needs is nowhere assumed.
- **Cannot check**: measure-theoretic or asymptotic reasoning with no stated bound, an expectation over an unspecified distribution, an undefined operator. A finding, not a pass.

### Severity ladder (short form)

| Level | Meaning |
|---|---|
| CRITICAL | Counterexample under a faithful (twice-checked) translation inside the **stated** domain, or a structural break (induction with no base case, claims depending on each other in a cycle). The step is false; the theorem may still stand. |
| MAJOR | Licence missing: unstated condition, unjustified limit interchange, named result's hypotheses not established, restatement with different hypotheses, refutation blocked by an unknown domain. |
| LOCAL | False where it stands, but a non-final chain row whose every later row was independently confirmed. |
| MINOR | Impedes checking: undefined symbol, dangling reference, notation slip. |
| WEAK | Not refuted by sampling alone, or refuted under an approximate translation. Not verified. |
| UNVERIFIED | Could not be reached. A finding, not a pass. |
| SKIP | Not an inference, or confirmed by exact algebra. |

### Honesty rules

- Nothing here certifies a proof. A clean read is "no error found in the steps checked", never "the proofs are correct".
- A sampling check that passes is "NOT REFUTED at k points inside the stated domain", never "verified".
- Only exact algebra confirms an equality; only a proof confirms an inequality.
- A cluster of UNVERIFIED steps in one proof is the headline, not a footnote.
- Say which findings rest on a concrete witness and which on reading the argument.
- Never invent a statement, lemma, equation number or quotation that is not in the provided text.

## Output

```markdown
# Proof check: <title or claim>

## Coverage
| | |
|---|---|
| Claims / proofs examined | <a> / <b> (load-bearing: <list>) |
| Steps | <n>, of which <m> are inferences |
| Checked by witness or algebra | <k> of <m> |
| Checked by reading only | <r> |
| Could not check (and why) | <u>: <reasons, e.g. expectation over unspecified measure ×3, asymptotic ×2> |
| Symbols with unknown domain | <list> |

## Findings
### <SEVERITY> (<count>)
**<Claim>, step <id>**
> <verbatim quote of the step>

- **What is wrong:** <…>
- **Witness:** <values with both sides evaluated, or the correct one-line derivation>
- **Verdict:** step is false / licence is missing / cannot check
- **Effect on the result:** <does the result survive; where the conclusion is used>
- **Basis:** witness / reading; translation checked twice: yes/no; Lean: certified / not certified (why)

## Per-step table
| Step | Claim | Verdict | Severity | Note |

## What this check cannot tell you
- It can refute a step and name a missing licence; it almost never certifies a theorem.
- UNVERIFIED steps were not examined by any check.
```

For a short derivation (a few lines of homework), a compact version is fine: the per-step table plus findings, with the coverage line kept.

## Limits of the phone version

The original pairs this reading method with a script that parses the LaTeX into a step ledger and runs hygiene checks (claim cycles, missing base cases, restatement drift, unproven non-zero denominators), optional SymPy, Z3 and finite-difference engines, a two-translation adjudication by independent sub-agents, and Lean compilation on the user's machine. Here Claude applies the same rules by hand in the chat (or with a code tool if available), does the second translation itself, and Lean files are written for the student to compile in a browser-based editor rather than compiled automatically.
