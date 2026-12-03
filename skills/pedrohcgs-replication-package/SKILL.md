---
name: pedrohcgs-replication-package
description: Assembles a replication package following the AEA Data and Code Availability Standard (DCAS), openICPSR and Social Science Reproduction Platform expectations - a standard replication README, a dataset manifest, computational requirements, a table/figure-to-script map, a DCAS compliance checklist and a plan for confidential data. Use when the student wants to build a replication or reproducibility package, prepare a data-and-code deposit for a journal or repository, check DCAS compliance, or make a project reproducible by a stranger.
license: MIT
---

# Replication Package Builder

Helps a student package their data, code and results so that a stranger could re-create every table and figure from scratch, with no "ask the author" steps. Built to the standard used by economics journals (AEA DCAS), and useful for any project that should be reproducible, including school research projects and competitions.

**Core principle:** the package must be reproducible by a stranger who has only the data and the README. Every table and figure maps to the exact script and line that produces it.

Terms, explained once:
- **Replication package**: the folder you hand over with your paper: data (or instructions to get it), code, outputs and a README.
- **DCAS** (Data and Code Availability Standard): a checklist that many economics journals use to judge such packages.
- **openICPSR, Zenodo, Dataverse**: online archives where packages are deposited and given a DOI (a permanent link).
- **Master script**: one script that runs everything in the right order.

## What to give me

Ask for these one at a time, starting with the first:

