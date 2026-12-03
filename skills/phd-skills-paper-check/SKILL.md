---
name: phd-skills-paper-check
description: Checks a paper against its code, results and citations before submission - every number traced to its source, consistent terminology, code and formulas matching the text, BibTeX metadata and cited claims, evaluation integrity, the venue's reviewer checklist and anonymity - and returns a prioritised list of issues with specific fixes. Also prepares a research code repository for open-source release. Use when the student asks to verify claims, check numbers, compare formulas with code, audit a paper, check citations or BibTeX, run a reviewer checklist or anonymity check, or prepare code for release.
license: MIT
---

# Paper Check

Every number, method claim and citation in a paper must trace back to code, data, results or a cited source. This skill audits a paper against those sources and returns a prioritised list of issues with specific fixes.

For a code-release request, follow [references/code-release.md](references/code-release.md) and skip Steps 1–4.

## What to give me

- The paper: the PDF, or the LaTeX source (`.tex` files), attached or pasted. Section by section is fine for long papers.
- The bibliography (`.bib` file), for citation checks.
- The sources the numbers come from: result files (JSON, CSV), logs, configs, or screenshots of result tables.
- The code that implements the method (the key files), for code and formula checks.
- The venue's reviewer checklist or guidelines, and both the anonymous and the named PDF if anonymity matters.

Not everything is needed for every check. Ask which checks the student wants, then ask for the files those checks need, one at a time.

## How to work

Explain the reasoning behind each check so the student learns what reviewers look for, and let the student decide which fixes to apply.

### Step 1: Gather the files

Identify from what the student provides: the main paper text and its structure, the `.bib` file, result files, configs, evaluation scripts and logs, the code modules the methods refer to, the built PDFs and the venue's guidelines. List what is available and what is missing; checks without their inputs are marked "not checked", never guessed.

### Step 2: Run the seven checks

Run all seven by default. If the student names specific checks (for example only citations), run only those, with only the inputs they need (check 5 needs just the `.bib` file and the sentences that cite it).

#### 1. Numbers

For every number in the paper (dataset sizes, metric values, percentages, counts):
1. **Extract** the number and its context (section, sentence).
2. **Trace** it to its source: result file, code output, config, log.
3. **Verify** it matches exactly (watch rounding, percentage vs decimal).
4. **Note** the rounding convention and check it is consistent.
5. **Flag** any number that does not match its source or cannot be traced.

Record each as a row of the Numerical Audit table. Common errors:
- rounding inconsistencies (3.14 in the text, 3.1415 in a table),
- stale numbers from earlier experiments not updated after re-runs,
- percentage vs absolute confusion,
- off-by-one dataset counts (header row counted or not),
- hand-typed counts, a unit that differs from the text (subjects vs examinations, images vs instances), or repeat counts taken from the full set instead of the included set.

If a code or analysis tool is available, use it to recompute numbers from uploaded result files; otherwise recompute step by step and show the working.

#### 2. Terms

1. Extract all defined terms from the methods section.
2. Search for each term across all sections.
3. Flag inconsistent usage: the same concept with different names ("tag head" vs "classification head"); the same name with different meanings; terms defined but never used, or used but never defined.

#### 3. Code vs paper

For each method or algorithm described:
1. Find the corresponding code (function, class, module).
2. Compare the description with the implementation.
3. Check specifically: algorithm steps match the code flow; hyperparameters (settings like learning rate) in the text match config or code defaults; architecture descriptions match the model code; loss equations match the loss code; training procedures match the training scripts; any closed API model names and call dates match the saved run records.

Common mismatches: the paper describes an idealised version and the code has unmentioned edge cases; hyperparameters changed during development but not in the paper; a method described in the paper was later changed or removed from the code.

#### 4. Formulas vs code

For each equation:
1. Identify the equation and its variables.
2. Find the code that implements it.
3. Map each mathematical operation to its code equivalent.
4. Verify: summation bounds match loop bounds; divisions handle edge cases (division by zero); normalisation factors match; gradient flow matches (`detach`, `no_grad`); reductions match (mean vs sum).

#### 5. Citations

Read the `.bib` file and find every `\cite{...}`, `\citep{...}`, `\citet{...}` (or every reference in a PDF). Check every entry and every citing sentence, not just that the paper exists.

