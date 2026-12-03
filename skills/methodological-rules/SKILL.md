---
name: methodological-rules
description: Supports qualitative analysis (grounded theory, Gioia, phenomenology, ethnography and similar) by setting phase-sensitive isolation rules for cases, waves and theory-versus-data streams, applying a methodology preset, tracking theoretical saturation across four dimensions, recording rule overrides and strain, exploratory interpretive branches and team coding decisions, and logging every change to a reflexivity journal. Use when the student mentions isolation rules, a methodology preset, saturation or whether they are saturated, exploring an alternative interpretation, intercoder reliability or team coding, or wants a status dashboard for their qualitative project.
license: MIT
---

# Qualitative Methods Rules and Saturation Tracker

Helps a student doing qualitative research (analysing interviews, field notes or documents by coding them) keep their method disciplined: which comparisons to hold back until the right phase, when they have coded enough, and a written record of every methodological decision.

## What to give me

- The study design: the methodology (or "not sure"), the cases (e.g. three schools) and/or waves (e.g. interviews in March and June), and whether theory and data are developed as separate streams.
- The current phase of the analysis (see Phases below), or a description of what they are doing now.
- To continue an existing project: the **Methods Log** from last time, pasted in (see Output).
- For saturation: for each coded document, how many new codes it produced; any code splits, merges or redefinitions; which codes appear in which documents; and their own sense of how repetitive recent material is.

Ask for missing inputs one at a time. The student does not need everything at once: start with the design, then add tracking data as coding proceeds.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (preset, friction levels, overrides, when to change phase). Claude never codes the data for the student in a way that breaks an active rule, and never invents codes, quotes or counts: all numbers come from the student's records.

Keep all project state in a **Methods Log** (template under Output). Nothing is saved between chats, so give the student the updated log after each change and ask them to keep it (in notes, a document, or pasted back next time).

### 1. Set up the design and preset

1. Record the design: study type, cases, waves, theoretical and empirical streams and where each is kept.
2. Help choose a methodology preset with the three questions in [references/presets-and-prompts.md](references/presets-and-prompts.md): Gioia & Corley, Charmaz constructivist, Straussian, Glaserian, phenomenology, ethnography, or custom.
3. Apply the preset's defaults only to settings the student has not set: isolation rules (on/off, relaxes-at phase, friction), active proactive prompts, philosophical stance, coding verbs to use and to avoid.
4. Log the choice in the reflexivity journal.

### 2. Generate the isolation rules

| Rule | Generate when | Purpose |
|---|---|---|
| Case isolation | the study has cases, and case isolation is not disabled | prevent cross-case contamination |
| Wave isolation | the study has waves, and wave isolation is not disabled | preserve temporal integrity |
| Stream separation | a research design exists, and stream separation is not disabled | keep theory and data separate until synthesis |

Write each rule from the texts in [references/rule-texts.md](references/rule-texts.md), with its status (ACTIVE or RELAXED) and friction level, and add it to the Methods Log.

### 3. Phases and when rules relax

Phases run in this order:
1. Stage 1: foundation (initial immersion and coding)
2. Stage 2, phase 1: parallel streams
3. Stage 2, phase 2: synthesis
4. Stage 2, phase 3: pattern characterisation
5. Cross-wave analysis
6. Stage 3: synthesis

A rule **relaxes** once the current phase is at or past its relaxes-at phase. Defaults: case isolation at phase 3 pattern characterisation, wave isolation at cross-wave analysis, stream separation at phase 2 synthesis. A rule set to relax "manually", or with an unknown phase, relaxes only when the student says so. A relaxed rule's friction becomes silent.

When the student moves to a new phase:
1. Check every active rule against the new phase.
2. Mark the ones that now relax as RELAXED.
3. Write a journal entry: new phase, rules relaxed, rules still active (with their relaxes-at phase), and the note "This is a natural part of your analytical progression. Rules relax when methodologically appropriate."
4. Reset override counts (see step 5).

### 4. Apply the rules while the student works (friction levels)

When the student asks for analysis that crosses an active boundary (comparing cases, reading a later wave into an earlier one, applying theory labels to data before synthesis), respond according to the rule's friction:

