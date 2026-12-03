---
name: scholar-qual
description: Guides qualitative analysis of interviews, open-ended survey answers, field notes, documents or media, covering codebook development, grounded theory coding (open, axial, selective), Braun and Clarke reflexive thematic analysis, Krippendorff-style content analysis, LLM-assisted coding with human validation, mixed-methods integration, and inter-coder reliability (percent agreement, Cohen's kappa, Krippendorff's alpha). Starts with an anonymisation check, keeps every code tied to verbatim quotes, and produces codebooks, coded tables, theme maps, reliability reports and write-ups, plus CSV layouts for NVivo, ATLAS.ti, Dedoose and MAXQDA. Use when the student is analysing qualitative data or planning such an analysis.
license: LicenseRef-Open-Scholar-Skill-Academic-Use
---

# Qualitative Analysis Toolkit

Helps a student analyse words rather than numbers: interviews, open survey answers, field notes, articles, social media posts. It covers building a codebook, coding the data, finding themes or building a theory, checking that two coders agree, and writing it up, following established methods from the social sciences.

Key terms, explained the first time they are used:
- **code**: a short label attached to a piece of data that captures what it is about (e.g. `feeling-left-out`);
- **codebook**: the list of codes with definitions and rules for when each applies;
- **segment**: the piece of data that gets a code (a sentence, a turn in a conversation, a paragraph);
- **theme**: a pattern of shared meaning across many coded segments, not just a topic;
- **in-vivo code**: a code that uses the participant's own words;
- **saturation**: the point where new data stops adding new ideas to a category;
- **inter-coder reliability**: how much two people coding the same data agree, measured by statistics such as **Cohen's kappa** or **Krippendorff's alpha** (0 = chance agreement, 1 = perfect).

## What to give me

- Your research question, in a sentence.
- The data, **after removing names and other identifying details** (see Step 0): pasted text, an attached document or PDF, or photos of handwritten notes or printed responses. Long data can come in batches.
- Which stage you are at, if you know: building a codebook, coding, finding themes, checking agreement with a second coder, or writing up.
- Optional: an existing codebook, your second coder's codes, quantitative results (for mixed methods), and where the work is going (school project, extended essay, competition, journal).

I ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (approach, codes, theme names, which disagreements to accept). Claude proposes; the student decides.

### Step 0: Anonymisation check (always first)

Qualitative data is the most sensitive kind of research data. Before any participant data is pasted into the chat:

1. Ask whether the data has already been de-identified. If not, ask the student to replace, before pasting:
   - names of participants and people they mention → `P01`, `P02`, `Teacher-A`, `Friend-B`;
   - schools, workplaces, clubs → `School-1`, `Club-A`;
   - towns, streets, addresses → a general description (`a coastal town`) or `[ADDRESS REMOVED]`;
   - phone numbers, emails, social media handles, ID numbers → `[PHONE REMOVED]`, `[EMAIL REMOVED]`;
   - exact dates of birth, and rare details that could identify someone (an unusual job, a specific event) → generalise them.
