# Questionnaire design (survey strand)

Read in full before drafting or reviewing any survey. Covers instrument type, start parameters, gates, item writing, response formats, flow and mode. Pretesting, validation, sampling, translation, ethics and outputs are in `questionnaire-evidence.md`.

Turn research questions into a survey that people can understand and answer, that can be run, that can be traced back to its sources, and that is ready for analysis. Survey quality depends on both measurement and representation; well-worded questions solve only part of it.

## 1. Boundary and instrument type

Every survey output states: this designs the questionnaire, variable dictionary, testing and validation plan; it does not replace sampling, ethics approval, formal pretesting, fieldwork quality control, scale validation or statistical inference.

Classify the instrument first; do not mix the rules:
- **Fact / behaviour survey**: definitions, recall periods, reporting error, coverage and non-response.
- **Attitude / perception item set**: may have several items, but similar items do not automatically make a scale.
- **Latent-variable scale** (measures something not directly observable, like anxiety): needs a clear construct, content coverage, internal structure, reliability and evidence of relations to other variables.
- **Knowledge or ability test**: difficulty, discrimination, guessing, fairness and test security; follow testing standards where needed.
- **Screening, diagnostic or decision tool**: cut-offs have real consequences; needs field-specific rules and evidence of decision accuracy. This general method cannot set cut-offs on its own.
- **Registration or service-evaluation form**: describes operations; does not automatically support population inference or latent-variable interpretation.

"Questionnaire", "scale", "test" and "index" are not interchangeable. The use, target population, unit of analysis and intended inference decide what evidence is needed.

## 2. Start parameters

Confirm and record before writing items:
1. Research purpose, RQs, and the decisions or inferences the results will support.
2. Target population, sampling frame (the list or source people are drawn from), inclusion/exclusion, respondent, unit of observation and unit of analysis.
3. Operational definition of each construct or variable, its boundary, recall period and reference object.
4. Instrument type (fact items, item set, latent scale, test or screening tool).
5. Mode, device, language, setting, access channel and expected burden.
6. Planned analysis, comparison groups, cross-sectional or longitudinal design, and needed precision.
7. Sensitivity, ethics approval, consent, privacy, licence and copyright.
8. Whether existing instruments exist, and whether copying, translation or adaptation is allowed, with version status.

If a missing value does not change the instrument type, use a provisional value marked "provisional". If it changes the population, construct, mode, ethics or inference, ask first.

## 3. Gates before drafting items

1. **Purpose check**: why a survey suits this RQ, and which RQs still need interviews, records or observation.
2. **Total survey error sketch** (see §4).
3. **RQ–variable–construct map**: every field collected has an analysis use; no orphan items.
4. **Source search**: original scale papers, official instruments, validation studies for this group and language, and licences. Use web search if available; otherwise ask the student for sources and mark the rest "not yet searched".
5. **Evidence check**: original wording, options, recall period, scoring, target group, version and licence. Second-hand articles are only for finding sources.
6. **Status label** for every item: `validated`, `adapted`, `official` or `new` (see §6). Changed instruments do not inherit the original validity claim.
7. **Analysis rehearsal**: what variable each item creates and how it enters the planned analysis. Delete items with no use.

If an original instrument's full text, licence, scoring or version cannot be confirmed, mark it "to verify". Never write plausible-looking substitute content.

## 4. Total survey error

Total survey error (Groves & Lyberg) means considering all sources of error and cost at the design stage, not just sampling error. Build two chains:

| Representation chain | Measurement chain |
|---|---|
| target population → sampling frame → sample → respondents → weighted estimate | construct → operationalisation → wording/mode → answer → coding/processing |
| coverage, sampling, non-response, adjustment errors | construct validity, measurement, interviewer/mode, processing errors |

Questionnaire design mainly controls the measurement chain, but must pass population, sampling frame, burden and sensitivity risks to the sampling and fieldwork plans. Never write "no sampling error" as "no error".

