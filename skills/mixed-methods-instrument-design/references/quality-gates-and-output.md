# Structural checks, quality gates and output contract

## 1. Alignment checklist (central map)

Apply to the central mapping before delivery. Each line that fails is an **error** to fix; lines marked (warning) need a human look.

**Study level**
- The study has a title.
- Design is one of: convergent, explanatory sequential, exploratory sequential, embedded, multiphase.
- At least one integration purpose is stated; timing and priority (weight) are stated.

**Records and IDs**
- Every RQ, group, construct, survey item, interview question and integration link has a unique ID.
- There is at least one RQ, one group, one survey item and one interview question.
- Every RQ has text and a strand intent of QUAN, QUAL or MIXED.
- Every group has a label, a strand (QUAN, QUAL or BOTH) and a unit of analysis.
- Every construct has a label, a definition and at least one linked RQ.

**Survey items**
- Each links to at least one existing RQ, construct and group.
- Each has wording, a response type, a validation status and a variable name; variable names are unique.
- No survey item uses a QUAL-only group.
- Each item shares at least one RQ with each construct it measures.
- Source status is `validated`, `adapted`, `official` or `new`; the first three name their source.
- An item marked `validated` whose wording was changed must be relabelled `adapted`.
- A `new` item has validation status "draft, not validated".

**Interview questions**
- Each links to at least one existing RQ and group; no interview question uses a QUAN-only group.
- Each has a role (warm-up, transition, core, closing) and a main question.
- Every **core** question has at least one follow-up and at least one probe.

**Integration links**
- Each names an existing RQ, a strategy (compare, explain, build, connect, embed, transform, triangulate, complement) and an integration level.
- Any survey item or interview question it names exists and maps to that same RQ.

**Coverage**
- A QUAN RQ has at least one survey item; a QUAL RQ has at least one interview question.
- A MIXED RQ has at least one survey item, at least one interview question, and at least one integration link that connects both strands directly.
- Every RQ has some data-collection coverage.
- (warning) A survey item or interview question mapped to a MIXED RQ but not included in any link.
- (warning) No link anywhere connects survey items and interview questions directly.

## 2. Questionnaire specification checklist

Apply to each survey before delivery.

**Instrument**
- Title, version, inference scope and ethics review status are stated.
- Instrument type is one of: fact/behaviour survey, attitude item set, latent scale, knowledge/ability test, screening/decision tool, registration/service form.
- Status is draft, cognitive test, pilot, production or retired.
- Sampling approach is probability, non-probability, census, mixed-source or to be decided.
- Privacy model is anonymous, confidential-identifiable or confidential-de-identified.
- At least one language and one mode; at least one target group, each existing.

**Participant materials**
- Organisation, study purpose, estimated minutes, voluntary statement, privacy statement, consent prompt, contact and completion message are all present.
- Consent mode is explicit, implied by submission, or waived with approval.

**Groups, forms and sections**
- Every group has a label, respondent role, unit of observation and unit of analysis.
- Every form has a title, introduction and instructions, one existing group, and a declared language and mode.
- Every target group has at least one form.
- Every section has a title and introduction and names at least one group.
- Every construct has a label, definition, kind (observed variable, reflective latent, formative index, test domain) and at least one RQ.

**Items**
- Each links to existing RQs, constructs and groups, and to an existing section; `required` is yes or no.
- Each states wording, recall period, reference object, universe (who is asked), display logic, skip logic, validation status and analysis use.
- Variable names are unique.
- Response type is single choice, multiple choice, ordinal rating, numeric, date/time, open text, ranking or constant sum.
- Choice, rating and ranking items have at least two options, each with a code and a label; codes are not duplicated.
- Missing codes exist, are distinct, and do not overlap substantive response codes.
- Visible missing options ("don't know", "not applicable", "prefer not to say") refer to defined missing codes; system-only codes such as "not shown" are never displayed.
- (warning) A required item that has a refusal code but does not visibly offer "prefer not to say".
- Source status rules as in §1; licence status is open, permission obtained, permission required, unknown or self-authored.
- (warning) Licence "permission required" or "unknown".
- Every RQ in the survey has at least one item.

