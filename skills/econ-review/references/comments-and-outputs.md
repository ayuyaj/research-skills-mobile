# Comment style and output templates

## Detailed-comment fields (both reports, fixed order)

1. **Issue:** one sentence, paper-specific diagnosis.
2. **Relevant text:** the shortest sufficient evidence. Verbatim passages and faithful transcriptions as block quotes; your observations, comparisons, computations and checked absences as unquoted notes (never dressed up as manuscript text). A quotation starts and ends at a sentence or clause boundary (or marks omissions with an ellipsis) and keeps every word the concern depends on; join lines broken by PDF line wrapping. Leave a blank line after the block quote.
3. **Concern:** in complete sentences, what the evidence establishes, where it stops, the missing step, and the paper-specific consequence. Do not just repeat the issue.
4. **Suggestions:** the minimum repair first; how it resolves the concern; and, only if the broader claim is kept, one decisive check and what each plausible result would mean. Label optional strengthening as optional.
5. **Status:** `[Pending]`, always last.

For a contradiction, keep the exact operative words on both sides (direction, rounding, qualifiers, domain, timing, units, benchmark); if exact wording dissolves it, narrow or delete the comment. For an omission, quote the nearest statement that creates the need for disclosure and describe the checked scope in Concern. For overclaims, name the other locations with the same wording in Concern.

## Reader-decision style

Each substantive comment answers: what decision or interpretation does a reader need to make; what the evidence establishes and where it stops; which claim, estimate, proposition or counterfactual is affected; the minimum repair (and one decisive check only if the broader claim stays); what observable revision would close it. Prefer: "The current evidence establishes X; it does not yet establish Y."

Make every comment self-contained, walking through: what the paper says → what follows → which step does not follow → why it changes the interpretation → how the revision closes the gap. Critical and major comments normally need three to six sentences in Concern; editing comments can be compact.

Clarity register (a competent economist outside the subfield):
- Begin Concern with the observed gap or consequence, not a test name or a meta-phrase ("The reader needs to", "This matters because", "The concern is").
- Expand non-obvious acronyms you introduce, at first use in each comment; briefly gloss what a named test or estimator checks before recommending it.
- State consequences in paper-specific terms (which estimate, sign, proposition, exhibit or population could change), not "threatens identification".
- State each repair once.

Variants: for theory, name the assumption, definition, domain, proof step, equilibrium object and verbal claim that must share scope, and ask for the smallest missing lemma, domain restriction or corrected statement. For structural work, distinguish identified, calibrated, assumed, validated and extrapolated objects. For macro, name the aggregate object, accounting or equilibrium relation, shock normalization, units, horizon and information set. Minor corrections: one compact paragraph with the exact replacement; no rebuttal or robustness battery.

Tone and titles: describe the manuscript, not the authors; consequence-centred titles; avoid "invalid", "incorrect", "severe", "fatal", "obvious", "fundamental" unless formally proven; no boilerplate openings ("As written", "There seems to be an issue", "The document would benefit from"); no courtroom phrasing; keep acronyms, names, exhibit labels and math symbols intact; write math with `$...$`; vary cadence; sound like an engaged human referee, not an audit engine. Do not show internal IDs, "coverage unit", "verification passed" or similar workflow words.

Avoid these phrases: "As written,"; "The strongest author-side defense is that"; "A proportionate repair is to"; "the authors fail to"; "the authors ignore"; Suggestions openings such as "I suggest", "I recommend", "To address this issue", "A possible fix is". Re-read the whole section for repeated openings before delivering.

Repair rules: primary repair before optional strengthening; more than three actions → separate minimum repair, decisive check, optional strengthening; every critical or major comment has a clear resolution condition; prefer a no-new-data wording or disclosure fix when it fully resolves the scope.

## Routing between channels