1. The paper or report: paste the text, attach the PDF, or list its tables and figures with titles.
2. The project's folder and file list (typed, pasted, or a screenshot of the file browser).
3. The code: paste each script, or at least the parts that create each table and figure, plus the master script if there is one.
4. For each dataset: where it came from, whether it is public, and any licence or data-use agreement (DUA: the contract that says who may use the data and how). Column names (a CSV's header row) help; actual data values are not needed.
5. Software and versions (R, Stata, Python, key packages), the computer used, and roughly how long the code takes to run.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (where to deposit, which licence, how to handle restricted data).

### Step 0: Pre-flight

1. Identify the analysis language(s) from the file list (`.R` with `renv.lock` or `DESCRIPTION`; `.do`; `.py` with `requirements.txt`, `environment.yml` or `pyproject.toml`). A project may use several; record all.
2. Find the outputs folder and the **one-command entry point** (e.g. `00_run_all.R`, `99_run_all.do`, `run.py`, `Makefile`). If there is none, flag it: DCAS requires a single master script. Offer to write one from the student's scripts.

### Step 1: Write the standard replication README

Fill the README template in [references/templates.md](references/templates.md). Put `[FILL]` on any field that cannot be worked out from what the student gave. **Never invent a data source, a licence, a DOI or a runtime.**

- **Overview**: title, authors, one-line summary.
- **Data Availability Statement**: for each dataset, public / restricted / proprietary, and whether it is included in the package. This is the field journals reject most often; be explicit.
- **Dataset manifest**: one row per file: filename, description, source (URL or citation), access (public / DUA / purchase), licence, provided in package (Y/N). Apply the personal-data check below to the column names.
- **Computational requirements**: operating system, software and versions, key packages, approximate runtime, memory, any need for a cluster or special hardware.
- **AI-generated analytical outputs** (only if a model was used to *produce data*, e.g. text coded or classified by an AI): for each, the exact model name or version and the date it ran, the prompts word for word, settings, where the raw model output is kept, post-processing, and who checked a sample and how. AI help with *writing code* is not an analytical output; it belongs in the journal's AI-use disclosure.
- **Run instructions**: the single master-script command, then the expected outputs.
- **Table/Figure → script:line map**: one row per exhibit: `Exhibit | Program | Line | Output file`. Build it by matching each table and figure in the paper to the script lines that write it (look for commands that save tables or figures, and for `\input{}` or `\includegraphics{}` in a LaTeX manuscript). This map is the heart of the package.

**Personal-data check on column names** (never look at or ask for actual values): flag columns whose names suggest personal information, such as name, first/last name, email, phone, address, street, postcode/zip, date of birth/dob, age with exact birth date, national ID/SSN/passport, student ID, IP address, GPS/latitude/longitude, free-text comments. Flagged files need a decision in Step 5 before they go anywhere.

For file sizes, row counts and checksums (SHA-256: a fingerprint that proves a file has not changed), give the student a short script to run on the computer that holds the data (template in [references/templates.md](references/templates.md)). If the data are restricted, the whole manifest output (file names, sizes, row counts, column names) must pass the data provider's disclosure review before it leaves that computer or is pasted into any chat.

### Step 2: Capture the computational environment

Tell the student exactly what to run, per language, to record versions (they run it where the code lives and paste back the output):

- **R**: `renv::snapshot()` to create `renv.lock`; `sessionInfo()` saved to `output/sessionInfo.txt`.
- **Python**: `pip freeze` saved to `requirements.txt` (or export the conda `environment.yml`); record the Python version.
- **Stata**: `about`, `creturn list` and the `which` list for user-written commands, saved to `output/sessionInfo_stata.txt`; every `.do` file must begin with `version NN`.
- **Container** (recommended for complicated setups): offer a `Dockerfile` that pins the base image and language version.

### Step 3: Confirm the results reproduce before packaging

Ask whether the code has been re-run from scratch (ideally on a clean computer or a fresh browser notebook) and the new numbers compared with the paper. Help compare: the student pastes the re-run outputs; check each claimed number against the paper within a stated tolerance (e.g. identical to the reported decimal places).

- **FAIL** (a number differs beyond tolerance, with no explanation) → **block**: do not build a package around numbers that do not reproduce. List the failing claims and stop.
- **EXPLAINED** (differs, but with a recorded named reason, e.g. a known random-seed or software-version difference) → allowed; carry the note into the README's "Known discrepancies".
- **All PASS, or PASS + EXPLAINED** → continue.

If the student cannot re-run yet, mark the audit row `[FILL]` and say the package is not ready to deposit.

### Step 4: Lay out the tree and the DCAS checklist

Propose this folder structure (the student copies real files in; anything missing gets `[FILL]`):

```
replication_package/
├── README.md                # Step 1
├── data/
│   ├── raw/                 # as obtained (or a pointer + DUA note if restricted)
│   └── analysis/            # constructed analysis files
├── code/                    # numbered scripts + master script (00_run_all.* / 99_run_all.do)
└── output/                  # tables/, figures/, logs/, sessionInfo, renv.lock / requirements.txt
```

Then fill the **DCAS checklist**, marking each item PASS / FAIL / `[FILL]`:
- Data Availability Statement present.
- Every dataset has source, access and licence.
- Master script present, runs everything with one command.
- Computational requirements stated.
- Every table and figure mapped to program:line.
- No absolute or machine-specific paths in code (e.g. `C:/Users/Ana/Desktop/...`); paths are relative to the package folder.
- Seeds set for every random step.
- Licence file: a code licence (e.g. MIT or BSD) plus a data-use statement.

Scan the pasted code for absolute paths and for random functions without a seed, and list each one with its line.

### Step 5: Confidential data

Look through the manifest for restricted, proprietary or personal data (government administrative records, census research-centre data, purchased panels, linked health data, survey data with names).

- **Never put restricted data in `data/`.** Replace it with a pointer: the provider, how to apply, the access cost and the expected waiting time.
- Write `data/access-restricted-data.md` (template in [references/templates.md](references/templates.md)), the note a reproducer follows to get the same inputs.
- Confirm the **code still ships**: DCAS requires code that runs on the restricted data even when the data cannot be deposited.
- Any small extracts or tables included must pass disclosure avoidance (suppressing or rounding small cells so no individual can be identified) before going into `output/`.

## Output

```markdown
# Replication Package: [Paper Title]
**Date:** [YYYY-MM-DD]  **Languages:** [R / Stata / Python]  **Deposit target:** [openICPSR / Zenodo / Dataverse / school archive]

## DCAS checklist
| Item | Status |
|---|---|
| Data Availability Statement | PASS / FAIL / [FILL] |
| Dataset manifest (source · access · licence) | ... |
| One-command master script | ... |
| Computational requirements | ... |
| Table/Figure → program:line map | ... |
| No machine-specific paths · seeds set | ... |
| Reproducibility check (Step 3) | PASS / EXPLAINED-only / FAIL (blocker) / [FILL] |
| Confidential-data note (if applicable) | ... |

## Package tree
<tree from Step 4>

## Open [FILL] items
[one line per unresolved field]
```

Then the full README, the manifest, the exhibit map and (if needed) the restricted-data note, each in its own fenced markdown block so the student can copy them into files. If the app can create files, offer them as downloads too.

**Verdicts:**
- All checklist items PASS (or PASS plus `[FILL]`) and reproducibility PASS / EXPLAINED-only: package ready once `[FILL]` items are completed.
- Any reproducibility FAIL: **blocked**; numbers that do not reproduce are not deposited.
- Restricted data found but no access note written: **blocked** until Step 5 is done.

**Not in scope:** judging whether the research design is sound, uploading to an archive (the student does this and receives the DOI), or de-identifying raw data (the student and data provider are responsible).

## Limits of the phone version

- The original scanned the project folders, ran a data-inventory script (sizes, SHA-256, row counts, column names), captured environments and ran a separate reproducibility audit before building the folder tree on disk. Here the student pastes file lists, code and outputs; I build the README, manifest, map and checklist in the chat and give scripts for the steps that need the real computer.