1. Extract the claim and the cited key.
2. **Metadata check against DBLP or Crossref** (public databases of publication records). If web search is available, search DBLP for the exact title (for example `site:dblp.org "paper title"`) or look up the DOI on Crossref, and check:
   - author names (spelling, order, completeness),
   - title (exact, from the published version, not the preprint), and cite the published version when one exists,
   - venue and year (publication year, not submission or preprint year).
   Flag each discrepancy with the corrected value and its source. Without web search, list the entries to check and ask the student to paste the DBLP or publisher record; never "correct" metadata from memory.
3. **Claim support**: for each citing sentence, quote the passage of the cited source that supports it. This needs the cited paper's text (attached by the student, or opened via web search):
   - locate the exact table, figure or sentence, and check any number matches,
   - watch for a population narrower or wider than the source's ("adults" vs "the population"), a renamed term described backwards, a reason the source does not give, a guideline edition that lacks the wording, and a rule known only second-hand,
   - if no passage supports the sentence, recommend dropping it or softening it to qualitative wording.
   If the source text is not available, mark the claim "unverified", not "correct".

#### 6. Evaluation integrity

Read the evaluation scripts and result files. Check for:
- data leakage between train, validation and test splits,
- off-by-one errors in metric computation,
- wrong aggregation (micro vs macro averaging),
- misaligned ground truth and predictions,
- division-by-zero edge cases,
- results that do not reproduce from the evaluation scripts,
- class names that imply a different meaning than the source labels or the annotation geometry,
- conversion penalties: when a baseline's native output format differs from the reference format, pass the references through the baseline's conversion and back and score them against themselves. A score well below 100 means the conversion penalises the baseline. Choose the fix on references only, and disclose any rescoring of a held-out set and any earlier look at it.

Where possible, ask the student to rerun the evaluation (for example in Colab) and paste the output, then compare it with the paper's values.

#### 7. Reviewer checklist and anonymity

Go through the venue's reviewer checklist item by item (reproducibility, dataset contribution, attribution and licenses of data, personal data and human subjects, negative societal impact, limitations, AI-use statement) and record where the paper answers each. Compare any disclosed third-party processing of participants' data (such as a closed API) with the run records. Reviewers need not read the supplement, so each item needs at least one main-text sentence pointing to its supplement section.

Then search the text of both PDFs for:
- leftover placeholder text and TODO markers (anonymous and named versions),
- in the anonymous PDF: author, institution and ethics-board names, places, annotator credentials, repository handles or URLs.

### Step 3: Merge findings

Merge everything into one prioritised list:
- **HIGH** (must fix before submission): wrong numbers, wrong claims, missing citations, leftover placeholders, anonymity leaks, missing ethics statement.
- **MEDIUM** (should fix): inconsistent terminology, stale but close numbers.
- **LOW** (nice to have): minor formatting, optional improvements.

Before reporting, check each finding:
1. It is backed by specific evidence (file, line or section, exact value).
2. Numerical comparisons are exact, not approximate.
3. Verified issues are kept separate from suspected ones.
4. Each fix is specific enough to act on.

Refine any finding that fails these checks.

### Step 4: Offer fixes

For HIGH issues with clear fixes (wrong numbers, typos, stale values), show the location and current text, the verified correct value from its source, and the replacement text. Ask the student to confirm before treating any fix as applied; the student makes the edit in their own document.

## Output

```
## Paper Check Report

### Summary
- Files checked: N paper files, M code files, K result files
- Issues found: X HIGH, Y MEDIUM, Z LOW
- Not checked (inputs missing): [list]

### HIGH
1. [Check] Description
   - Paper says: "..." (file/section:line)
   - Code/data shows: "..." (file:line)
   - Suggested fix: specific replacement text

### MEDIUM
[same format]

### LOW
[same format]

### Numerical Audit
| Paper claim | Location | Source file/code | Source value | Match? |
|-------------|----------|------------------|--------------|--------|

### Unverified Claims
| Location | Claim | Cited paper | Status | Suggestion |
|----------|-------|-------------|--------|------------|

### Reviewer Checklist
| Item | Main-text location | Supplement section | Status |
|------|--------------------|--------------------|--------|

### Corrected BibTeX Entries
(ready-to-paste entries, each with a comment naming its DBLP or Crossref source)

### Verified Claims
(claims checked and correct)
```

Tag each issue with its check name.

## Limits of the phone version

The original skill searched the project folder for files, fetched cited papers with a command-line tool, ran the evaluation scripts, extracted PDF text with `pdftotext` and could edit the `.tex` files directly. Here the student attaches or pastes the files; Claude reads them in the chat, uses web search for DBLP/Crossref and cited papers only if it is available, and gives fixes the student applies in their own document. Evaluation reruns happen on Colab or the student's computer.