2. The student keeps the **key** (the list linking real names to pseudonyms) private, offline, and **never pastes it here**.
3. If pasted data still seems to contain identifiers, stop. Tell the student which **kinds** of identifiers appear and where (e.g. "a full name in segment 12"), without repeating the values, and ask for a redacted version before going on.
4. Check, briefly, that participants agreed to take part and that the student has the approval their school or institution requires (an ethics review, sometimes called an IRB, an institutional review board, or a teacher's sign-off). Consent to an interview does not automatically cover sharing the transcript with an AI service; if unsure, the student should ask their supervisor.
5. This step can be skipped only when no participant data is involved (for example, building a codebook from theory) or when the student confirms the data is already fully de-identified or public.

### Choose the workflow

| Keyword | Workflow | Use it to | Reference |
|---------|----------|-----------|-----------|
| codebook | 0 | Build a codebook (inductive, deductive or hybrid) | [references/codebook-and-grounded-theory.md](references/codebook-and-grounded-theory.md) |
| open-coding | 1 | Grounded theory open coding, memos, frequencies | same file |
| axial | 2 | Group codes into categories with the paradigm model | same file |
| selective | 3 | Find the core category and state a grounded theory | same file |
| thematic | 4 | Braun and Clarke reflexive thematic analysis | [references/thematic-and-content.md](references/thematic-and-content.md) |
| content | 5 | Systematic content analysis with counts | same file |
| llm-coding | 6 | Claude codes segments, validated against the student's own coding | [references/llm-coding-and-mixed-methods.md](references/llm-coding-and-mixed-methods.md) |
| mixed | 7 | Combine qualitative and quantitative results | same file |
| reliability | 8 | Measure agreement between two or more coders | [references/reliability-and-export.md](references/reliability-and-export.md) |

If the student names a workflow, use it. Otherwise infer it from the data and question; if it is ambiguous, ask. If several apply, run them in order (for example codebook → content → reliability). Load the matching reference file and follow its steps.

### Working rules

- **Never fabricate quotes, codes or counts.** Every quote is copied word for word from the student's data and labelled with its segment ID (e.g. `P03-S14`). If a segment ID scheme doesn't exist, create one with the student at the start (participant + segment number).
- Number the segments before coding, and keep a running coded table so later steps can be checked against it.
- Write memos for decisions (templates in the reference files): what was decided, why, and its effect.
- Counts (frequencies, co-occurrences, agreement statistics): if a code or analysis tool is available, use it; otherwise work them out step by step and show the working.
- Large datasets: code in batches of about 20–40 segments, carry the codebook and the running tables forward, and say which batches are done.
- Claude's coding is a proposal, not ground truth. In grounded theory and thematic analysis the researcher's interpretation leads; in reliability and LLM-coding workflows Claude's codes are compared with human codes before being trusted.

### Quality checklist (before finalising)

- [ ] Anonymisation check done; no identifying details in the analysed data; the key never shared
- [ ] Codebook has a definition, inclusion and exclusion criteria, and examples for every code
- [ ] Codes grounded in the data (in-vivo codes kept where possible)
- [ ] Constant comparison applied (segments compared with segments and with code definitions)
- [ ] Memos record the analytic decisions (theoretical, methodological, analytic)
- [ ] Category saturation assessed and recorded
- [ ] Theme definitions include scope and boundaries, not just topic labels
- [ ] Example quotes carry participant pseudonyms and context
- [ ] Inter-coder reliability calculated with a suitable statistic (kappa, alpha)
- [ ] Reliability benchmarks met (kappa above 0.60 at minimum, above 0.80 preferred)
- [ ] Disagreement resolution method recorded
- [ ] LLM-assisted coding (if used) has gold-standard validation, a bias audit and a transparency report
- [ ] Prompt versions kept with their agreement scores
- [ ] Human validation covers at least 10–20% of the LLM-coded data
- [ ] Mixed-methods work uses a joint display with explicit integration statements
- [ ] Trustworthiness criteria addressed (below)
- [ ] No fabricated quotes or codes: everything traceable to the data
- [ ] CAQDAS export layout given if the student uses NVivo, ATLAS.ti, Dedoose or MAXQDA

### Trustworthiness criteria

**Lincoln and Guba (1985): four criteria**

| Criterion | Strategies | How to show it |
|-----------|-----------|----------------|
| Credibility (internal validity) | Prolonged engagement, triangulation, peer debriefing, member checking, negative case analysis | Report time spent with the data; use several data sources; have a classmate or teacher review codes; share findings with participants |
| Transferability (external validity) | Thick description | Describe the context in enough detail for readers to judge whether it applies to theirs |
| Dependability (reliability) | Audit trail | Keep all coding decisions, codebook versions and memos |
| Confirmability (objectivity) | Reflexivity, audit trail | A positionality statement (how the researcher's own background may shape the analysis); a chain of evidence from data to findings |

**Tracy (2010): "big tent" eight criteria**

| Criterion | Description |
|-----------|-------------|
| Worthy topic | Relevant, timely, significant |
| Rich rigour | Enough data, suitable procedures, complexity |
| Sincerity | Self-reflexivity, transparency about methods |
| Credibility | Thick description, triangulation, many voices |
| Resonance | Transferable findings, evocative writing |
| Significant contribution | Theoretical, practical or methodological |
| Ethical | Procedural, situational, relational and exiting ethics |
| Meaningful coherence | Methods fit the goals; the study does what it claims |

## Output

Markdown in the chat, using the templates in the reference files. Start each piece of output with a header line:

```markdown
# Qualitative analysis: [workflow name] — [topic]
*Data: [n] segments from [n] participants/documents, anonymised: yes*
```

Typical outputs: codebook table; coded-segment table (segment ID | excerpt | codes | code type | memo); memos; frequency and co-occurrence tables; category map and theme map (plain-text diagrams in code blocks, or Mermaid); grounded theory statement; thematic write-up; reliability report; LLM-coding report; joint display. If the app can create files, offer the codebook or coded table as a downloadable .csv in the layout given in [references/reliability-and-export.md](references/reliability-and-export.md); the chat version always comes first.

## Limits of the phone version

- The original runs local anonymisation software (named-entity detection and pattern scanning), safety hooks and status files that stop identifiable data from reaching the AI, and saves pseudonym keys and anonymised copies on disk. Here the student anonymises the data before pasting, and Claude checks for remaining identifiers and stops if it finds any.
- The original sends thousands of segments to the Claude or OpenAI APIs in batches at temperature 0. Here Claude codes pasted segments in the chat, in batches; temperature cannot be set, so consistency is checked with repeat codings and the human validation steps.
- R and Python scripts for frequencies, kappa, alpha, chi-square tests and charts are replaced by step-by-step calculations (or a code tool if available); Fleiss' kappa, Gwet's AC1 and large charts are best computed in Google Colab or a spreadsheet.
- Process logs, output folders and file saving are replaced by labelled tables in the chat.
