# Replication package templates

## README (AEA-style replication README)

```markdown
# Replication package for "<Paper title>"

<Authors>, <year>. <Journal or venue, or "unpublished project">. <DOI of paper if any, else [FILL]>

## Overview
The code in this package constructs the analysis files from the raw data and produces all
tables and figures in the paper. The master script `<code/00_run_all.R>` runs everything.
Expected runtime: <[FILL]>.

## Data Availability and Provenance Statements
- [ ] I certify that the author(s) have legitimate access to and permission to use the data in this package.
- [ ] I certify that the author(s) have documented permission to redistribute/publish the data contained in this package. (Or: some data cannot be redistributed; see below.)

### Statement about rights
<who owns each dataset, under which licence or agreement>

### Summary of availability
- [ ] All data are publicly available.
- [ ] Some data cannot be made publicly available.
- [ ] No data can be made publicly available.

### Details on each data source
<one paragraph per dataset: name, provider, URL or citation, date accessed, licence,
 whether included, how to obtain it if not included, cost, waiting time>

## Dataset manifest
| File | Description | Source (URL / citation) | Access | Licence | Provided? |
|---|---|---|---|---|---|
| data/raw/<file> | <…> | <…> | public / DUA / purchase | <…> | Y/N |

## Computational requirements
- Operating system: <…>
- Software: <R 4.x.x / Stata 18 / Python 3.x> 
- Packages: <list with versions, or "see renv.lock / requirements.txt">
- Hardware: <CPU, RAM>; approximate runtime: <…>
- Random seeds: set in <file:line>

## AI-generated analytical outputs (only if applicable)
| Output | Model and version | Date run | Prompt (verbatim, or file) | Settings | Raw output kept in | Post-processing | Human check |
|---|---|---|---|---|---|---|---|

## Description of programs
| Program | Purpose |
|---|---|
| code/00_run_all.<ext> | Runs everything in order |
| code/01_clean.<ext> | Builds analysis data from raw data |
| … | … |

## Instructions to replicators
1. <Obtain restricted data as described in data/access-restricted-data.md, if any.>
2. <Set the working directory to the package root.>
3. Run `<code/00_run_all.R>`.
4. Outputs appear in `output/tables` and `output/figures`.

## List of tables and figures
| Exhibit | Program | Line | Output file | Note |
|---|---|---|---|---|
| Table 1 | code/02_descriptives.R | 45 | output/tables/table1.tex | |
| Figure 1 | code/03_figures.R | 12 | output/figures/fig1.pdf | |

## Known discrepancies
<EXPLAINED differences between re-run and published numbers, with the named reason>

## References
<data citations; only real ones supplied by the author>
```

## Restricted-data access note (`data/access-restricted-data.md`)

```markdown
# Access to restricted data

| Dataset | Provider | How to apply | Cost | Expected wait | Files expected in data/raw/ |
|---|---|---|---|---|---|
| <name> | <organization> | <application process, DUA> | <…> | <…> | <exact filenames> |

The code in `code/` runs unchanged once these files are placed in `data/raw/`.
No restricted data, and no unreviewed extracts of it, are included in this package.
Any tables in `output/` built from restricted data passed disclosure review on <date> (<rule used, e.g. cells < 10 suppressed>).
```

## Data inventory script (run on the computer that holds the data)

Lists each file's size, SHA-256 checksum, row count and column names, and flags columns whose names suggest personal data. It never prints data values. For restricted data, the output must pass disclosure review before leaving that computer.

```python
import hashlib, csv, os, re, sys

ROOT = "data/raw"            # folder to inventory
PII = re.compile(r"name|email|phone|mobile|address|street|post_?code|zip|birth|dob|ssn|"
                 r"national_?id|passport|student_?id|ip_?addr|lat|lon|gps|comment", re.I)

print("| File | Bytes | SHA-256 | Rows | Columns | Possible personal-data columns |")
print("|---|---|---|---|---|---|")
for folder, _, files in os.walk(ROOT):
    for f in sorted(files):
        path = os.path.join(folder, f)
        h = hashlib.sha256(open(path, "rb").read()).hexdigest()
        rows, cols = "", ""
        flagged = ""
        if f.lower().endswith(".csv"):
            with open(path, newline="", encoding="utf-8", errors="replace") as fh:
                reader = csv.reader(fh)
                header = next(reader, [])
                rows = sum(1 for _ in reader)
            cols = ", ".join(header)
            flagged = ", ".join(c for c in header if PII.search(c))
        print(f"| {path} | {os.path.getsize(path)} | {h[:16]}… | {rows} | {cols} | {flagged} |")
```

Remind the student: check that each CSV's first row really is a header; remove the row counts if even counts are sensitive under their agreement.

## Master script skeletons

R (`code/00_run_all.R`):

```r
# Run from the package root
set.seed(20260101)
source("code/01_clean.R")
source("code/02_descriptives.R")
source("code/03_regressions.R")
source("code/04_figures.R")
writeLines(capture.output(sessionInfo()), "output/sessionInfo.txt")
```

Stata (`code/99_run_all.do`):

```stata
version 18
clear all
set seed 20260101
do "code/01_clean.do"
do "code/02_analysis.do"
log using "output/logs/sessionInfo_stata.txt", text replace
about
creturn list
log close
```

Python (`run.py`): call each step's main function in order, set `random`/`numpy` seeds at the top, and write `pip freeze` output to `requirements.txt`.
