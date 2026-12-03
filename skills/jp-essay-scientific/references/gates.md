# Step gates, mechanical tells and style notes

A gate checks only what can be checked mechanically: presence, counts and matches. A step is done when its gate is PASS. Print each gate like this:

```
Gate: outline — FAIL
- point 4 has no sentence
- id "smith2020" is cited but has no Sources block
```

## Gates

| Gate | After step | PASS when |
|------|------------|-----------|
| question | 1 | Question, reader, length (at least 500 words), language and citation style are all recorded (plus working mode). |
| sources | 2 | At least three sources; each has id, Link, Cite, Reference and non-empty Notes; every source was actually opened and read in this chat (or supplied by the student as a file or pasted text); all sources are published works. |
| outline | 3 | A thesis sentence; a carrier and a puzzle; one point per 80 to 250 words of target length; every cited id exists in Sources; Outline review says APPROVED. |
| draft | 4 | Length up to 15% over the target; no headings; no mechanical tells (below) outside quotes; every `[@id]` exists in Sources. |
| recall | 5 | One recall sentence per draft paragraph, in the reader's own words (not copied phrases); what the reader took away; where they would have stopped reading. |
| outline2 | 6 | Outline 2 is well formed (thesis plus one sentence per point) and Draft 2 has exactly one paragraph per point; `[@id]` tags kept. |
| rewrite | 7 | One block per flawed span in Edits; each has three distinct versions or a reason it stands; every chosen version appears in the text. |
| facts | 8 | Every claim in Facts is marked supported (with a source id), fixed or cut; every supported claim is still in the text; no cut claim remains. |
| final | Final | Has a title; length between 90% of the target and the target; every quotation matches the Notes word for word; no mechanical tells; no `[@id]` left; every in-text citation has a References entry and every References entry is cited. |

Word counts: if a code or analysis tool is available, use it. Otherwise count paragraph by paragraph and show the totals.

## Mechanical tells (must not appear outside quoted source text)

- **AI vocabulary:** words that mark generic machine prose, such as delve, tapestry, testament, pivotal, crucial, realm, landscape (used figuratively), underscore, multifaceted, intricate, showcase, foster, navigate (figuratively), ever-evolving.
- **Filler:** "it is important to note that", "it is worth mentioning", "in today's world", "at the end of the day".
- **Stock openers:** "In conclusion", "Imagine a world", "Have you ever wondered", "Since the dawn of time".
- **"serves as"** used instead of "is".
- **"not X but Y"** constructions ("It's not about speed, it's about accuracy").
- **Dashes used as punctuation** (em or en dashes joining clauses); use a full stop, comma, colon or brackets instead. Number ranges such as 5–10 are fine.
- **Duplicated sentences.**
- **Three sentences in a row with the same opening word or phrase.**
- **A closing paragraph that only summarises** instead of answering the puzzle.

## Warnings (flag, then decide)

- A paragraph with more than five figures (numbers).
- A sentence over 40 words.
- Staged run-ups: "And the result?", "The answer? Simple."
- A paragraph ending in a sentence fragment.
- Curly quotes mixed with straight quotes (keep one kind).
- Heavy use of parentheses.

## Style notes

- Classic style: the writer shows the reader something true, as if pointing at it. Concrete before abstract.
- One word per meaning: once a term is chosen, keep it; do not switch to synonyms for variety.
- Short words over long ones; cut words that do no work; active voice where it is clearer.
- For an academic reader: the field's exact term; claims scoped to population, method and effect size; hedges only for real limits of the evidence.
- At most one named study per paragraph; let the case carry the reader.

## Source notes format (Step 2)

```
## <id>
Link: <url or DOI>
Cite: <in-text citation exactly as it will appear>
Reference: <full entry in the agreed style>
Notes:
<findings, methods, sample sizes, numbers, short verbatim quotes in quotation marks>
```

## Research notes (Step 2)

```
Sceptic asks: ...
Newcomer asks: ...
Expert asks: ...
Strongest objection: ...
Gaps: ...
```