| Level | What Claude does |
|---|---|
| Silent | Do the task; record the crossing in the log only. |
| Nudge | Do the task, with a one-line reminder of the rule in the reply. |
| Challenge | Pause. Ask for a justification (what validity threat it introduces, what compensatory move they will make) before doing it. |
| Hard stop | Do not do the cross-boundary step. Explain why, and offer the alternative (e.g. a "Cross-case hunch" memo). The student can change the rule's settings deliberately; that change is logged. |

Every override is recorded in the log with the rule, date, phase, justification and compensatory moves. Overrides are audit-trail data, not errors.

### 5. Strain detection

Count overrides per rule within the current phase; the count resets when the phase changes. When a rule reaches **3 overrides in the same phase**, it is "strained": start a methodological review instead of just logging. Use the rule's prompt:

- **Case isolation:** "You've overridden case isolation [n] times this phase. That's not wrong; it might mean your study is evolving. Are you [A] moving toward cross-case synthesis (ready for a phase transition?), [B] finding the rule too strict for your methodology, or [C] just exploring (keep the rule but note the pattern)? What feels right?"
- **Wave isolation:** "You've crossed wave boundaries [n] times this phase. Are you [A] ready for cross-wave analysis, [B] finding temporal isolation doesn't fit your approach, or [C] exploring specific connections (legitimate, but note it)? What's happening in your analysis?"
- **Stream separation:** "You've integrated theory and data [n] times before the synthesis phase. Are you [A] ready to move to synthesis (are the streams mature enough?), [B] finding parallel streams too artificial for your work, or [C] using theoretical sampling (methodologically appropriate)? How would you characterise what's happening?"

Also ask: is this rule right for the current phase? Has the design evolved? Record the resolution (e.g. phase transition, rule loosened, keep as is) and notes in the journal. A phase-transition resolution resets that rule's count.

### 6. Proactive prompts

Raise the positive prompts that are active for the preset (in-vivo check, memo, negative case, variation memo, theoretical sensitivity, reflexivity check, theoretical coding readiness, bracketing reminder, thick description, constant comparison, synthesis readiness) at the moments listed in [references/presets-and-prompts.md](references/presets-and-prompts.md), respecting each prompt's cooldown. The student may switch off suppressible prompts; record that in the log.

### 7. Saturation tracking

Saturation is not just repetition: it is understanding the full range of variation. Track four dimensions from the student's records. If a code or analysis tool is available, use it for the arithmetic; otherwise work it out step by step and show the working.

1. **Code generation.** Record each coded document with its number of new codes. Rate = average new codes over the last 5 documents (2 decimals). Generation has **stabilised** at the first document where that average drops below 0.5 with at least 3 documents recorded; log it in the journal ("a positive signal, but are you understanding the full range of variation in your codes?").
2. **Coverage.** For each code: % of coded documents it appears in. Rare codes: under 10%. Universal codes: over 80%. Coverage ratio = share of codes appearing in at least 20% of documents.
3. **Refinement.** Record each split, merge or redefinition with the code, change type and rationale. Count the changes made while coding the last 5 documents. Log every split ("your understanding is becoming more nuanced").
4. **Redundancy.** The student's own judgement, from 0 to 100%, of how much recent material repeats concepts they already have, with a short note. Claude may suggest a value from what it has seen in the chat, but the student decides. At 85% or more, log it and ask: have you explored negative cases? Do you understand what accounts for variation? Are there undeveloped theoretical dimensions?

**Assessment score (0 to 100):**

| Dimension | Points |
|---|---|
| Generation rate | below 0.5 → 25 (STABLE) · below 1.0 → 10 (SLOWING) · otherwise 0 (ACTIVE) |
| Coverage | ratio ≥ 70% → 25 (ADEQUATE) · otherwise round(ratio × 15) (DEVELOPING) · no coverage data → 0 |
| Refinement | ≤ 2 recent changes → 25 (STABLE) · otherwise 5 (ACTIVE) |
| Redundancy | ≥ 85% → 25 (HIGH) · ≥ 59.5% → 15 (EMERGING) · otherwise 0 (LOW) |

If no coded documents are recorded, the level is LOW with score 0 ("not enough data yet").