- Substance (referee report): load-bearing clarity problems, source-support and citation-accuracy problems, anything that changes a scientific object, claim or interpretation.
- Editing comments: objective grammar, spelling, article use (a, an, the), agreement, punctuation, hyphenation, cross-references and numbering, terminology consistency, typography, exhibit range references (e.g. "columns 1–6" when the table has 5), and optional style. Check the page image before keeping anything that might be a line-wrap or text-extraction artifact. Group repeated mechanical errors by correction rule and list every location.
- Style suggestions name the passage's current job, why the wording obstructs it, and a concrete replacement; mark them optional unless they affect interpretation. Do not enforce one voice or ban the passive.

## Referee report template

```markdown
# Referee Report

## Overall assessment
[Question, design or model, evidence, main answer, verified contribution, specific strengths, bottom-line credibility judgment.]

## Recommendation and main grounds
**Recommendation**: [Reject / Weak R&R / Strong R&R / Accept / Not assessed]

[Why it follows, what is repairable, what observable revision would change it.]

## Issues that could prevent publication
### 1. [Principal concern title]
[Claim, evidence delivered, exact gap, consequence, repairability, upgrade condition, and which detailed comments it groups.]

## Other major issues
[Every posture-material finding not grouped above.]

## Is the argument convincing?
[Which links in the claim-evidence-warrant chain convince, which are provisional, and the smallest changes that would persuade.]

## Closest literature and key differences
[Only when verified comparators matter; see the literature reference.]

## Detailed Comments (N)

### 1. Section 3.1: [short issue title]

**Issue**: ...

**Relevant text**:
> ...

**Concern**: ...

**Suggestions**: ...

**Status**: [Pending]
```

N is the actual number of surviving substantive comments, ordered by rank (all critical, then major, then minor, then info), numbered consecutively. Headings use a readable location (section, table, figure, equation, page), never internal IDs.

## Editing comments template

```markdown
# Editing comments

## Editing assessment
[Reader-facing diagnosis, specific strengths, overall revision priority.]

## Highest-return editing revisions
[Three to five ranked actions, referring to comment numbers where useful.]

## Section-by-section reader audit
[For each relevant section: its job, what works, reader friction, revision direction. Check: title names the object; abstract gives the answer and an interpretable magnitude; introduction states question, answer and contribution early; paragraphs lead with their point; transitions explain why the next exercise is needed.]

## Terminology, definitions, and notation
[Canonical terms, group labels, units, horizons, abbreviations, variables, cross-reference style.]

## Tables and figures as writing
[Self-contained captions, titles, units, continuation headings, accessibility, layout.]

## Mechanics and copyedit inventory
[Exact corrections grouped by rule, with readable locations.]

## Style and writing improvements
[Concrete optional or recommended revisions, plus a redundancy map: repeated framing or results passages, and the best home for each.]

## Detailed Editing Comments (N)

### 1. Section 2: [short writing issue title]

**Issue**: ...

**Relevant text**:
> ...

**Concern**: ...

**Suggestions**: [exact replacement]

**Status**: [Pending]
```

Add `## Journal fit and submission strategy` only when the student asked for it.

## Fix plan template

```markdown
# Fix plan

Objective: improve the paper for [venue / tier / intended audience] by resolving the verified concerns below. Work from P0 to P2; a later review checks each revision against its "Done when" condition.

## P0: before submission
- [ ] **Comment 1: [title]**
  - Steps: ...
  - Affects: [sections, equations, tables, figures, code]
  - Depends on: ...
  - Effort: hours / days / weeks / new data / not estimable
  - Done when: [observable condition]
  - Payoff: [objection pre-empted, why it matters]
  - Feasible with current design: yes / no

## P1: strengthens the paper
...

## P2: optional polish
...
```

P0 holds every critical and other essential issue (critical first); P1 major correctable items by payoff relative to effort; P2 minor items. Every comment from both reports appears exactly once. For an unfixable issue, state the portfolio choice (redesign, narrow the claim, collect new evidence, or retarget) instead of a long task list.

## Final consistency check before delivery

- Every section, appendix item, table and figure was checked or explicitly bounded (state which in a short note at the end of the chat message, not inside the reports).
- Every comment has exact evidence, a concrete repair and a closing condition.
- No quotation, number or citation is unverified; hand-computed numbers are labelled.
- Report, editing comments and fix plan agree, with each finding exactly once.
- The last full sweep found nothing new.