Use a survey for facts, behaviours, knowledge, attitudes, perceptions and outcomes people can report in a standard way. If records are more accurate, do not ask people to recall the same thing. If mechanisms, meanings or unknown answer spaces matter, keep interviews or observation. Respondents cannot report states of an organisation or other people they cannot observe.

## 5. Construct–variable specification

For each construct or variable record:
- definition, theoretical role, and how it differs from neighbouring concepts;
- what is included and excluded, time window, reference object and unit;
- target population, respondent, unit of observation and unit of analysis;
- whether it is a reflective latent variable (items are caused by one underlying trait, so they should correlate), a formative index (the index is defined by its parts, which need not correlate), a single fact, or a category;
- candidate indicators, expected variation, planned analysis and decision consequences;
- likely errors, alternative data sources, and who should not answer it.

## 6. Source status per item

| Status | When | Wording in the output |
|---|---|---|
| `validated` | version, language, wording, options, recall period, scoring, use and group all match the evidence | "Uses version X; existing evidence: …" |
| `adapted` | translated, shortened, reworded, or changed group, mode, context, options, recall period or scoring | "Adapted item; validity for this use not yet established" |
| `official` | from an official survey instrument | "Official-source item" (not automatically a mature scale) |
| `new` | written for this study | "New draft item, not yet validated" |

"Validated" is not permanent: evidence supports a particular score interpretation, use, sample and administration. Items combined from several mature scales form a new set that still needs validation.

Licences and versions: record copyright, licence type, whether translation, adaptation or online use is allowed, and whether payment is needed. For secure tests, commercial scales or unclear licences, give only the name, source and how to obtain it; do not copy large numbers of items. Record original version, local version, who changed it, when, why and which items. For trend studies, any change to wording, order, mode or options needs a bridging test; "it means about the same" is not enough.

## 7. Item writing and the answering process

### Four stages (Tourangeau, Rips & Rasinski)

A diagnostic framework, not a strict sequence:

| Stage | Design question | Common errors | Fix |
|---|---|---|---|
| Comprehension | How will people interpret the words, object, time and task? | jargon, ambiguity, complex sentences, hidden assumptions | everyday language, define boundaries, one task |
| Retrieval | Does the information exist, and can it be recalled for the period? | recall period too long, repeated events, answering for others | shorter recall period, event cues, allow checking records |
| Judgement | Does it require estimating, classifying or sensitive judgement? | complex calculation, social desirability, unknowable | break into steps, neutral normalising, ranges |
| Response | Does the inner answer fit the options? | overlapping or missing options, unclear labels | mutually exclusive and exhaustive options, clear units and endpoints |

### General wording rules
- One object, behaviour or judgement per item: split "the service was quick and friendly".
- State the subject, action, object, scope, time window and unit; keep only what is needed to answer.
- Avoid vague words without a reference ("often", "recently", "quite high") unless subjective frequency is the target.
- Avoid authority endorsements, moral judgements, stigmatising words, assuming the behaviour happened, and implying a desired answer.
- Prefer positive statements; delete double negatives.
- If a term is unavoidable, give a short definition and test it in cognitive interviews.

### By item type
- **Facts**: define time point, unit and record source. Separate "you", "your household", "your class", "your school". Allow ranges or checking records for money, time and counts. Do not write facts as agree/disagree statements.
- **Behaviour frequency**: prefer counts within a specific recall period; for frequent or fuzzy events, use tested frequency ranges. Watch for telescoping (remembering events as more recent than they were), omissions and double counting. If someone answers for others, state what they can observe.
- **Attitudes and perceptions**: one object and one dimension per item. Keep intensity, frequency, satisfaction, agreement, likelihood and importance separate. Where people may have no opinion, design "don't know / no opinion" carefully.
- **Knowledge**: separate "don't know" from wrong; do not let other items give away the answer. If online respondents should not look things up, say so, and admit in interpretation that it cannot be guaranteed.
- **Sensitive questions**: explain why it is asked; use neutral, non-judgemental normalising introductions; place after trust is built. Consider self-completion, ranges, or specialist techniques (randomised response, item count) only with evidence for them. Allow refusal; never force non-essential information.
- **Open questions**: only when the answer space is unknown, for "other, please specify", or in pretesting. State the expected type and length of answer. Plan coding. Never replace a core standardised measure with a single text box.

