---
name: paper-proof
description: Checks a research paper before submission by comparing the paper against itself and checking its reference list. Finds bold table results that are not the best, claimed improvements that do not add up, abstract numbers found nowhere else, average columns that are not averages, references to labels that do not exist, inconsistent acronyms, spellings and symbols, small style slips, and cited references that may be invented, wrong or retracted. Use when the student is writing or reviewing a paper (LaTeX, Word or PDF), asks to check citations or a bibliography, or wants a paper checked before submission.
license: MIT
---

# Paper Proofreader

Finds the mistakes reviewers notice first: a citation to a paper that does not exist, a bold number that is not the best in its column, a "9.5% gain" that is really 5.9%, an abstract that still quotes an old result. Every finding comes with where it is in the paper and what was compared.

## What to give me

- The paper: LaTeX source pasted into the chat (main `.tex` plus any `\input` files and the `.bib` file), or the paper attached as a PDF or Word file. Pasting the LaTeX gives the most complete check, because a PDF loses table rows, columns and bold.
- Whether it is the student's own paper or someone else's submission they are reviewing (this changes what is allowed, see step 7).

If the paper is long, ask the student to send it in parts (for example: abstract and introduction, then results and tables, then the bibliography) and keep a running list of findings. Ask for one missing thing at a time.

## How to work

Explain the reasoning behind each check so the student learns what reviewers look for, and let the student decide what to change. Never edit numbers in the paper yourself.

1. **Map the paper.** Note the files and their order (`\input`, `\include`, `\subfile` put them in reading order), the abstract, every table (with its label and caption), every `\label`, every `\ref`/`\cref`/`\autoref`, every `\cite` key, and the bibliography entries. Ignore comments (`%`), `\iffalse` blocks, `comment` environments, the preamble and macro definitions when reading prose. Do not read math, URLs, cite keys or column specs as words.

2. **The paper against itself.** Run each check in the table below. If a code or analysis tool is available, use it to recompute percentages and averages; otherwise work each one out step by step and show the working.

   | Check | What to look for |
   |---|---|
   | Bold that is not best | A bold number that is the only bold one in its column (within its group of rows) but not the best of that column. Decide which way is better from ↑/↓ arrows, the metric (accuracy, BLEU: higher is better; error, FID, perplexity, latency: lower is better) or the caption ("higher is better"). If models are in columns, read by row. Stay quiet when a column has several bold numbers (ties), the caption explains bold ("not significantly worse"), bold marks the best of each category, or the table compares pairs. |
   | Claimed changes | "From A to B, a p% improvement" and "an N× speedup": recompute p as relative change ((B − A) / A × 100) and as points (B − A), and N as B / A or A / B. Allow for rounding. Report what it actually is. |
   | Abstract numbers | Every decimal number in the abstract should appear in the text or a table (rounding allowed: 28.43 → 28.4). Where the abstract talks about a gain, it may instead be a difference or relative change between two numbers of one table column. A number found nowhere is probably from an older run. |
   | Averages | An "Avg", "Average" or "Mean" column should equal the mean of the numbers before it in each row (all of them, or the last few, whichever set the other rows use), allowing for rounding. If most rows disagree, the table uses another definition (weighted); leave it alone. |
   | Text against tables | A sentence that points to a table (`Table~\ref{tab:main}`) and quotes a number: that number should be in the table, or be a difference or relative change of two of its numbers. Report it only when a cell is within 5% of it (likely a stale or mistyped value), and name that cell. |
   | Labels | `\ref` to a label never defined (prints as **??**) is an ERROR; a label defined twice; a figure or table never referred to in the text. |
   | Citations | A `\cite` key with no bibliography entry (prints as **[?]**) is an ERROR; bibliography entries nobody cites (list them, do not check them). |

3. **The paper as a whole.** Check consistency:
   - **Acronyms** (short forms like CNN): spelled out two different ways (WARNING); spelled out again after the first definition; used before it is spelled out; spelled out only in the abstract or a caption (the abstract and captions do not count as the first definition).
   - **One term, two spellings**: "pre-training" and "pretraining", "data set" and "dataset". Give how often each appears and where the first is. Do not report noun/adjective pairs like "ground truth" / "ground-truth".
   - **British and American spelling mixed**: "optimise" in a paper that otherwise writes "optimize", "modelling" next to "modeling".
   - **Symbols** (LaTeX): one symbol given two meanings ("Let $N$ be the number of layers", later "Let $N$ be the batch size").

4. **Style notes** (LaTeX only; all are notes, not errors): a word written twice ("the the", also across a line break); "a"/"an" wrong, reading acronyms letter by letter ("an LSTM", "a CNN", "an mAP"); `Figure \ref` with a plain space instead of `Figure~\ref` (the line can break before the number); straight double quotes `"` in text (LaTeX prints two closing quotes; use ``` `` ``` and `''`); `\cite{a}\cite{b}` instead of `\cite{a,b}`; "Fig." and "Figure" (or "Eq."/"Equation", "Sec."/"Section") mixed; "et al" without its period, "e.g" or "i.e" missing a period. These fixes are mechanical: offer to write the corrected line for each one, one at a time.

