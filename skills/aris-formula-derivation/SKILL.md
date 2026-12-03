---
name: aris-formula-derivation
description: Turns scattered equations and theory notes into one coherent derivation with stated assumptions, labelled steps and a single organizing quantity, or a blocker report explaining honestly why the notes cannot yet support one. Use when the student wants to derive a formula, build a line of theory, organize assumptions, make messy formula notes logically connected, or rewrite notes as a clean formula document, especially when the target is not yet fixed. For proving an exact, settled claim, a proof-writing skill fits better.
license: MIT
---

# Formula Derivation

Builds an honest derivation package (a write-up that shows how a formula follows from clear starting points), not a polished story that hides gaps. If the notes do not support a clean derivation, it says so and explains what is missing.

## What to give me

- What the student wants to derive or explain: a formula, a relationship, or a line of theory.
- Their current notes: typed equations, pasted text, a photo of handwritten working, or an attached document.
- Any assumptions and symbols they already use.
- Optionally, the purpose: an internal note to get the logic straight, a paper-style or report-style theory section, or just a check of whether the notes hold together.

If the target is unclear, ask about it first. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which quantity to build on, which assumptions to accept).

Produce **exactly one** of:
1. a coherent derivation package for the original target,
2. a reframed derivation package with a corrected object, assumptions or scope, or
3. a blocker report explaining why the current notes cannot yet support a coherent derivation.

The status is one of: `COHERENT AS STATED` | `COHERENT AFTER REFRAMING / EXTRA ASSUMPTION` | `NOT YET COHERENT`.

If the target, the object, the notation or the assumptions are ambiguous, state the exact interpretation being used before deriving anything.

### Step 1: Gather the context
From what the student gave, extract: the target formula or theory goal, the current chain of formulas, the assumptions, the notation, known blockers, and the desired output style. If the student refers to notes they have not shared, ask them to paste or photograph them.

### Step 2: Freeze the target
State explicitly:
- what is being explained, derived or supported;
- whether the immediate goal is an **identity** (exact algebra), a **proposition** (a claim that needs conditions), an **approximation**, or an **interpretation** (what a formula means in words);
- what the derivation should output at the end.

Do not start manipulating symbols until this is fixed.

### Step 3: Choose the invariant object
Pick the single quantity that should organize the whole derivation (the "invariant object": the thing every step is about). Typical choices: an objective, utility or loss; a total cost, energy or welfare; a conserved quantity or state variable; an expected metric, effective rate or effective cost.

If the notes start from a narrower quantity, decide explicitly whether it is the true top-level object, a proxy (a stand-in), a local slice (one special case), or an approximation. Do not let a convenient proxy silently replace the real object.

### Step 4: Normalize assumptions and notation
Restate all assumptions, all symbols, regime boundaries or special cases, and which quantities are fixed, adaptive or state-dependent.

Identify hidden assumptions, undefined notation, scope ambiguities, and whether the current chain already mixes exact steps with approximations.

Keep the student's notation unless a clean-up is needed for coherence. If a cleaner internal formulation is used, treat it as a derivation device, not a silent replacement of the student's target.

### Step 5: Classify every step
For every nontrivial step, decide whether it is:
- **identity**: an exact algebraic rewrite;
- **proposition**: a claim that needs conditions;
- **approximation**: a simplification or stand-in model;
- **interpretation**: the meaning of a formula in words.

Never merge these categories without signalling the switch. If a part is only interpretation, do not present it as mathematically proved.

### Step 6: Build a derivation map
Choose a strategy, for example:
- definition → substitution → simplification
- basic law → intermediate variable → target expression
- global quantity → small change (perturbation) → decomposition
- exact model → approximation → readable closed form
- general dynamic object → simplified slice → local result → back to the general case

Then write the map: the target, the intermediate identities or lemmas (helper results) needed, which assumptions each nontrivial step uses, where approximations enter, and where special and general cases split or merge.

If a decomposition (splitting into parts) is needed, derive it from the chosen global quantity. Do not make a split appear from nowhere out of one local variable.

### Step 7: Write the derivation document
Write it in the chat in the structure under Output. If the student shares an existing derivation draft, update the relevant section instead of duplicating it. Do not rewrite the student's report or paper sections unless asked.

Writing rules:
- Never hide gaps with "clearly", "obviously" or "similarly".
- Define every symbol before use.
- Mark approximations explicitly.
- Keep the derivation body separate from remarks.
- If the true object is dynamic or state-dependent but a simpler slice is analysed, say so.
- If a line is only heuristic (a rule of thumb, not proved), label it honestly.
- Write math with `$...$` inline and `$$...$$` for displayed equations. If the chat does not render it, the student can still read the plain LaTeX.
- If a code or analysis tool is available, it may be used to check algebra or test a formula numerically; otherwise check by hand and show the working.

### Step 8: Final verification
Before finishing, check that:
- the target is explicit;
- the invariant object stays the same across the derivation;
- every assumption used is stated;
- each step is correctly labelled identity / proposition / approximation / interpretation;
- the derivation never silently switches objects;
- special and general cases still belong to one line of theory;
- the conclusion states where it is valid, and any unresolved step is named.

If the derivation still lacks a coherent object, stable assumptions, or an honest path from premises to result, downgrade the status and write a blocker report instead of forcing a clean story.

### When to hand over to a proof
This skill fits when the student says things like "I don't know where to start this derivation", "which quantity should this formula start from?", "help me make the theory flow", "turn these notes into a formula document for my paper", or "these formulas don't connect logically". Move to a rigorous proof only once the exact claim, assumptions and notation are settled.

## Output

```md
# Derivation Package

## Target
[what is being derived or explained]

## Status
COHERENT AS STATED / COHERENT AFTER REFRAMING / NOT YET COHERENT

## Invariant Object
[top-level quantity organizing the derivation]

## Assumptions
- ...

## Notation
- ...

## Derivation Strategy
[chosen route and why]

## Derivation Map
1. Target depends on ...
2. Intermediate step A uses ...
3. Approximation enters at ...

## Main Derivation
Step 1. ... [identity / proposition / approximation / interpretation]
Step 2. ...

## Remarks and Interpretation
- ...
```

State each condition where the argument uses it. Add an `## Open Risks` section only when a specific unresolved issue remains.

By outcome:
- **Coherent as stated:** finish with the result under the stated assumptions.
- **Close but not coherent yet:** give the exact mismatch, the corrected invariant object, assumption or scope, and the reframed package.
- **Cannot be made coherent honestly:** `Status: NOT YET COHERENT`, the exact blocker (missing object, unstable assumptions, notation conflict, unsupported approximation, or a theorem-level claim without enough conditions), and what extra assumption, reframing or intermediate derivation would be needed.

End with a short summary: the status, and whether the target survived unchanged or was reframed. If the app can create files, offer the package as a downloadable `.md` file as well.

Key rules: never fabricate a coherent derivation the notes do not support; prefer reframing over overclaiming; keep one invariant object across special and general cases where possible; treat simplified constant-parameter cases as analysis slices, not the main object; coherence matters more than elegance.

## Limits of the phone version

The original wrote the package to a file in the student's project folder and could hand a settled claim to a Lean (computer proof checker) formalization skill. Here the package is written in the chat, and no machine-checked proof is produced.