### Proxy and organisational answers
Check whether the respondent is entitled and able to answer for a household, team or institution. For finance, staffing or process data, allow checking records and give a reference date. Separate personal perception from organisational fact: do not ask front-line people to guess leaders' motives, or leaders to speak for everyone's experience.

### Context and order effects
Earlier items set up concepts, standards and mood. Ask general open evaluations before specific prompts; place sensitive items later; use screening questions only for necessary routing. Randomise nominal options when there is no natural order or logical dependency; keep ordinal scales in order. In trend studies keep wording, order and mode stable and bridge any change.

### Twelve item red lines (check every item)
1. Double-barrelled (two questions in one).
2. Leading or presupposing.
3. Double negative.
4. Undefined term.
5. Vague frequency or recall period.
6. Overlapping or missing options.
7. Beyond the respondent's knowledge.
8. Excessive recall or calculation.
9. Invites socially desirable answers or acquiescence (agreeing by default).
10. Scale direction changed without reason.
11. Unnecessary identifying information.
12. Not linked to an RQ or analysis.

Reverse-worded items are not an automatic bias control; if they cause misreading, their method effect can outweigh the benefit. Attention checks, speeding and straight-lining (giving the same answer to every item) are only evidence for a combined quality judgement, never automatic exclusion on their own.

### Item specification card
For every item record: item number, variable name, RQ/construct, target group, wording, type, options and codes, recall period, reference object, display/skip logic, source status and citation, analysis use, cognitive risks, sensitivity, validation status and revision history. After writing, every item goes to pretesting; desk review is not proof that people understand it.

## 8. Response options, scales, order and scoring

### Choose the response task first
Facts, frequency, intensity, satisfaction, agreement, likelihood, importance and comparisons mean different things. Do not convert everything to "strongly disagree – strongly agree" for convenience.

### Nominal and multiple-choice options
- Single-choice categories mutually exclusive and covering the reasonable answers; time and money ranges must not overlap.
- "Other", "don't know", "not applicable", "prefer not to say" and "no answer" mean different things; give them different codes.
- "None of the above" and "all of the above" interact with randomisation, missed ticks and multi-select logic; use only when needed.
- Multi-select items say "select all that apply" and any limit; export each option as its own variable, and record the difference between "not selected" and "not shown".
- Too many options: group them by analysis use first; searchable drop-downs, paging or cascades need usability testing.

### Numbers and dates
State the unit, range, integer or decimal, the meaning of zero and how outliers are handled. Use a date format familiar to the group. Soft checks let people confirm extreme but real values; hard checks only for logically impossible values, with a way to recover.

### Rating scales (justify each choice)
- **Unipolar / bipolar**: from none to a lot is unipolar; from negative to positive is bipolar. The midpoint means different things.
- **Number of points**: no universal best number; decide by how finely people can distinguish, the mode, burden, existing versions and pretesting.
- **Labels**: endpoint and middle labels should fit the assumed spacing; numbers alone do not explain meaning.
- **Midpoint**: keep it when a real neutral state exists; do not remove it to force opinions people do not have.
- **Don't know / no opinion**: separate from the midpoint, not applicable and refusal; whether to show it depends on knowledge, mode and purpose.
- **Direction**: keep consistent across the questionnaire; if reversed as an experiment, record the randomisation variable.

A Likert item is one ordered item; a Likert scale usually combines several items. Do not treat a single item as continuous, or assume equal spacing, without scoring and measurement evidence.

### Reverse items and common-method bias
Do not add reverse items just to look rigorous. Reduce common-method risk (bias from collecting everything the same way from the same people) mainly by design: separating sources or times, order and psychological separation, neutral wording, confidentiality statements and different data sources. Statistical fixes do not replace design.

