# Coding Workflow Guide

Codebook construction, coding passes, theme building, validation and export for qualitative and anthropological data.

---

## Codebook construction

### The five-part code

| Part | Function | Failure when missing |
|---|---|---|
| Label | Short, distinctive handle (2-4 words) | Codes become interchangeable |
| Definition | What the code captures, in one or two sentences | Coders drift toward private meanings |
| Inclusion criteria | What qualifies a segment | Over-applied to loosely related material |
| Exclusion criteria | Near-misses that do NOT qualify, and which code they go to instead | Boundary disputes between neighbouring codes |
| Example | At least one verbatim or realistic segment that earns the code | Definitions stay abstract and cannot be applied |

### Sources of deductive codes

- The theoretical framework the lens makes relevant (concepts with established definitions)
- Earlier codebooks from the same research programme
- The research question's own terms, broken down into observable expressions

Derive codes from sources systematically: for each key text, list the concepts it uses, then consolidate across texts before writing definitions. Record which source motivated each code; code provenance is part of the audit trail. Only cite texts the student has actually provided or named; mark any attribution I cannot check.

### Worked example: codes from a named literature

A code becomes anthropological when it names a cultural or relational process from a literature, as specifically as that literature allows. From the exchange literature (Mauss 1925; Sahlins 1972), a market-fieldwork codebook gets:

| | Generic code | Anthropological code |
|---|---|---|
| Label | HELPING | RECIPROCITY_DEFERRED |
| Definition | Participant helps another person | Giving that creates an open obligation to return, with the return deliberately unscheduled (generalised reciprocity, Sahlins 1972) |
| Inclusion | Any help between participants | Transfers where repayment is expected but unstated, and asking for it would damage the relationship |
| Exclusion | — | Simultaneous or negotiated exchange → RECIPROCITY_BALANCED; taking without any expected return → RECIPROCITY_NEGATIVE |
| Example | "She helped her neighbour" | "He never charges the stallholders for repairs — 'they remember,' he says" |

The generic code could come from any project. The anthropological codes carry a typology (generalised, balanced, negative), an argument about obligation, and exclusion criteria that sibling codes absorb. The same move works for any literature the lens makes relevant: ritual (liminality, communitas), kinship (fictive kin, obligation), value, care, infrastructure. A school-level version: codes for "belonging" in a study of a school club could distinguish BELONGING_EARNED (through effort or skill) from BELONGING_GIVEN (through friendship or invitation).

### Standing checks (run before coding, and report what fired)

1. **Completeness**: every code has all five parts. List codes missing any part.
2. **Semantic distinctness**: for every pair of similar codes, write a segment that fits one but not the other. If none exists, propose a merge (unless the student has said overlapping codes are intended).
3. **Level consistency**: codes sit at a similar level of abstraction. "Resistance" next to "eye-rolling during safety briefings" signals a parent code with a sub-code, not a flat list.
4. **Size cap**: 15-40 codes for most single-researcher projects (often 8-20 for a short school project). Beyond that, consistency collapses. Prefer sub-codes under parents to sprawl.
5. **Exclusion routing**: every exclusion criterion that says "goes to X" names a code that exists.

Report in one or two sentences, e.g. "Two checks fired: CARE and SUPPORT have no segment that separates them; RESISTANCE and EYE_ROLLING are at different levels. Do you want to merge, split, or keep them as they are?" A fired check is a question, never a verdict.

### Versioning

Freeze a numbered codebook version before each coding pass. When inductive discovery adds or splits codes, increase the version number and record what changed and why. Every coded segment must make sense against the version in force when it was coded; recode earlier material when a definition changes materially.

---

## Coding passes

### Segmentation

Code meaning units: a claim, an exchange, an episode. Not fixed word counts and not whole documents. Segment by topic shift; never split inside a speaker's turn unless the turn itself changes topic. Each segment carries: ID (e.g. `P03-07` for participant 3, segment 7), source document, speaker, position, and record type.

### Record types carry different weight

- **Interview transcripts** record what people *say* about what they do: accounts, framings, justifications. Strong evidence for meaning and belief; weak on their own for behaviour.
- **Field notes** are the researcher's own writing, already interpretive when written (Emerson, Fretz and Shaw 2011). A jotting expanded hours later is a different kind of evidence from a verbatim quote captured in the moment. In-process memos are analysis, not data: code them separately or not at all. Keep the chain from jotting to expanded note to claim (Sanjek 1990).
- **Documents and artefacts** (rules, posters, chat logs, photographed objects) show what circulates and what institutions assert. Code them for what they are, not as testimony.