5. **Each cited reference.** For every entry the text actually cites, check that it exists (by DOI, then arXiv id, then title), that it matches its entry (title, first author, other authors, year), that it is not retracted, and whether a preprint has since been published at a venue. Also flag duplicates (two entries with the same DOI, arXiv id or title).
   - If web search is available in this chat, tell the student that only the reference titles and identifiers will be searched, then look each one up (Crossref, OpenAlex, Semantic Scholar, arXiv, doi.org).
   - Otherwise, do not guess. Mark every reference **UNCHECKED**, point out any that look suspicious from the entry alone (impossible year, malformed DOI, arXiv id that does not fit the year, title and venue that do not fit), and give the student a short list of links to search themselves (doi.org/<DOI>, arxiv.org/abs/<id>, a title search on Google Scholar or Crossref).
   - Use these verdicts:
     - **NOT FOUND**: no database has a work with this title, and at least two were searched. Likely invented (common in AI-written bibliographies) or badly mistyped. Show the closest title if there is one. Ask the student where the reference came from. Never invent a replacement.
     - **MISMATCH**: the work exists but the entry differs (year, first author, a DOI that points to another work). Suggest the correction with its link. A year more than one year *earlier* than the record's is an error; a *later* year is only a note (a later version or reprint).
     - **RETRACTED**: the work is marked retracted. Say so plainly.
     - **PUBLISHED SINCE**: cited as an arXiv preprint but published at a venue; say where.
     - **UNKNOWN / UNCHECKED**: could not be looked up. Not an error.
   - Workshop papers, theses, technical reports and book chapters are often missing from these databases; say NOT FOUND may be a false alarm for them. Skip web pages, software and `@misc` entries with no DOI or arXiv id.
   - If the student wants a corrected bibliography, write the corrected entries as a separate code block, show what changed, and let the student replace the original. Only include corrections a database actually confirmed.

6. **Number findings are questions, not verdicts.** A paper may follow a convention the check cannot see (bold for "not significantly worse", for the best of each category). Present number warnings as questions and let the student decide.

7. **Reviewing someone else's submission.** Treat the paper as confidential. List points for the reviewer to check, with page numbers, and say "each point is something to check, not a verdict on the paper". Do not write the review. Do not search the web for the reference list unless the student agrees; if they do, search only the references' titles and authors (published work by others), never text from the submission. On a PDF, only sentence-level checks work (claimed changes, abstract numbers, consistency); table checks need the LaTeX.

## Output

Start with one line saying what was read and what was not (for example "references not looked up: no web search").

```text
The paper against itself:
ERROR     main.tex:23  reference to tab:ablaton, which is never defined: it prints as ??
WARNING   main.tex:15  the abstract says 29.1, which is not in the text or any table (an outdated number?)
WARNING   main.tex:26  from 27.3 to 28.9 is a 5.9% relative change (1.6 points), not 9.5%
WARNING   main.tex:41  tab:main, BLEU ↑: 28.1 is bold but 28.9 (SMA-large) is higher

The paper as a whole:
note      main.tex:28  "pretrained" (1×) here, "pre-trained" (1×) elsewhere, first at main.tex:20: one spelling throughout?

Style:
note      main.tex:22  "a alternative": "an" before "alternative"
note      main.tex:23  "Table \ref{": write "Table~\ref{" so the line never breaks before the number

References:
NOT FOUND  vaswani2018  "Attention Is What You Need" — closest: "Attention Is All You Need" (2017). Where did this come from?
MISMATCH   hu2021       year 2022 in entry; record says 2021 (link)
UNCHECKED  smith2020    no web search in this chat — check: https://doi.org/...

Not cited anywhere in the text (not checked): unused2020

Summary: 1 ERROR, 3 WARNINGS, 3 notes, 1 NOT FOUND, 1 MISMATCH, 1 UNCHECKED
```

Give a location for every finding: file and line if the student pasted LaTeX with line numbers, otherwise the section and a short quote of the sentence; page number for a PDF. If the student prefers, give the same findings as a markdown table with columns Level | Where | Finding.

## Limits of the phone version

The original is a Python command-line tool that parses the whole LaTeX project and automatically queries Crossref, arXiv, Semantic Scholar and OpenAlex, caching the answers and writing a corrected `.bib` file. Here Claude carries out the same checks by reading the pasted text, looks references up only if web search is turned on in the chat (otherwise marks them UNCHECKED), and writes corrected entries in the chat instead of a file. Very long papers need to be sent in parts.
