---
name: dataset-version-manifest
description: Locks a dataset version with a deterministic content-hash manifest (a file fingerprint plus row counts, column names and one fingerprint per column), checks later copies against it, and reports exactly which file, column or row count changed. Use when the student needs to prove an analysis ran on the intended data, freeze the data before analysis, check whether their data changed, or record what changed between two versions of a dataset.
license: MIT
---

# Dataset Version Manifest

Helps a student "lock" the exact version of their data before analysing it, so that later they can prove the results came from that data, and so that any change is noticed instead of slipping through silently. A manifest stores fingerprints of the data, not the data itself.

## What to give me

- What the student wants to do: **lock** a version, **verify** a copy against a lock, or **compare** two versions.
- To lock: the data file(s) (attached, or run the code in Colab), the random seed used in the analysis if any (a seed is the number that makes "random" steps repeatable), and a short provenance note in their own words (where the data came from and which version it is).
- To verify: the saved manifest (pasted) and the current data file(s), or the verify output from Colab.
- To compare: the two manifests, pasted.

Ask for these one at a time.

## How to work

Explain the reasoning behind each step so the student learns why data versioning matters, and let the student confirm the seed, provenance note and any new version.

### Key ideas (explain briefly the first time)

- **Hash / fingerprint**: SHA-256 turns any file into a 64-character code. Change one character in the file and the code changes completely, so equal codes mean equal content.
- **Deterministic**: the same data always gives the same manifest. No timestamp is stored unless the student asks for one.
- **Logical vs byte comparison**: CSV and TSV tables are compared on their content (row count, column names, per-column hashes of the literal cell text in row order), not raw bytes, so re-saving with different quoting or line endings, or reordering columns, is not reported as a change. Binary table formats (Excel, Parquet, Stata, SAS) are also checked byte by byte, because they hold things the column hashes do not see (variable labels, other Excel sheets, file metadata).

### How the hashes get computed

Hashes must be computed from the actual files. Never estimate, invent or "remember" a hash, and never say data is unchanged without a real verification.

- If a code or analysis tool is available and the files are attached, use it with the code in [references/manifest_code.md](references/manifest_code.md).
- Otherwise, give the student that code to run in Google Colab (free, runs in a phone browser) and ask them to paste the printed result or the manifest back.
- If neither is possible and the table is small enough to paste in full, Claude may compare two pasted versions cell by cell, but must label the result "manual comparison, not a hash verification".

### Step 1: Lock the version (gate)

1. Build the manifest at the moment the data is frozen for analysis.
2. Before locking, confirm with the student that the seed and provenance note are correct. The manifest is the record they will cite as "this is the data the results came from". The provenance note is the student's own text; never invent it.
3. Include only deterministic files: data files and result tables (CSV). Leave out Word, PowerPoint, PDF and image files, because they embed timestamps or render details and change every time they are saved.
4. If a table has a column that changes on every export (such as an export timestamp), list it as an ignored column so the rest of the table is still checked.
5. Tell the student to save the manifest with the project.

### Step 2: Verify before each run (gate)

1. Before re-running an analysis, verify the current files against the manifest.
2. If drift is found, stop and show the drift report exactly as computed. Never downplay a changed column.
3. Do not continue on changed data unless the student explicitly acknowledges the change and re-locks a new version. Silently re-running on changed data is the failure this skill exists to prevent.
4. Interpret each line with the drift table below.

### Step 3: Compare two versions

When the data was changed on purpose, compare the old and new manifests. Present the changes (added, removed or changed columns, row-count change) so the student can record what changed. The student approves the new version before it replaces the locked one.

### Drift categories

| Report line | Meaning |
|---|---|
| `CHANGED bytes: F` | A non-table file's fingerprint is different. |
| `CHANGED bytes: F (column hashes match; …)` | A binary table (Excel, Parquet, Stata, SAS) has the same column contents but different bytes: labels, metadata or other sheets changed, or it was simply re-saved. Reported, not cleared. Not reported when an ignored column is present in that file, so in that case label or metadata changes are not detected. |
| `CHANGED header F: [...] -> [...]` | The raw CSV/TSV header changed in a way the parsed names hide (e.g. duplicate names `a,a`). Checked only when the lock recorded a header. |
| `MISSING file: F` | A locked file is gone. |
| `UNEXPECTED file: F` | A file is present that was not in the lock. |
| `ROW COUNT F: a -> b` | The number of rows changed. |
| `ADDED column F:c` / `REMOVED column F:c` | The set of columns changed. |
| `CHANGED column F:c` | The values in column c changed, even if the row count is the same. |

A manifest only proves the data is the same as when it was locked. It does not prove the data is correct, and it is only as trustworthy as the moment it was locked. A manifest holds no data values, but the provenance note may hold context, so check it for personal information before sharing.

## Output

When locking, show a summary of the manifest:

```markdown
## Manifest locked
- Seed: 42
- Provenance: "[student's note]"
- Files: 1

| File | SHA-256 (first 12 chars) | Rows | Columns |
|---|---|---|---|
| survey_2026.csv | 3f9a1c0be27d… | 214 | 18 |
```

When verifying or comparing:

```markdown
## Verify result: DRIFT (3)  (or: OK, all N files match)
| Report line | What it means | What to do |
|---|---|---|
| ROW COUNT survey.csv: 214 -> 209 | 5 rows were removed | Find out why before analysing; re-lock only if intended |
```

Show the full manifest JSON only if the student asks for it. If the app can create files, offer `manifest.json` as a download.

## Limits of the phone version

The original ran a Python command-line tool on the computer (manifest, verify and diff subcommands, with a strict mode that stops automated pipelines on drift). Here the same logic is given as code for a code tool or Google Colab; Claude cannot compute real hashes without one. Compatibility with manifests written by the original tool's older versions was not kept.