### Matrices, ranking and constant-sum items
- Use a matrix only for items with the same stem, scale and task; on phones prefer one item per screen.
- Ranking many options raises burden and random answering; filter first, then rank.
- Constant-sum (split 100 points) needs arithmetic; use only when trade-offs are the target and it has been tested.
- Sliders without discrete labels, with a default position or without keyboard access can add hidden bias; record the starting state and test devices.

### Questionnaire flow
Recommended: consent and essential screening → easy, relevant warm-up → core facts/behaviour → core attitudes/scales → sensitive items → essential demographics → closing, with contact details kept separate.

Blocks should follow a conversational logic while controlling context effects. Items per page, progress bars, going back, forced answers and autosave all need risk-based testing. Demographics are not asked by default: only those needed for sampling, subgroup analysis, equivalence or essential description.

### Scoring
- Compute totals or subscales only when theory, the original instrument or validation evidence supports it.
- State reverse scoring, how many missing items are allowed, missing-data handling, weights, transformations, range and version.
- New item sets get only a "proposed scoring" before validation; never call them an established scale.
- Formative-index weights need theory, policy or a model; never drop items to raise internal consistency.
- Cut-offs, risk bands and diagnostic thresholds must come from external evidence for this group and use; if there is none, set none.

## 9. Mode, usability and programming

### Choosing a mode
Web, mobile, paper, phone, face to face and mixed modes differ in coverage, cost, visual vs spoken presentation, interviewer effects, sensitive items, routing complexity and data speed. The sampling frame, access, complexity, sensitivity and resources decide. Across modes, keep the meaning and answering task equivalent (the Census Bureau's "universal presentation" idea), not identical wording or look; pretest each meaningful change.

### Web and mobile self-completion
- Responsive layout; keyboard access, readable contrast and font size.
- On phones avoid horizontal scrolling, wide matrices, drag-and-drop ranking and tiny tap targets.
- One or several items per page depends on context, loading, going back and interruption risk.
- Show a progress bar only when path length can be estimated accurately; a wrong bar under complex skips damages trust.
- Do not force answers by default; offer skip or "prefer not to say" for sensitive or non-essential items; explain why key screening items are required.
- Error messages next to the field, saying what is wrong and how to fix it; never clear what was entered.
- Duplicate-prevention, CAPTCHA, cookies, IP, device fingerprinting and log-ins all affect privacy and coverage; assess before using.

### Paper
Few, visually clear skips; boxes, numbering, columns and page-turn cues suited to data entry or scanning. Since paper cannot check in real time, prevent missed items by layout and instructions; plan double entry or logic checks.

### Phone and face to face
Spoken presentation needs shorter sentences and option lists; use branching or show cards where needed. Mark text the interviewer reads aloud, codes they do not read, probing rules, and how to handle corrections and refusals. Standardise all help text. For sensitive items consider self-completion during the interview. Record proxy answers, other people present and power relations.

### Programming specification
For every item: stable item number, variable name, version, universe (who is asked), display condition, skip, randomisation, piping/fill (inserting an earlier answer into later text), allowed values, soft/hard checks, error text, missing codes, help text, source and output fields. For randomisation record the assignment variable and mechanism; for piping keep the raw and displayed values; for multi-select mark exclusive options; for loops set a maximum and an exit condition.

### Path and integration testing
Before launch, write test cases covering:
- every screening result, display condition, skip entry and return;
- the shortest, longest and most sensitive paths;
- don't know, not applicable, refusal and missing;
- boundary values, extreme legal values and illegal values;
- each device, browser, language and mode;
- interruption and resume, going back, timeouts, double submission and lost connection;
- data export, labels, codes, timestamps, randomisation and derived variables.

Every path must reach a clear end, with no dead ends, loops, or required items that are never shown.

### Version and release control
Freeze the production version and record release date, platform, language, version number and change notes. After launch, never change items without a record; for urgent fixes mark the affected cases and time and assess comparability. Keep a blank participant version, screenshots or export spec, test cases and test results.