**Testing, validation, quality, governance**
- Expert review, cognitive interviewing, usability testing and field pilot each have a status: planned, in progress, completed, or not applicable with a reason.
- At least one path test case is listed.
- A survey marked "production" must have cognitive interviewing, usability testing and pilot completed or justified as not applicable.
- Measurement validation states whether it is required, with a rationale; latent scales, tests and screening tools must require it and list planned evidence.
- Data quality lists predefined rules and a sensitivity analysis.
- Governance states a data-minimisation review, whether contact data are kept separate, and a retention plan.
- An "anonymous" survey cannot keep linked contact data.

These checklists test structure, source status and honesty about validation only. They cannot replace methodological judgement, source verification, cognitive interviews or a pilot.

## 3. Quality gates before delivery

Report each item as passed / to do / not applicable. If a key item is "to do", label the output a draft.

**A. Research design**
- The overarching mixed question and the reason for two methods are stated.
- Design type, timing, weight and integration points are chosen.
- Survey and interview populations, samples, units of analysis and their relationship are stated separately.
- The two strands are not assumed to involve the same people.
- A sequential design does not present not-yet-collected phase 1 results as the basis for phase 2.

**B. Central mapping**
- Every RQ has at least one data source; MIXED RQs have survey, interview and an integration link.
- Every survey item and core interview question maps to an RQ.
- Shared constructs are clearly defined; cross-group questions fit each group's knowledge.
- No orphan items, isolated constructs or vague "later combined analysis".
- Confirmation, expansion and discordance, with check routes, are planned.

**C. Questionnaire**
- Instrument type is named, without mixing names and evidence standards.
- Total survey error risks are mapped, separating representation and measurement chains; formal wording is not used as a substitute for representative sampling.
- Target population, sampling frame, respondent, units of observation and analysis, and intended inference are stated.
- Each item has one clear task; type, recall period and options match.
- Options are mutually exclusive, exhaustive and balanced as far as possible; don't know, not applicable, refusal and missing are coded separately.
- Every item checked against the four answering stages and the twelve red lines.
- Scale type, points, midpoint, labels, direction, order and randomisation are justified; no default five-point agreement scale.
- Mature, official, adapted and new items are marked individually with traceable sources and licences.
- Changed, translated and new items do not inherit validity claims.
- Variable names, codes, display/skip, randomisation, validation, missing, scoring and planned analysis are complete.
- All paths, boundary values, devices, languages, modes and data export have test cases.
- Cognitive interviews with the target group, usability tests, field pilot, revision log and retest plan are given; expert review is not used in place of respondent testing.
- Multilingual work uses team translation, review, target-language testing and version records; translation is not treated as measurement equivalence.
- Scales and tests have planned evidence for content, response process, structure, reliability/error, relations, fairness and consequences as fits their use; plain fact items are not forced into factor analysis.
- Sample recruitment, non-response, online duplicate/bot/low-effort diagnostics, pre-set exclusion rules and sensitivity analysis are complete.
- Ethics review judgement, consent, minimum data, sensitive information, contact-data separation, permissions, retention and deletion are handled.
- Researcher, participant and data/programming versions are delivered; the participant version does not reveal constructs, scoring keys or exclusion rules.
- If a Word file is requested: all survey forms and interview guides are in one complete document, groups clearly separated, structure, page layout, item numbering and field-information isolation checked; internal tables are not mistaken for the deliverable.

**D. Interview quality lock**
- `interview-guide-design.md` was read and applied in full.
- The protocol search and source gates were completed (or explicitly marked not possible), with no frameworks cited from memory as checked.
- RQ–question mapping, main question / follow-up / probe, grand-tour opening and catch-all question are present.
- The seven red lines are passed; sensitive questions and power relations are handled.
- The four trustworthiness criteria, triangulation, member checking, reflexivity, positionality and negative cases are designed.
- Ethics review, recording consent, confidentiality, de-identification, withdrawal and data management are handled.
- Researcher, detailed field and short field versions are delivered; field versions show no method labels.
- Expert close reading, pilot, sampling/saturation and analysis-readiness checklist are given.

**E. Integration and reporting**
- A blank joint display matching the design type is produced.
- Values from different units of analysis are not added together or linked at person level without basis.
- Quantitative uncertainty and qualitative context limits are kept separately.
- How the mixed results add insight, and what may not integrate, is explained.
- Method sources and item sources have real links where verified; unverified content is marked "to verify" or removed.
- No claim that sampling, pretesting, validation, interviews, coding, member checking or analysis has been carried out.

