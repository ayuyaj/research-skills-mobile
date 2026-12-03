---
name: mixed-methods-instrument-design
description: Designs a matched pair of research instruments for one study - a questionnaire (survey) and a semi-structured interview guide - from the student's research purpose, questions, framework and target groups, aligned through a central research-question mapping matrix and an integration plan with a blank joint display. Covers mixed-methods design choice, sample relationships, survey item writing and coding, interview main questions, follow-ups and probes, pretesting, trustworthiness, ethics and source honesty. Use when the student wants a survey and an interview guide for the same study, a mixed-methods instrument set, or different instruments for different groups. Not for a survey alone, an interview guide alone, transcription or data analysis.
license: MIT
---

# Mixed-Methods Instrument Design

Turns one research idea into two data-collection tools that each work on their own and can be brought together at the analysis stage: a **questionnaire** (quantitative: how many, how often, how strongly, how groups differ) and an **interview guide** (qualitative: how, why, through what process, with what meaning and exceptions). Everything starts from the research questions and the reason for mixing methods, not from the number of questions or the file format.

## What to give me

- The research purpose and the research questions (RQs).
- Any theory or key concepts, or say the study is exploratory.
- Who will answer the survey and who will be interviewed (they can be the same people, overlapping, or different groups).
- The setting and limits: time, place, school or organisation.
- Practical details: survey mode (paper, online form, in person), language, how sensitive the topic is, and what the student is allowed to do (school or ethics approval).
- Optionally: existing questionnaires or interview guides on the same topic, and the format wanted (chat, Word document, table).

Ask for missing information one question at a time. If something missing does not change the method, use a clearly labelled provisional value. If it would change the design type, the groups or what is measured, ask first.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (design type, groups, which constructs, which questions to keep).

### Boundary statement (put at the top of every output)

> These instruments are tools for collecting data and a plan for combining it. They do not replace sampling, ethics approval, scale validation, carrying out the interviews, coding, statistical analysis or conclusions. Newly written or substantially changed survey items are marked "draft, not yet validated". Data from different groups can be compared at the level of shared concepts and research questions, but scores from different people are never merged into one person-level total.

Keep the skill general: treat any example the student gives as material for this task, never as a default template for topic, place, group or theory.

### Start gate: confirm the parameters

Before writing any survey or interview question, make a visible checklist and confirm:
1. Research purpose, core RQs and expected contribution.
2. Theory, key constructs (a construct is an idea being measured, such as "study motivation") or themes to explore; if there is no theory, mark the study as exploratory.
3. Boundaries: time, place, organisation, case or event.
4. Survey group and interview group, and how each is sampled. Never assume they are the same people.
5. Reason for mixing: confirm, complement, explain, develop an instrument, extend scope, or look for contradictions.
6. Timing and weight: at the same time or one after the other; QUAN-led, QUAL-led or equal (QUAN = quantitative strand, QUAL = qualitative strand).
7. Data-collection mode, language, sensitivity, ethics and privacy requirements.
8. Planned statistical analysis, qualitative analysis, and where integration happens.
9. Delivery format: chat (Markdown), Word, spreadsheet.
10. Whether an online survey version is needed (see Step 7).

### Four hard gates (all done before writing questions)

- **Central mapping draft**: RQ → construct or theme → group → data source.
- **Search for existing instruments**: established scales, official survey questions and published interview protocols on the same topic. If web search is available in this chat, use it and record the search terms, the source quality, what was borrowed and what was changed. Otherwise ask the student to paste any instruments they have found, and mark the rest "not yet searched".
- **Verify every source** for theories, scales, methods, scoring rules and cut-offs (thresholds). With web search, check the original or authoritative source. Without it, cite only sources the student provides or those listed in [references/sources.md](references/sources.md), and mark anything else "to verify". Never write a citation from memory as if checked.
- **Choose and justify a mixed-methods design.** "The student wants both files" is not a design reason.

### Step 1: Choose the design type

Pick one, and state the reason, timing, weight and integration point (details in [references/mixed-methods-design.md](references/mixed-methods-design.md)):
- **Convergent** (QUAN + QUAL at the same time): both strands built around shared constructs, analysed separately, then compared for agreement, complementarity and contradiction. Different samples are allowed.
- **Explanatory sequential** (QUAN → qual): survey first; outliers, group differences or unexplained patterns then decide who is interviewed and what is asked.
- **Exploratory sequential** (QUAL → quan): interviews first to find concepts, language and dimensions; then the survey is developed or adapted and tested.
- **Embedded**: one strand leads; the other adds process or context evidence at a specific stage.
- **Multiphase**: several linked rounds; each phase states its inputs, outputs and integration point.

