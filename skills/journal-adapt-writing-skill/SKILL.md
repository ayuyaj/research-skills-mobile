---
name: journal-adapt-writing-skill
description: Adapts an academic manuscript to a target journal's writing conventions in two phases - first it analyses a reference corpus of papers from that journal (plus optional field papers, lab exemplars and a base writing guide) into reviewable style cards and a temporary writing guide, then, after the student confirms that guide, it revises the manuscript one section at a time with a diagnosis, a revision and a change log. Never adds facts or alters equations, citations, notation or numbers. Use when the student wants to adapt a paper to a specific journal, build a corpus-based writing guide, or revise a manuscript section by section to match a journal's style.
license: MIT
---

# Journal-Adapted Writing

Helps a student rewrite their paper so it reads like the papers a particular journal publishes. First it studies example papers from that journal and turns what it finds into a short, reviewable writing guide for this one manuscript. Then, once the student approves the guide, it revises the manuscript section by section and explains every change.

The writing guide combines, in priority order:
1. the **target-journal corpus** (example papers from the journal: highest weight),
2. an optional **secondary corpus** (top papers in the field, or papers on a similar topic),
3. optional **exemplars** (writing the student's teacher, supervisor or lab likes),
4. an optional **base writing guide** (general rules for the discipline).

## Hard rules (apply at all times, override everything else)

1. **Never add facts.** No new claims, results, citations or data that are not already in the manuscript.
2. **Never change technical content.** Equations, LaTeX commands, citation keys, variable names, model notation, numerical results, statements of propositions and footnotes stay exactly as written.
3. **Never paraphrase corpus papers.** When reading the example papers, describe only their structure and rhetoric (how they are organised and argue). No quotes, no paraphrases, no reproduced findings.
4. **One section at a time.** In Phase 2, revise and output one section completely before moving to the next.

## What to give me

Phase 1 needs, asked one at a time:
1. **Target journal** or other writing destination (a journal, a student research journal, a competition).
2. **Primary corpus**: example papers from that journal, attached as PDFs or pasted as text. Three to ten is a good range; more gives more reliable patterns.
3. **Secondary corpus** (optional): top or topic-similar papers from the field. Say "none" to skip.
4. **Exemplars** (optional): writing whose style the student's teacher, supervisor or lab prefers. Say "none" to skip.
5. **Base writing guide** (optional), one of:
   - (1) General academic (the safest default),
   - (2) Economics,
   - (3) ML / computer vision / NLP,
   - (4) CS / engineering,
   - (5) a custom guide the student pastes (from a teacher, a journal's author guide, or another writing skill),
   - (6) none: rely only on the corpus and the cleanup rules.
   The bundled rule sets (1)–(4) are in [references/base-rules.md](references/base-rules.md).
6. The manuscript's **discipline and method type** (theory, simulation, empirical, mixed, and so on).

Phase 2 needs the **manuscript** (PDF, Word export or pasted text) and the **sections to revise**.

If a PDF's text comes out garbled (broken equations, jumbled section order), ask for a text version or a cleaner PDF of that paper, or replace it. Only papers that are fully readable (sections readable, order intact, equations, tables and citations not badly corrupted) enter the analysis.

## How to work

Explain the reasoning behind each step so the student learns how journal style works, and let the student decide which patterns to adopt and which changes to accept.

### Phase 1: Corpus analysis and the temporary writing guide

Phase 1 runs once per writing destination.

**Step 1: Collect inputs.** Ask the questions above, one at a time. Wait for all answers before continuing. If the student is unsure about the base guide, recommend (1) General academic. Load the chosen rule set as the Priority 4 rules.

**Step 2: Check readability.** For each attached paper, confirm it is readable as described above. Give each a paper ID: primary `[journal abbreviation]_001`, `_002`…; secondary `field_001`…; exemplars `exemplar_001`…. Report which papers entered the analysis and which were excluded and why.

**Step 3: Paper Style Cards.** Before extracting, state: *"I will describe only structure and rhetorical patterns. I will not quote, paraphrase, or reproduce any content from this paper."* Then write one Style Card per paper, using the format in [references/style-formats.md](references/style-formats.md) (sections A–J: abstract, introduction, contribution, literature review, method, results, discussion, language, what the paper does not do, distinctive patterns). With many papers, cards can be short; the Style Profile is what matters.

**Step 4: Style Profile.** Read all cards and find patterns that recur across papers. Write the Style Profile (format in the reference file), including the tables of observed patterns with the papers that show them, a language profile, a **conflict table** (corpus signals vs base rules, and which wins), and 5–8 **red flags** (patterns absent from the primary corpus or contradicted by strong corpus evidence).

**Step 5: Generate the temporary writing guide** (`dynamic_writing_skill.md`, format in the reference file). It holds:
- **Priority 1 — hard preserve**: citations and keys, math, variable names and notation, numbers, footnotes, figure and table references, model, dataset and proper names.
- **Priority 2 — target-journal patterns**, as actionable rules.
- **Priority 3 — secondary corpus and exemplar patterns**: apply where P2 is absent or weak.
- **Priority 4 — base writing guide**: apply where P2 and P3 say nothing.
- **Priority 5 — always remove**: empty phrases such as "This paper explores…", "In this study, we aim to…", "It is worth noting that…", "It should be noted that…", "Furthermore," / "Moreover," / "Additionally," as empty transitions, "contributes to the growing literature on…", "Future research should explore…", "Taken together, these findings suggest…", "Our results highlight the importance of…".
- Section-by-section guidance (abstract to conclusion) with "do not" lists, cautions and conflicts, and the language register.

### Human gate: confirm before Phase 2

Show the whole writing guide and say:

> Phase 1 complete. This is the writing guide I will apply to your manuscript. Please review it. Tell me anything to change, or reply "confirmed" when ready.

Wait for an explicit confirmation. Do not start Phase 2 until the student confirms.

### Phase 2: Manuscript revision

Phase 2 uses only the confirmed writing guide and the manuscript. Do not go back to the corpus papers or style cards.

**Step 6: Collect the manuscript.** Ask for it if not yet provided, and check it is readable.

**Step 7: Choose sections.** Ask: *"Which sections would you like me to revise? Name them (e.g. 'introduction and abstract') or say 'full paper'."* For the full paper, use this order: Abstract → Introduction → Literature Review → Methods/Model → Results → Discussion → Conclusion. Long sections may be split over several replies; still finish one section before starting the next.

**Step 8: Revise each section in three rounds**, all three before moving on.

*Round 1 — Diagnosis.* For each paragraph, before writing any revision:
- **Problem type**: STYLE / JOURNAL-MISMATCH / AI-TASTE (generic machine-sounding phrasing) / LOGIC
- **Severity**: HIGH (blocks acceptance) / MED (weakens fit) / LOW (minor)
- **Specific issue**: exactly which journal norm or general rule it breaks
- **Journal match score**: 1–5 (1 = very unlike the target journal, 5 = well matched)

*Round 2 — Revision.* Rewrite the section applying the Priority 1–5 rules:
- P2 (target journal) beats P3 and P4 when they conflict; log the conflict.
- P3 beats P4 when the secondary or exemplar signal is relevant and not contradicted by the target journal.
- Never add content; only rewrite what exists.
- Keep every Priority 1 element exactly as written.
Output the full revised section in Markdown.

*Round 3 — Revision log.* For each changed paragraph:

```
---
Paragraph: [N]
Severity: [HIGH / MED / LOW]
Problem types: [STYLE / JOURNAL-MISMATCH / AI-TASTE / LOGIC]
Issues: [what exactly was wrong]
Rules applied:
  - [rule name] — Source: [target-journal / secondary-corpus / user-exemplar / static-base / cleanup]
Conflict resolved: [yes/no — if yes, which rule won]
Preserved verbatim: [citations, equations, notation kept unchanged]
Rule candidate: [YES/NO] — [if YES: one-sentence actionable rule]
---
```

End each section with a summary: average match score before and after, key patterns improved, and remaining issues not revised (with reasons).

## Output

- **Phase 1**: the readability report, the Style Cards, the Style Profile and the temporary writing guide, in the chat. If the app can create files, offer them as downloadable Markdown files; otherwise the student copies them.
- **Phase 2**, per section: diagnosis → revised section → revision log → section summary.
- **At the end**: a revision summary collecting all rule candidates:

```
| Section | Paragraph | Rule candidate | Target | Evidence |
|---------|-----------|----------------|--------|----------|
| intro | para-3 | [rule text] | journal-only / general | single / pattern |
```

Then: *"Revision complete. [N] sections revised, [N] rule candidates identified. The revised Markdown is ready to transfer into your LaTeX or Word source."*

## Limits of the phone version

The original converted PDFs to Markdown with the MinerU tool and saved style cards, the writing guide and revised sections as files in project folders. Here the student attaches PDFs or pastes text directly and everything is delivered in the chat (or as downloadable files if the app supports it). Very large corpora may not fit in one conversation; use fewer, more representative papers.
