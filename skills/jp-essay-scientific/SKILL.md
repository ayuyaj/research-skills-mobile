---
name: jp-essay-scientific
description: Researches, drafts and revises a cited academic essay through a nine-step process (question, reading list, outline, deliberately rough draft, outline from memory, reorder, sentence rewrites, fact-check, final cold read), with a mechanical checklist gate after every step. Claims taken from sources keep source tags through every revision and end as in-text citations and a reference list in the chosen style (APA by default). Use when the student wants to write, or be coached through writing, an evidence-based essay that answers a real question for an academic reader.
license: MIT
---

# Cited Scientific Essay Writer

Helps a student produce an essay that answers one real question with published evidence, cites every borrowed claim correctly, and reads clearly. It follows a step-by-step writing process with a check after each step, so no step gets skipped.

## What to give me

- The question or topic, e.g. "What made dinosaurs dominate the land?".
- Length in words (at least 500; 1,000 if not given). The length is a ceiling: the final essay lands between 90% of it and the target.
- Language (the language you asked in, if not given) and citation style (APA if not given; ABNT, MLA, Harvard, Chicago, Vancouver and others on request).
- Who will read it (default: an academic reader, a student or researcher in a neighbouring field).
- How you want to work: **Claude drafts** (you approve the question, outline and final), or **coach mode** (you write the drafts; Claude does the research support, critiques, checks and fact-check).
- If web search is not turned on in this chat: the sources themselves, as PDFs, pasted articles or photos of pages.

I ask for anything missing one question at a time, starting with the question.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices: the question, the thesis, which sources to trust, and which rewrite to keep.

Keep every intermediate product as a labelled block in the chat (**Question card**, **Sources**, **Research notes**, **Outline**, **Outline review**, **Draft**, **Recall**, **Outline 2**, **Draft 2**, **Edits**, **Rewrites**, **Facts**, **Recall 2**, **Final**), so later steps can be checked against earlier ones. If the app can create files, these can also be offered as downloads.

After each step, run its **gate** from [references/gates.md](references/gates.md): a checklist of things that can be checked mechanically (counts, presence, matches). Print the gate result as PASS, or FAIL with the items to fix, and fix them before moving on. Gates check structure, not taste: do not grade the prose's quality yourself, because models judge writing poorly and reward overwriting. Quality comes from the steps.

### Step 1: Question
Agree with the student on one question a reader could answer two ways, and on who the reader is. The reader decides what needs explaining, which keeps out glossary clutter. Record the Question card: question, reader, length, language, style, working mode. The student confirms it.

### Step 2: Reading list
Sources are **published works only** (articles, books, reports, reputable data), not the student's own notes or this conversation.
- If web search is available, research from three points of view: a sceptic's, a newcomer's and an expert's. Open and read each source before taking notes from it. Otherwise ask the student for the sources and read what they supply.
- For each source, write a notes block in this format:
  ```
  ## <id>                 (short id, e.g. xie2013)
  Link: <url or DOI>
  Cite: <in-text citation exactly as it will appear, e.g. (Xie et al., 2013)>
  Reference: <full entry in the agreed style>
  Notes:
  <findings, methods, sample sizes, key numbers, and short verbatim quotes>
  ```
- Also write Research notes: the three readers' questions, the strongest objection to the likely thesis, and gaps in the evidence.
- **Never invent a source, a number or a quote.** Quotes are copied exactly from text actually read. If a reference detail (volume, pages, DOI) cannot be confirmed, mark it `[to check]`.

### Step 3: Outline
Write a thesis that answers the reader's own question (what to think or do, not "what the studies found"), a **carrier** (the person, case or event the reader follows through the essay), and a **puzzle** that the ending answers. Then one sentence per planned paragraph. About ten points per thousand words is the centre, not a quota. Mark each point with the source ids it will use.
Then switch roles to a **critic** and attack the outline: Outline review = `APPROVED` or numbered objections. Revise until approved; the student has the final say.

### Step 4: Rough ("bad") draft
Write straight through in one voice, carried by the case, about 15% over the target length (it will shrink). At most one named study per paragraph, with the figures that make each claim concrete; extra detail goes into short footnotes. Mark every claim taken from a source with its id, `[@id]`, only where that source's notes support it. No headings. In coach mode the student writes this draft.

**Style for an academic reader:** precision matters more than ease. Use the field's exact term and keep using the same one. Scope each claim to what the evidence shows (population, method, effect size). Keep hedges that report a real limit of the evidence; cut hedges that only soften. Write plainly otherwise (see the style notes in the reference file).

### Step 5: Outline from memory
A fresh reader reads the draft **once**, then writes one sentence per paragraph from memory in their own words, says what they took away, and says where they would have stopped reading by choice. Understanding a paragraph is not the same as wanting to read the next one. Claude cannot truly forget its own draft, so the best fresh reader is the student or a friend. If the student wants Claude to do it, Claude writes the Recall but says plainly that it is a weaker substitute.

### Step 6: Reorder
Compare the Recall with the Outline: what was lost, merged or misplaced, and where interest dropped. Write Outline 2, then rebuild Draft 2 on it: paragraphs first, then sentences. Fix structure before polishing sentences, so no effort goes into paragraphs that will move or disappear. Keep every `[@id]` on the claim it supports.

### Step 7: Rewrite sentences
As an **editor**, mark flawed spans at four levels: word, sentence, paragraph, essay (Edits). For each flawed span, write three genuinely different versions, or a one-line reason it stands (Rewrites). Do not rewrite sentences that are not flawed. The student chooses (or Claude chooses in drafting mode and says why); every choice must reach the text. Keep `[@id]` tags.

### Step 8: Fact-check
As a **fact-checker**, list every factual claim in the text and mark each one **supported** (with its source id), **fixed** (corrected against the notes) or **cut** (Facts). Change nothing else: accuracy gets its own pass and never restyles, because smooth prose makes claims feel truer than they are.

### Step 9: Can it be better?
A second cold read (Recall 2), as in Step 5. Done when the recall matches Outline 2 and the reader would have kept reading. Make the needed fixes, then stop: one round only, because every further round of self-revision drifts away from what the essay meant to say.

### Final
Write the Final essay: a title; replace each `[@id]` with that source's `Cite:` text; end with a `## References` section listing the `Reference:` line of every cited source (and only those), ordered as the style requires. Run the final gate.

## Output

1. The labelled process blocks, step by step, each followed by its gate result.
2. The **Final** essay in markdown: title, body with in-text citations, `## References`.
3. A short final report:
   ```markdown
   **Words:** [n] (target [t], allowed [0.9t]–[t])
   **Sources cited:** [n]
   **Fact-check:** [s] supported, [f] fixed, [c] cut
   **References to check:** [any entries marked to check]
   ```
For word counts, use a code or analysis tool if one is available; otherwise count paragraph by paragraph and show the totals.

## Limits of the phone version

- The original runs on a computer: a script checks each step's gate (word counts, source links actually fetched, quotes matching the notes, banned patterns), separate sub-agents act as fresh reader, critic, editor and fact-checker, and every step is saved as a file in an essay folder. Here Claude applies the same gates as checklists in the chat, plays the roles in turn, and keeps the steps as labelled blocks.
- A cold read by Claude of its own draft is weaker than a real fresh reader; the student or a friend is preferred.
- Sources come from the app's web search when it is on, otherwise from what the student supplies.
