---
name: dataset-codebook-generator
description: Profiles every variable (column) of a tabular dataset into a codebook, also called a data dictionary, giving each column's role, type, missing values, unique values, levels or range, and flags coded values whose meaning is unknown as NEEDS DICTIONARY instead of guessing what they mean. Use when the student has a spreadsheet, CSV or survey export and asks for a codebook, data dictionary, variable list, or wants to know what the columns in their data are.
license: MIT
---

# Dataset Codebook Generator

Turns a table of data into a clear codebook: one row per variable, describing what kind of data it holds and how complete it is. Numbers and counts come from the data itself; the meaning of codes like `sex = 1` comes only from the real data dictionary, never from a guess.

## What to give me

- The data: paste it as a table or CSV text, attach the file (CSV, TSV or Excel), or, for a big file, the output of the profiling code in [references/profiling_code.md](references/profiling_code.md).
- Any documentation that came with the data: a data dictionary, a questionnaire, a survey codebook or a readme. A photo of a printed page is fine.
- Optionally, the categorical cut-off (default 20, see below) if the data has scales with many levels.

If the data may contain personal information (names, addresses, ID numbers, dates of birth), ask the student to remove or replace those columns before sharing. Ask for missing inputs one at a time.

## How to work

Explain the reasoning behind each step so the student learns how to describe a dataset, and let the student make the key choices (roles, cut-off, which dictionary is authoritative).

### Step 1: Profile the data

Work out the numbers from the data, never from memory or expectation.

- If a code or analysis tool is available and the file is attached, use it to compute the profile (the code in [references/profiling_code.md](references/profiling_code.md) does exactly this).
- If not, and the table is small enough to read in the chat (roughly up to 100 rows), count by hand carefully and show the working for anything non-obvious.
- If it is too big for either, give the student the profiling code to run in Google Colab (free, runs in a phone browser, nothing to install) and ask them to paste the output back.

For each column record:

| Field | Meaning |
|---|---|
| name | column name exactly as written |
| role | id / continuous / categorical / binary / date / text (rules below) |
| type | how values are stored: whole numbers, decimals, text, dates |
| n | number of rows |
| missing | count and % of empty cells |
| unique | number of different non-empty values |
| summary | categorical/binary: each level with its count (top 15); continuous: min, Q1, median, Q3, max, mean, SD; date: earliest and latest; text/id: 3 example values |
| label, units | left blank: filled only from the real dictionary |
| needs dictionary | yes/no (rule below) |
| notes | flags and reminders |

(Q1 and Q3 are the quartiles: the values a quarter and three quarters of the way up the sorted data. SD is standard deviation, a measure of spread.)

### Role rules (a heuristic: the student must confirm)

Decide in this order. The column's type and name come first so that measurements are not mistaken for ID numbers in small datasets. The cut-off is the categorical maximum, default 20 distinct values.

1. **date**: stored as dates, or (text columns only) more than 80% of a sample of values read as dates. A numeric column such as a year (1990) is never treated as a date; it goes on to the numeric rules.
2. **binary**: exactly 2 distinct non-empty values.
3. **Numeric columns:**
   - **id**: whole numbers, an ID-like name (`id`, or containing `_id`, `id_`, `uid`, `mrn`, `subject`, `patient`, `record`, `accession`), and more distinct values than the cut-off.
   - **categorical**: whole numbers with no more distinct values than the cut-off (a coded scale).
   - **continuous**: anything else (decimals, or many distinct whole numbers).
4. **Text columns:**
   - **id**: ID-like name with more distinct values than the cut-off, or every value unique in a table of at least 50 rows.
   - **categorical**: no more distinct values than the cut-off.
   - **text**: anything else.

Raise the cut-off for scales with many levels; lower it to push more columns into continuous or text.

### The NEEDS DICTIONARY rule

The meaning of a coded value is not visible in the data. It lives only in the official dictionary.

- A **categorical or binary** column is flagged when its levels are bare codes: numbers, or short tokens of 3 characters or fewer such as `Y`, `N`, `M`, `U`, `NA`, `T`, `F`.
- A column whose levels are already readable words (`never` / `former` / `current`) is **not** flagged.
- A column that **mixes** numeric codes with a label (`1` / `2` / `3` / `Unknown`) **is** flagged: one label does not explain the codes beside it.
- A **text** column (too many values to list) is flagged when every value is a bare code (`S01` … `S29`). Its levels are not listed. Number strings in a text column (`45`, `67`, …, `unk`) are read as measurements, not codes, so that column is not flagged.
- Every **continuous** column gets the note "[NEEDS DICTIONARY] confirm units and measurement method" (not the yes flag).
- Every **date** column gets the note "[NEEDS DICTIONARY] confirm whether this is an event, measurement or enrolment date".
- Every **id** column gets the note "identifier candidate: exclude from analysis variables".

### Step 2: Review roles with the student (gate)

Show the codebook table and walk through it. Role inference is only a heuristic, so the student confirms each role. Look especially for a coded scale read as continuous, a number stored as text, or a column wrongly marked as an ID. Do not move on until the student approves the roles.

### Step 3: Resolve NEEDS DICTIONARY items (gate)

For every flagged column, ask the student for the meaning of each code from the real dictionary (which document, which page, sheet or row), or to confirm that none exists. Fill label, units and level meanings **only** from that source, and cite it (document > sheet or page > row). Never write `sex: 1 = male` because "that is the usual coding". If no dictionary is available, the flag stays in place.

Example: in a health survey, `sex` (levels 1/2) and `fatty_liver_grade` (0 to 4) are flagged because their levels are bare codes; `smoking_status` (never/former/current) is not.

### Step 4: Hand off

Confirm with the student that no NEEDS DICTIONARY flags remain unresolved before the codebook is treated as the authority for analysis. Remind them to remove personal information before sharing the codebook, because it contains example values.

### Known blind spots (tell the student)

- Codes longer than 3 characters that are not numbers (`C50.9`, `S001`) are not recognised as codes, so their categorical column is not flagged.
- A whole-number coded column with more distinct values than the cut-off is classed continuous and not flagged. The Step 2 role review is where it gets caught.
- Likewise, codes exported as number strings in a text column with more values than the cut-off are read as measurements and not flagged.

## Output

```markdown
# Codebook: [file name]

- Rows: [n]
- Columns: [n]
- Columns needing a data dictionary: **[n]**

> [NEEDS DICTIONARY] rows need their meaning filled from the official data dictionary. Meanings were not guessed.

| Variable | Role | Type | Missing % | Unique | Summary | Needs dictionary |
|---|---|---|---|---|---|---|
| `bmi` | continuous | decimal | 0.0 | 143 | median 25.1 [23.0–27.2], range 16.4–33.9 | |
| `sex` | binary | whole number | 0.0 | 2 | 1=104, 2=96 | ⚠️ YES |

## Columns requiring dictionary lookup
- `sex`: fill level meanings and units from the official data dictionary, and cite it, before use in analysis.

## Notes
- [continuous, date and id notes]
```

For categorical summaries show up to 6 levels as `value=count`, then "…". In the chat, summarise the counts (rows, columns, columns needing a dictionary) and show the table; do not paste long raw output. If the app can create files, offer the codebook as a downloadable .md or .csv file as well.

## Limits of the phone version

The original ran a Python profiler on the computer that read CSV, Excel, Parquet, Stata and SAS files and wrote codebook.json and codebook.md. Here Claude profiles small tables in the chat, uses a code tool if one is available, or gives the student the profiling code to run in Google Colab. Stata, SAS and Parquet files need Colab.
