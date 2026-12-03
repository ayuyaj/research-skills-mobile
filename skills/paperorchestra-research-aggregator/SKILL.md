---
name: paperorchestra-research-aggregator
description: Gathers scattered experiment material the student pastes or attaches (AI assistant chat exports, notebook and training-log output, results files, lab notebook photos, notes) and extracts the experiments, numeric results and insights into a structured, verified research summary and experiment log ready for paper writing. Use when the student wants to turn messy logs, notes or chat histories into a paper, asks to pull results out of their experiment history, or has data and notes but no clear idea summary or experiment log yet.
license: MIT
---

# Experiment Log Aggregator

Turns a pile of messy research material (chat histories with AI assistants, notebook output, results tables, lab notebook pages, notes) into two clean documents: an **idea summary** (what the research is about) and an **experiment log** (what was done and what the numbers were). Every number is traced to where it came from, and nothing is invented.

It prepares the inputs for a five-step paper-writing method (outline, figures, literature review, section writing, refinement) from the PaperOrchestra paper (Song et al., 2026, arXiv:2604.05018).

## What to give me

Any text, files or photos that record the project, for example:
- exported chats with ChatGPT, Claude, Copilot or other coding assistants;
- Jupyter or Colab notebooks (with their output), training or run logs, printed program output;
- results tables, CSV or spreadsheet files, `metrics` or `results` files;
- project notes, a README, lab notebook pages (photos are fine), config files with settings.

Do **not** paste passwords, API keys, tokens, `.env` or credential files. If some material is long, send it in parts.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which project, which numbers are correct, what the research question is).

### Step 0. Is this needed? (decision gate)

| Situation | Action |
|---|---|
| The student already has a clear idea summary and an experiment log with numbers | Skip this skill. Go straight to outlining the paper. |
| Either is missing and the student has material to share | Run the steps below. |
| Either is missing and nothing has been shared yet | Ask for material (list above), one kind at a time. |
| They exist but look thin (idea under about 5 lines, no numbers in the log) | Ask whether to add more material or continue as is. |

### Step 1. Gather and list the material (discovery)

As material arrives, keep an inventory table: item, type, priority, size, notes. Skip binary or unreadable files and anything that looks like credentials, and say so. Ask the student to split very long items.

Read in this priority order when there is a lot:
1. Notes and memory files that summarise the project (project notes, assistant "memory" or instruction files).
2. Chat histories and conversation logs that include tool or program output.
3. Structured results (metrics, evaluation or results files, CSV tables).
4. Notebooks with their outputs.
5. Training and run logs.
6. Project instruction files and rule files.
7. Task lists and to-dos (what was planned versus done).
8. General README and notes.

Material types and their usual value: results files, experiment configs, notebooks, run logs, metrics and ablation files (an ablation removes one part of a method to see its effect) are high value; READMEs, notes and config files are medium; generic logs are low (look at their headings only).

If there are more than 50 items, show the inventory and get the student's confirmation before going on.

### Step 1.5. Choose one project (mandatory)

A paper can only be written about one project. If the material covers more than one, show a numbered list (project name or folder, number of items) and ask: "Which project should this paper be based on? Choose a number." **Do not continue until the student answers.** If there is only one, say "Only one project found: name. Using it for the paper." Ask whether any items that look unrelated should be dropped; when unsure, keep them, because extraction is conservative.

### Step 2. Extract experiments (in batches)