**F. Generality and completeness**
- No rules hard-code the current example's field, place, group or dimensions.
- Examples are used only as test material, not in place of constructs derived from the student's RQs.
- The survey did not squeeze the interview modules; long output is delivered in parts.
- The same workflow would work in at least three other subjects or settings without reusing the example content.

**G. Online survey version (only if requested)**
- The student builds the form by hand in their chosen platform from the platform-neutral programming table; no passwords or API keys are requested, stored or repeated in the chat or documents.
- Each survey form corresponds clearly to one online survey; different groups are not merged without justification.
- The form stays an unpublished draft until checked: title, number of items, types, wording, options, order, required flags and sections match the Word or Markdown version.
- Every screening, display, skip, randomisation, refusal, end and unusual path is previewed on a phone and a computer.
- Logic the platform cannot reproduce faithfully is listed for manual handling, never silently dropped or changed.
- Consent, withdrawal, privacy notice, contact person and closing message display correctly.
- Publishing, pausing, deleting, clearing responses or changing a live survey are separate decisions for the student (and teacher or supervisor), each with its consequences explained.
- After the first real responses, check a few test submissions and the data export before full collection.
- Interview guides are never turned into an ordinary online form; AI-run interview features on a platform need their own check of function, consent, recording and data handling.

## 4. Output contract

### Default order
0. **Boundary, version and provisional assumptions**: version, date, depth level, what empirical validation is not yet done, provisional values used. State that instrument design does not replace sampling, ethics, fieldwork or analysis.
1. **Mixed-methods design decision**: overarching question, design type, reason, timing, weight, sample relationship, units of analysis, integration points. If the student's plan conflicts with the research logic, explain the adjustment.
2. **Central mapping matrix**: at least RQ, strand intent, construct/theme, survey variables, interview question purpose, target group, other evidence, integration strategy, expected inference. The matrix comes before the instruments.
3. **Complete survey package**, per target group: researcher design version; participant version (screening, consent, instructions, items, help/errors, end page; separate by group, language and mode); data and programming version (variable dictionary, codes, display/skip, randomisation, validation, missing, scoring, test cases, export); evidence and governance plan (sources/licences/adaptations, translation versions, cognitive interviews, usability, pilot, validation, sampling/non-response, online quality, ethics and data management).
4. **Complete interview package**, following `interview-guide-design.md` in full: researcher version, detailed field version, short field version, RQ mapping and other evidence, trustworthiness, ethics, reflexivity and follow-up checklist. Not shortened because a survey is also delivered.
5. **Integration package**: blank joint display for the design, data linking keys, integration steps, confirmation/expansion/discordance rules, limits of meta-inference; state which comparisons can only be made at group, organisation, case or period level.
6. **Pre-fieldwork checklist**: what the student must still do: sampling, ethics review (school or institution), expert review, cognitive interviews, usability test, pilot, scale validation, trial interviews, coding preparation and data management.
7. **Source log**: search date, database or website, search terms, original or authoritative source, where it is used, changes made, licence status, verified or "to verify". Keep sources near the instrument they support, and also in one combined list.

### Depth levels
- **Research instrument** (default): complete instruments with brief method notes, ready for review and pretesting.
- **Methods explained**: adds the reasoning for design choices, each item type and the integration strategy.
Both meet the same quality gates; the first only shortens explanation, never the instruments, sources or validation checklists.

### Single-document delivery
When a Word file is requested (and the app can create files), deliver one complete document, for example `Research instruments - survey and interview guide - [version].docx`, organised as:
1. cover, version, purpose and who each survey or interview is for;
2. from Appendix 1: the survey for each target group in turn;
3. following appendices: the semi-structured interview guide for each interviewee group;
4. each part with its own study information, consent, completion or interviewer instructions and closing.
Groups are separated by appendix titles and intended-participant notes; no one is expected to complete both. Check the structure, page layout, item numbering and field-information isolation. If files cannot be created, deliver the same structure in Markdown. The mapping, variable dictionary, source and licence log, test and validation plans are completed as researcher material and shared in the chat; separate files only if the student asks.

### Field-version information isolation
Field versions contain only what participants need to see or interviewers need to use. Hide RQ numbers, construct names, theoretical propositions, scoring direction, reverse-item marks, hypotheses, sensitivity labels, expected answers, coding frames, quality-exclusion rules and internal notes.
