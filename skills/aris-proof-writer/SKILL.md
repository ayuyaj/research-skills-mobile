---
name: aris-proof-writer
description: Writes rigorous, honest mathematical proofs of theorems, lemmas, propositions and corollaries from a stated result and its assumptions, fills in missing steps of a proof sketch, or decides whether a claimed proof can actually be completed. Use when the student asks to prove a statement, complete or check a proof, or find out whether a claim is true as stated; it returns a full proof, a corrected claim with proof, or a report of what blocks the proof.
license: MIT
---

# Proof Writer

Writes a mathematically honest proof package, not a polished fake proof. If the statement cannot be proved as written, it says so, and repairs it or explains what is missing.

## What to give me

- The exact statement to prove (theorem, lemma, proposition or corollary). Typed, pasted, or a clear photo of handwritten or printed work.
- The assumptions and definitions it relies on.
- Optionally, a proof sketch, a partial proof, or the strategy the student has in mind.
- Optionally, the desired style: concise, appendix-ready, or full detail (full detail is the default for learning).

If the statement or assumptions are missing, ask for them one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (for example, whether to accept a weaker claim or add an assumption).

Produce **exactly one** of:
1. a complete proof of the original claim,
2. a corrected claim plus a proof of the corrected claim, or
3. a blockage report explaining why the claim is not currently justified.

If notation or assumptions are ambiguous, state the exact interpretation being used before proving anything.

### Step 1: Gather the proof context
Extract the exact claim, the assumptions, the notation, any sketch or partial proof, and any nearby lemmas (helper results) the draft depends on. If the student mentions lemmas or notes they have not shared, ask for them.

### Step 2: Normalize the claim
Restate the exact claim, all assumptions (kept separate from the conclusions), and all symbols in the claim.

Identify hidden assumptions, undefined notation, ambiguities about scope, and whether the sketch proves the full claim or only a weaker version.

Keep the student's original statement unless a change is explicitly needed. If a stronger-looking or cleaner internal formulation is used only to make the proof easier, keep it as a proof device and do not silently replace the original claim.

### Step 3: Feasibility triage
Before writing a proof, give the claim exactly one status:
- `PROVABLE AS STATED`
- `PROVABLE AFTER WEAKENING / EXTRA ASSUMPTION`
- `NOT CURRENTLY JUSTIFIED`

Check explicitly:
- Does the conclusion actually follow from the listed assumptions?
- Is any cited theorem being used outside its conditions?
- Is the claim stronger than what the available argument supports?
- Is there an obvious counterexample, boundary case, or quantifier failure (quantifiers are "for all" and "there exists"; swapping their order changes the meaning)?

If the claim is not provable as stated, do not fabricate a proof. Do not silently strengthen the assumptions or narrow the claim just to make the proof work.

### Step 4: Build a dependency map
Choose a strategy, for example: direct proof, contradiction, induction, construction, reduction to a known result, a coupling or probabilistic argument, or chaining inequalities.

Then write a dependency map: the main claim, the intermediate lemmas needed, the named theorems or inequalities to be cited, which assumptions each nontrivial step depends on, and the boundary cases that must be handled separately. If one step is substantial, isolate it as a lemma rather than burying it in a sentence.

### Step 5: Write the proof
Write it in the chat in the structure under Output. If the student shares an existing proof draft, update the relevant section rather than duplicating it.

Rigor requirements:
- Never use "clearly", "obviously", "it can be shown", "by standard arguments" or "similarly" to hide a gap.
- Define every constant and symbol before use.
- Check the order of quantifiers carefully.
- Handle degenerate and boundary cases explicitly (for example zero, empty sets, equality cases), or state why they are excluded.
- When using a standard fact, name it and say why its assumptions hold here.
- Use `$...$` for inline math and `$$...$$` for displayed equations; never write math as plain words. If the chat does not render it, the LaTeX is still readable.
- If the proof uses an equivalent normalization that looks stronger than the original statement, label it as a proof device and keep the original claim separate.
- If a code or analysis tool is available, it may be used to test the claim on examples or search for a counterexample; this supports but never replaces the proof.

### Step 6: Final verification
Before finishing, check that:
- the statement exactly matches what was actually shown;
- every assumption used is stated;
- every nontrivial implication is justified;
- every inequality points the right way;
- every cited result applies under the stated assumptions;
- edge cases are handled or explicitly excluded;
- nothing depends on an unproved lemma.

If a key step still cannot be justified, downgrade the status and write a blockage report instead of forcing a proof.

## Output

```md
# Proof Package

## Claim
[exact statement]

## Status
PROVABLE AS STATED / PROVABLE AFTER WEAKENING / NOT CURRENTLY JUSTIFIED

## Assumptions
- ...

## Notation
- ...

## Proof Strategy
[chosen approach and why]

## Dependency Map
1. Main claim depends on ...
2. Lemma A depends on ...
3. Step k uses ...

## Proof
Step 1. ...
Step 2. ...
Therefore the claim follows. ∎

## Corrections or Missing Assumptions
- [only if needed]

## Open Risks
- [remaining fragile points, if any]
```

By outcome:
- **Provable as stated:** the full structure above with a complete proof.
- **Original claim too strong:** why it is not justified, the corrected claim, the minimal extra assumption if one exists, and a proof of the corrected claim.
- **Cannot be completed honestly:** `Status: NOT CURRENTLY JUSTIFIED`, the exact blocker (missing lemma, invalid implication, hidden assumption, or a counterexample), what extra assumption, lemma or derivation would finish it, and a corrected weaker statement if one is available.

End with a short summary: the status and whether the original claim survived unchanged. If the app can create files, offer the package as a downloadable `.md` file as well.

Key rules: never fabricate a missing step; prefer weakening the claim over overclaiming; separate assumptions, derived facts, heuristics and conjectures; if the statement is false as written, say so and give a counterexample or repaired statement; mark remaining uncertainty in `Open Risks` instead of hiding it in polished prose; correctness matters more than brevity.

## Limits of the phone version

The original wrote the proof to a file in the student's project folder and could send proof obligations to a Lean (computer proof checker) formalization skill. Here the proof is written in the chat and is checked by careful reasoning only, not by machine.