Work through the material in batches of roughly 40–50 KB of text (a few long chats or logs at a time), grouped by type. For each batch, apply the extraction rules and record schema in [references/extraction-and-synthesis.md](references/extraction-and-synthesis.md) and add the records to one running `experiments` list. Key rules:
- Extract every number with its units and context (dataset, baseline, condition). Unclear context: `"context": "unclear"`. If a metric has several values, keep them all with their contexts.
- Rebuild tables from any tabular text ("Method A: 0.82, Method B: 0.79" counts).
- Group repeated attempts ("v1, v2", "round 3", "attempt 2") as `iterations` of one experiment, in time order.
- Confidence: `high` = explicit numbers with clear method and metric names; `medium` = numbers with incomplete context; `low` = only qualitative or very informal.
- **Summaries are not evidence.** Numbers that appear only in a recap or summary (for example an assistant's wrap-up message, or "this session is being continued...") get `"evidence_source": "summary"` and must be `low` confidence until checked against a result file or program output. Other values: `"file"` (a results or data file) and `"tool_output"` (printed program output).
- Add `[UNVERIFIED]` to a number that appears only once in an informal statement ("seemed like around 85%").
- Strip personal data: emails, real names, institutions, keys, passwords, tokens. Set `pii_stripped: true` if anything was removed.
- Skip compiler warnings and stack traces (unless they made an experiment fail), install steps, to-dos (save them for open questions) and template boilerplate.

If a batch has nothing to extract, record `{"experiments": []}` for it.

### Step 2b. Validate the extraction

Check the combined list (this replaces the original validator):

Errors (fix before Step 3):
- [ ] It is a JSON object with an `experiments` array.
- [ ] Every record has `experiment_id` and `confidence`.
- [ ] Every record has at least one of `hypothesis`, `method`, `results`, `research_question`.
- [ ] `confidence` is exactly `high`, `medium` or `low`.
- [ ] `evidence_source`, if present, is exactly `file`, `tool_output` or `summary`.
- [ ] Any record with `evidence_source: summary` has `confidence: low`.
- [ ] Every results table has a `headers` list and a `rows` list.

Warnings:
- [ ] A `low` confidence record with no numbers (no `key_numbers`, no tables).
- [ ] An empty `experiments` list: allowed, but confirm with the student, because the result will have no data.

Report: "Validation PASSED: N experiments, N warnings. Confidence: N high / N medium / N low. Result tables found: N."

### Step 3. Synthesise (one pass)

Merge all records into one research story using the synthesis schema and rules in the reference file. In short:
- Duplicates of the same experiment: keep the most complete numbers. Conflicting numbers: use the most recent if timestamps exist; otherwise show both values, add a `data_quality_warnings` entry, and ask the student which is right.
- More than one unrelated research question: set `research_question_count` to the number, list them all, and flag it (the project was already chosen, so do not re-ask; let the student decide what to cut).
- One results table per condition or dataset; always include the student's own method as a row; mark missing cells `N/A` and single low-confidence values `[UNVERIFIED]`.
- Iteration history: only meaningful changes, in time order.
- Open questions: ones raised in the material ("TODO: test on X") and gaps (a metric measured on one dataset only).
- **Never fabricate data. Past tense only** (what was done and observed). **No "state of the art" or "best" claims** unless the material shows a comparison against a named published method on a public benchmark.

### Step 4. Format the two documents

Write both documents with the templates under Output. Where a part was not found, put the placeholder text shown, never a guess. Then review with the student:
1. Show the idea summary and ask: "Does this accurately capture your research question and method?"
2. Show the table headings of the experiment log and ask: "Are these the correct metrics and baselines?"

Revise until the student agrees.

### Step 5. Audit report and handoff

Give the audit report (format below). If it lists data-quality warnings, discuss them before any paper writing: unverified numbers lead to wrong claims in the paper. Then tell the student what is still needed before outlining the paper: a **template** (the required section headings or a LaTeX template) and **guidelines** (page or word limit, deadline, formatting rules).

### Error handling

| Situation | Action |
|---|---|
| A file cannot be opened or is not text | Skip it; note it in the report. |
| An item is very long | Ask for it in parts, or read the first part and note the truncation. |
| An extraction comes out malformed | Redo it once, fixing the error; if still broken, mark that batch `failed` in the report and continue. |
| No results tables after synthesis | Warn: paper writing needs numeric data; suggest adding result tables by hand. |

### Hard rules

1. Only read the material; never alter the student's originals.
2. No personal information or credentials in the outputs.
3. Summaries are not evidence (see Step 2).
4. Never fabricate results; mark doubtful numbers `[UNVERIFIED]`.
5. Do not continue past Step 1 without confirmation if there are more than 50 items.

## Output

**idea summary** (sparse idea format):

```markdown
# Title taken from the first sentence of the research question

## Problem
2–4 sentences from research_question (or: _[Research question not detected in logs]_)

## Hypothesis
hypothesis (or: _[Hypothesis not detected in logs]_)

## Method
method_summary (or: _[Method not detected in logs]_)

## Key Contributions
- 2–5 bullets (or: _[Contributions not detected in logs]_)

## Open Questions
- only if any
```

**experiment log**:

```markdown
# Experimental Log

## 1. Experimental Setup
**Datasets:** bullets  **Baselines:** bullets  **Metrics:** bullets
**Implementation:** prose  **Notes:** prose
(or: _[Experimental setup not detected in logs]_)

## 2. Raw Numeric Data
### Table title
_[Data confidence: medium]_   (only for low or medium)
_[UNVERIFIED: taken from a summary or recap, re-check against a source file]_   (only if from a summary)

| Method | Metric 1 | Metric 2 |
| ------ | -------- | -------- |
| ...    | ...      | ...      |

(no tables: _[No numeric result tables detected in logs. Paper writing needs numeric data; consider adding result tables manually.]_)

## 3. Qualitative Observations
prose (or: _[Qualitative observations not detected in logs]_)

### Iteration History
**iter_1:** description
  - Outcome: outcome
```

**Audit report**:

```markdown
# Aggregation Report
## Material read
- items received, items skipped (and why), batches processed, failed batches
## Synthesis Summary
- Research question detected: yes/no
- Hypothesis detected: yes/no
- Result tables: N
- Iterations detected: N
- Open questions: N
- Distinct research questions: N
## Data Quality Warnings
- one per warning
## Result Table Confidence
- **Table title**: high/medium/low (sources: exp_1, exp_2)
## Next Steps
| Input | Status |
|---|---|
| Idea summary | generated (review recommended) |
| Experiment log | generated (review recommended) |
| Template or section list | MISSING: please provide |
| Guidelines (limits, deadline) | MISSING: please provide |
```

Show the extraction records and the synthesis JSON only if the student asks, or as a collapsed appendix. If the app can create files, offer the two documents as `idea.md` and `experimental_log.md` downloads; the chat version is always enough.

## Limits of the phone version

The original scanned AI coding-agent cache folders (`.claude`, `.cursor`, `.antigravity`, `.openclaw`) and project folders on the computer with a Python discovery script, batched and validated the results with scripts, and wrote the files into a workspace. On a phone Claude cannot see the device's folders, so the student pastes or attaches the material, and the script checks are applied as checklists in the chat.