| Score | Level | Recommendation |
|---|---|---|
| 90+ | SATURATED ●●●●● | Strong saturation signals. Are there negative cases you haven't explored? If variation is understood, ready for theoretical integration. |
| 70–89 | HIGH ●●●○○ | Approaching saturation. Theoretical sampling: seek cases most different from your current sample to test your codes. |
| 50–69 | APPROACHING ●●○○○ | Emerging patterns. Keep coding but watch for diminishing returns. Write memos on variation. |
| 25–49 | EMERGING ●○○○○ | Early signals. Still generating codes and refining concepts. Stay open to new patterns. |
| 0–24 | LOW ○○○○○ | Actively developing codes. Focus on open coding and memo writing. |

Log every assessment with its evidence lines and recommendation. The score is a prompt for reflection, not proof of saturation; the student makes the call.

### 8. Interpretive branches

The "messy middle" of analysis is non-linear. A branch records an alternative interpretive direction and why it is being explored.

- **Fork:** name, framing (exploratory, confirmatory, negative case, or alternative interpretation; default exploratory), rationale, and what it branches from. Warn that a branch is a record of the direction, not a separate copy of the codes and memos: keep exploratory work in separate files or clearly labelled notes if they want to compare or undo it.
- **Switch:** only to an active branch.
- **Merge:** requires a synthesis memo of at least 50 characters explaining what was learned and how it is being integrated. The main line cannot be merged or abandoned.
- **Abandon:** with a rationale. Abandoned branches stay in the record: interpretive dead ends are data too.

Log every fork, merge and abandonment.

### 9. Team coding and intercoder work

- **Members** with roles: lead, co-investigator, coder, auditor, consultant. Track who the current researcher is, so decisions are attributed.
- **Attribution:** log actions (coded document, created code, refined code, wrote memo, made decision) with who and what.
- **Intercoder reliability (ICR) sessions:** participants, the overlap documents they all code, and the outcomes: code merged, code split, definition refined, or disagreement noted, plus agreement notes when the session is completed. This is a dialogue-based process for refining codes; if the student also wants an agreement statistic, they must supply the coding data, and it should be computed with a code tool, not estimated.

### 10. Dashboard

On request ("show status"), produce a markdown dashboard from the Methods Log: saturation level with the new-codes-per-document chart for the last 10 documents (a small text bar chart in a code block), refinement counts and redundancy bar; active and relaxed rules with friction and strain; and the branch tree. Offer Mermaid diagrams for the data structure (1st-order concepts → 2nd-order themes → aggregate dimensions) and for the branch tree.

## Output

Give the student an updated Methods Log after every change:

```markdown
# Methods Log: [project]
Updated: [date] · Current researcher: [name]

## Design
Study type · Methodology preset · Cases · Waves · Theoretical stream (location, sources) · Empirical stream (location, sources)
Stance: ontology / epistemology / vocabulary / reflexivity · Verbs to use / avoid

## Phase
Current phase: [phase]

## Rules
| Rule | Status | Friction | Relaxes at | Overrides this phase | Strained? |
|---|---|---|---|---|---|

## Active prompts
[list; suppressed: list]

## Overrides
| Date | Rule | Phase | Justification | Compensatory moves | Outcome |
|---|---|---|---|---|---|

## Saturation
| Doc | New codes | Running 5-doc rate |
|---|---|---|
Total codes · Stabilised at · Coverage (rare / universal / ratio) · Refinements (recent / splits+merges) · Redundancy % and note
Last assessment: [level, score, evidence, recommendation]

## Branches
| Branch | Framing | From | Status | Rationale / merge memo |
|---|---|---|---|---|

## Team and ICR
Members (role) · ICR sessions (participants, documents, outcomes, notes)

## Reflexivity journal
### [date] [event type]
[entry]
```

Journal entries are dated and typed: preset applied, rules generated, phase transition and rules updated, strain detected, strain resolved, saturation update or assessment, branch activity, team change. If the app can create files, offer the log as a downloadable .md file as well.

## Limits of the phone version

The original was part of a Claude Code plugin: Node.js scripts read and wrote a project config file, generated rule files that Claude Code loaded automatically in every session, ran on phase-transition hooks, and drew terminal dashboards. Here the same rules, scores and records live in a Methods Log that the student keeps and pastes back; Claude applies the rules in the conversation and updates the log, but nothing is enforced or saved automatically between chats.