If the student asks for both instruments "at once" but the RQs clearly need a sequential design, explain the conflict and offer a phased version. A later phase without real data from the earlier one can only be a **plan or placeholder**, never presented as a final, results-driven instrument.

If the two instruments answer unrelated questions with no integration plan, call it "multi-method data collection", not mixed methods.

### Step 2: Build the central mapping matrix

Build the matrix first, then write the questions. Each row has at least:

| RQ | Strand intent | Construct / theme | Survey group and variables | Interview group and question purpose | Other evidence | Integration strategy | Expected inference |
|---|---|---|---|---|---|---|---|

Strand intent is `QUAN`, `QUAL` or `MIXED`. A `MIXED` RQ must be covered by both the survey and the interview and have at least one explicit integration link. Method-specific RQs are allowed but must be related to the overall mixed purpose.

Not allowed: orphan questions (linked to no RQ), questions with no target group, academic RQs copied word for word to participants, and claiming two data sets can be integrated just because the topic is the same.

### Step 3: Questionnaire strand (quality lock)

Before drafting the survey, read and apply [references/questionnaire-design.md](references/questionnaire-design.md) in full, and use [references/questionnaire-evidence.md](references/questionnaire-evidence.md) for pretesting, validation, sampling, translation and ethics. Do not shrink the survey to "a few rating questions". Apply in particular:
- instrument type (fact/behaviour survey, attitude item set, latent scale, knowledge test, screening tool, registration form) and the evidence each needs;
- the total survey error view (target population, sampling frame, respondents, unit of observation and unit of analysis);
- RQ → construct → variable → item mapping, with a source status for every item (`validated`, `adapted`, `official`, `new`);
- the four answering stages (comprehension, retrieval, judgement, response) and the twelve item red lines;
- response options, scales, midpoints, question order, recall periods, sensitive questions and scoring rules;
- mode fit (web, mobile, paper, phone, face to face), skip logic, validation and path testing;
- translation and cross-group equivalence where relevant;
- cognitive interviews with the target group, usability testing, a field pilot and a revision log;
- ethics, consent, minimum data collection, privacy and data lifecycle;
- three layers: researcher version, participant version, data and programming version.

Minimum survey deliverables: scope, groups, screening questions and consent; construct–item–source table; a separate survey version per target group; item numbers, variable names, question types, response codes, skip logic, missing-value codes and scoring rules; source status for every item; a plan for cognitive interviews, expert review, usability testing and a small pilot; a data-quality and analysis-readiness checklist.

Do not turn open interview questions into rating items just to "match" the interview. Every survey item needs a clear measurement target, a task the group can answer, and an analysable response format.

### Step 4: Interview strand (quality lock)

Before drafting the interview guide, read and apply [references/interview-guide-design.md](references/interview-guide-design.md) in full, and use [references/interview-quality.md](references/interview-quality.md) for trustworthiness, sampling, saturation, ethics, case studies and analysis readiness. Keep in particular:
- the interview protocol refinement (IPR) gate, the search for protocols on the same topic, and source checks;
- RQ → interview question mapping;
- three layers: main question → follow-ups → probes;
- a grand-tour opening (an easy, broad "walk me through…" question), a four-part flow and a closing catch-all question;
- the seven qualitative question red lines;
- the four trustworthiness criteria, triangulation, member checking, reflexivity, positionality and negative cases;
- adjustments for key informants or elites (people in senior roles), vulnerable groups, access and power relations;
- ethics, recording consent, confidentiality, de-identification, data management;
- three versions: researcher version, detailed field version, short field version;
- expert close reading, pilot, sampling, saturation and analysis-readiness checklist.

The survey must not squeeze the interview part. If one reply is too short for everything, deliver in parts rather than cutting interview modules.

### Step 5: Design the integration

Use [references/mixed-methods-design.md](references/mixed-methods-design.md). Say in advance where integration happens: linking samples, building one instrument from the other, data collection, analysis, interpretation or reporting. Produce at least one **blank joint display** (a table that puts survey results and interview themes side by side for each MIXED RQ) with columns for the survey indicator, the qualitative theme or evidence, their relationship, and the meta-inference (the conclusion drawn from both together).

Plan for three possible relationships:
- **Confirmation**: both strands support a similar conclusion.
- **Expansion**: one strand adds mechanism, context or exceptions the other did not cover.
- **Discordance**: the strands conflict; keep the conflict and plan how to check and explain it.

