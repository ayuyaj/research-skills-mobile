# Memo types: purpose, structure, prompts

Five memo types, each with a purpose, a scaffold, and the interpretive slots the researcher owns. Scaffolds include the evidence (codebook entries, verbatim units, codings) and leave the *interpretation* to the researcher. If the researcher asks for a draft, each interpretive sentence must start with `> [DRAFT — yours to own, edit, or delete]`.

All memos share the header and linking conventions in [format-and-index.md](format-and-index.md).

---

## `definitional`: what a code or category means

**Purpose.** Pin down the meaning and boundary of a single code or category. This is where a code earns its inclusion and exclusion criteria *in the researcher's own words*, before they are written formally into the codebook (Charmaz 2014, Ch. 7: define the code, specify its properties, spell out the conditions under which it arises).

**Scaffold.**

```markdown
## What this code captures
<codebook brief/full definition, copied for reference>

## Properties and dimensions
- <property 1 — researcher fills: e.g. intensity, who is involved, when it happens>
- <property 2 — researcher fills>

## Boundary — what it is NOT
<the neighbouring codes and the distinction; cite counter-example units if available>

## Grounding cases
- <unit_id>: "<verbatim quote>" — <coding, confidence>
- ...

## Open questions
<what still needs deciding to make the definition usable by another coder>
```

---

## `comparative`: constant comparison

**Purpose.** Make a comparison explicit: two units, two codes, two participant groups, or the same code at two points in the data. Constant comparison (comparing incident with incident) is the engine of the analysis (Charmaz 2014, Ch. 5); the comparative memo records *what the comparison reveals*.

**Scaffold.** First a side-by-side table of the two things compared (verbatim text and coding for units; definition and cases for codes):

```markdown
| | <A> | <B> |
|---|---|---|
| Text / definition | "<verbatim>" | "<verbatim>" |
| Coding (confidence) | <code> (<0.xx>) | <code> (<0.xx>) |
| Coder rationale | <…> | <…> |

## What differs
<the dimension(s) on which they diverge — researcher fills>

## What it means for the analysis
<the analytic implication — researcher owns; mark drafts>
```

Seed this memo from a list of disagreement cases or of especially typical (exemplar) cases when the student has one.

---

## `reflexive`: preconceptions and position

**Purpose.** Bring the researcher's own lens into view. Charmaz (2014, Ch. 6, "Wrestling with Preconceptions") treats this as part of credible interpretive coding, not an optional confession. A specific trigger (Smirnov 2024): **disagreement between an AI coder and the human** works as a mirror; where they diverge often reveals an unstated assumption on one side.

**Scaffold.**

```markdown
## The prompt for this memo
<what surprised, unsettled, or confirmed an expectation — and the evidence>

## Disagreement mirror (if seeded from disagreement cases)
- unit_id <id>: I coded <X>, the AI/second coder coded <Y>. The divergence suggests <assumption?>
- ...

## My position relative to this material
<background, earlier findings, expectations, personal stake — researcher owns; mark drafts>

## How this might be shaping the coding
<researcher owns; mark drafts>
```

Provide the disagreement evidence and the prompts; the reflexive content is the researcher's.

---

## `integrative`: relationships between categories

**Purpose.** Move from codes to theory. The integrative memo maps how categories relate (sequence, condition, cause, contrast, hierarchy) and is where codes are *raised to categories* (Charmaz 2014, Chs. 7–8).

**Scaffold.**

```markdown
## Categories in play
<list, with one-line descriptions from the codebook>

## Proposed relationships
<researcher sketches the model: A comes before B; C is a condition for D; ... — researcher owns; mark drafts>

## Evidence for / against each relationship
- <relationship>: supported by <unit_ids>; strained by <unit_ids>
- ...

## What would falsify this
<the pattern that would contradict it — the negative cases to look for next>
```

A simple Mermaid diagram of the proposed relationships may be added if the student wants one; label it as the student's model.

---

## `decision`: why a code changed

**Purpose.** Record the reasoning behind a change to the coding scheme (split, merge, rename, drop, criterion change) *at the moment it is made*. This is the human-written record that a later codebook revision can cite, and it makes the analysis defensible.

**Scaffold.**

```markdown
## Decision
<split | merge | rename | drop | criterion change> affecting <code(s)>

## Why now
<the evidence that prompted it: unclear definition, a cluster of coder disagreements, many borderline cases, negative cases — cite unit_ids>

## What changes
<before → after, in the researcher's words>

## Expected effect and risk
<what should improve; what might break — researcher owns; mark drafts>

## Link
<the codebook version this concerns; the proposed revision if one exists>
```

Every non-trivial codebook change should have a decision memo.

---

## Choosing the type

If the request is ambiguous, ask once, offering the five types with one-line descriptions. One piece of thinking sometimes spans types (a disagreement prompts both a comparative and a reflexive memo): write both, linked with `[[...]]`, rather than cramming one memo.