When a theme rests mostly on one record type, that is a finding about the theme's standing; search across types for disconfirming evidence.

### Deductive pass

Apply the frozen codebook to each segment. The inclusion criteria must license each assignment. Allow several codes per segment and record all. When a segment resists every code but seems analytically alive, mark it for the inductive pass instead of forcing a fit.

### Inductive pass

Ask what the codebook failed to see. Candidates must earn entry with all five parts, and must name something the data shows repeatedly, or something singular but important. Do not invent a code for every interesting sentence: inductive coding is discovery under discipline.

### Hybrid integration and code status

Deductive first, then inductive, then integrate: merge inductive candidates into a new codebook version and re-examine earlier segments. Track each segment's status:

- `Deductive_Only`: the existing codebook covered it
- `Inductive_Only`: only new codes apply
- `Both`: deductive and inductive codes co-apply
- `No_Codes`: nothing applies

The distribution is diagnostic. Mostly `Inductive_Only` means the literature-based codebook missed the field. Many `No_Codes` means either the segmentation is wrong or the data includes material outside the research question.

### Co-occurrence

Record which codes appear together within segments. Repeated pairs are theme candidates. Unexpected pairs (codes whose definitions suggest they should repel) are leads worth a memo.

### Standing checks after coding (before themes)

- [ ] Any code used during coding that never entered the codebook?
- [ ] Any codebook code never applied?
- [ ] Has the codebook changed since it was ratified, and were affected segments recoded?
- [ ] Any segments still unreviewed with `No_Codes`?

Report what fired; the student decides what each one means.

---

## Theme building

For each theme produce:

1. **Claim**: one sentence asserting something about the data, not a topic label. "Trust" is a topic; "health workers extend institutional trust only through named individuals, not roles" is a claim.
2. **Constituent codes**: which codes, in which combinations, ground the claim.
3. **Evidence**: verbatim quotes with segment IDs. Two to four strong ones beat ten weak ones.
4. **Boundary**: what the theme does not cover, and known counter-examples.
5. **Contribution**: which part of the research question it answers.

Sub-themes are fine when the claim has distinct variants; more than four usually means two themes.

### Theme report template

```markdown
### Theme 1 (draft): [one-sentence claim]
- Constituent codes: CODE_A + CODE_B (co-occur in 9 of 14 segments)
- Evidence:
  - "[verbatim quote]" (P02-04, interview)
  - "[verbatim quote]" (FN-03-11, field note)
- Boundary / counter-examples: [segments that do not fit, with IDs]
- Contribution: answers RQ1 by...
- Record types: interview 6, field notes 3, documents 0
- Status: draft (awaiting your confirmation)
```

### Multi-lens tagging

- **Convergent**: the pattern appears under several lenses (robust across commitments)
- **Lens-specific**: visible only under one lens (shows what that lens uniquely reveals)
- **Friction**: lenses disagree about the same segments (report the disagreement; do not average it away)

---

## Validation

- **Spot-check licensing**: sample coded segments and check each against inclusion criteria; recode systematically if the error rate is material.
- **Disconfirming evidence**: for each theme, search for segments that undercut it. A theme that survives stated counter-evidence is defensible; one never tested is not.
- **Saturation reporting**: state when new data stopped producing new codes and what was still emerging. "We reached saturation" without this is a ritual phrase, not a finding.
- **Consistency across coders or passes**: compare assignments on a sample, discuss divergences, revise definitions. Agreement numbers matter less than the definition repairs they force.

---

## Output formats

| Format | Use | Must keep |
|---|---|---|
| Table / CSV block | Audit, working with a partner, archiving | Segment ID, source, speaker, codes, status, codebook version |
| Markdown or Word report | Teacher, supervisor or examiner review | Theme claims, codes, quoted evidence with IDs |
| Codebook table + CSV (manual import guide) | Moving into NVivo, MAXQDA or ATLAS.ti | Codes with definitions, segment boundaries, sources |

CSV block example:

```csv
segment_id,source,speaker,record_type,codes,status,codebook_version
P01-03,Interview_P01,P01,interview,"BELONGING_EARNED;PRACTICE_RITUAL",Both,v2
FN-02-05,FieldNotes_02,observer,field_note,,No_Codes,v2
```

**Sources named in this guide**: Emerson, R. M., Fretz, R. I. and Shaw, L. L. (2011) *Writing Ethnographic Fieldnotes*, 2nd ed.; Mauss, M. (1925) *The Gift*; Sahlins, M. (1972) *Stone Age Economics*; Sanjek, R., ed. (1990) *Fieldnotes: The Makings of Anthropology*.