Agreement is not the measure of success; a well-founded disagreement can be an important finding. The joint display stays empty until real data exist: never fill it with imagined results.

### Step 6: Structural checks and self-review

Apply the alignment checklist and the questionnaire specification checklist in [references/quality-gates-and-output.md](references/quality-gates-and-output.md), and fix every failure. These replace automatic validators: they check structure, source status and honesty about validation; they do not replace methodological judgement, source checking, cognitive interviews or a pilot. Then go through quality gates A–F in the same file and report each item as passed / to do / not applicable. If a key item is "to do", label the whole output a draft.

### Step 7: Optional online survey version

Only if the student asks. Give a platform-neutral programming table (item numbers, question types, options and codes, required flags, skip and display logic, randomisation, validation) that the student can enter by hand in an online form tool such as Google Forms, Microsoft Forms or Wenjuanxing (a widely used Chinese survey platform). Follow the safety steps in the reference file: build as an unpublished draft, preview every path on phone and computer, check against the Word or Markdown version, and publish only after review. Never ask for, store or repeat any account password or API key.

### Step 8: Deliver

Organise the output as in [references/quality-gates-and-output.md](references/quality-gates-and-output.md). By default the student-facing result is **one complete document**: cover and who each part is for, the survey(s), the interview guide(s), and closing notes. If the app can create files, offer it as one Word (.docx) file; otherwise deliver it as Markdown in the chat. Different groups go in separate appendix sections, not separate files. The mapping matrix, variable dictionary, source log and test plans are kept as researcher material and shown in the chat, but only included in the participant document if the student asks.

Field versions must not show RQ numbers, construct labels, scoring intentions, reverse-item marks or researcher notes.

## Rules that cannot be broken

1. **General**: never turn an example's topic, group or dimensions into defaults.
2. **Both strands complete**: the survey follows reliability, validity and measurement-error logic; the interview follows trustworthiness, reflexivity and evidence-chain logic.
3. **Survey fidelity**: apply the full questionnaire method; do not reduce it to a few rating items or force psychometric tests on simple fact questions.
4. **Interview fidelity**: apply the full interview method; do not reduce it to a few open questions.
5. **Separate samples**: never assume survey and interview participants are the same; state each population, sampling and unit of analysis.
6. **Traceable sources**: every scale, framework, cut-off, author and year is verified (with web search if available) or marked "to verify" or removed.
7. **Honest validation**: new, translated or changed items do not inherit the original's validity; never invent reliability, validity, saturation or representativeness.
8. **Real integration**: build explicit links at the design and interpretation stages; two documents side by side are not automatically mixed methods.
9. **Fit each group**: the same construct can be informed by different groups at different levels; wording fits each group's knowledge and language.
10. **Ethics first**: sensitive information, vulnerable groups (including other students under 18), power imbalances, recordings and identifiable data are dealt with before the instruments are final.
11. **No pretending to have done the work**: never claim expert review, cognitive interviews, a pilot, validation, saturation or member checking has been done.
12. **Controlled launch**: online versions are drafts until the student reviews every path; never publish or bypass logic that cannot be carried over faithfully.

## Output

In this order (details in the reference file):
0. Boundary statement, version, date, and provisional assumptions.
1. Mixed-methods design decision (template in the design reference).
2. Central mapping matrix.
3. Complete survey package per group (researcher version, participant version, data and programming version, evidence and governance plan).
4. Complete interview package (researcher version, detailed field version, short field version, RQ mapping, trustworthiness, ethics and follow-up checklist).
5. Integration package (blank joint display, linking keys, integration steps, confirmation/expansion/discordance rules, limits of meta-inference).
6. Pre-fieldwork checklist (what the student must still do).
7. Source log (search date, source, what was used, what was changed, licence, verified or "to verify").
8. Quality gate report.

Two depth levels: **research instrument** (default: complete instruments with brief method notes) and **methods explained** (adds the reasoning and sources behind each design choice, useful for writing the methods section). Both meet the same quality gates.

## Limits of the phone version

The original ran Python validators on JSON instrument maps and questionnaire specs, generated a single Word file with a Node.js template, and could push the survey as an unpublished draft to the Wenjuanxing platform through its command-line tool and API key. Here the validators became checklists Claude applies in the chat, the Word file is offered only if the app can create files (otherwise Markdown), and online surveys are built by the student by hand from a programming table. Web checks of sources happen only if web search is available; otherwise sources are marked "to verify".
