# Search, screening and extraction

## Source matrix (Cochrane MECIR + PRISMA-S)

| Tier | Databases | Access | Notes |
|---|---|---|---|
| T1 core (mandatory) | MEDLINE/PubMed, Embase, CENTRAL (Cochrane Library) | PubMed free; Embase and CENTRAL usually need institutional access | The Cochrane minimum; Embase matters for drugs and European literature |
| T2 broad extension (strongly recommended) | Web of Science, Scopus, Epistemonikos | WoS/Scopus by subscription; Epistemonikos free | Citation indexes fill coverage gaps; Epistemonikos collects evidence syntheses |
| T3 trial registries (mandatory) | ClinicalTrials.gov, WHO ICTRP | Free | Unpublished and ongoing trials; key against publication bias |
| T4 language / region (depends on PICO) | CNKI, Wanfang, SinoMed (Chinese databases), LILACS (Latin America) | Chinese databases by subscription; LILACS free | Mandatory if Chinese-language studies are included; if not, state the restriction in PRISMA |
| T5 grey literature / preprints | Europe PMC (includes preprints), Google Scholar | Free | Google Scholar has no proper Boolean search: use only as a supplement; record terms and pages screened (first 200–300 results) |
| T6 citation tracking | OpenAlex, Semantic Scholar | Free | Also used for forward and backward citation chasing of included studies |

Missing any T1 or T3 source is a blocking defect: go back to Gate 1.

For each database write a final search string in its own syntax (do not reuse one string everywhere): PubMed MeSH terms + free text with field tags; Embase Emtree; CENTRAL Search Manager, one line per concept, combined at the end; CNKI subject terms + free text. Record for each database: date searched, the full string, records found, export format.

Practical notes for searching by hand:
- Some sites (e.g. Cochrane Library) block automation and need the user to tick a verification box and paste each line of a multi-line strategy; Claude provides the lines ready to paste.
- Institutional sign-in (for Embase etc.) can only be done by the student.
- Export RIS where possible (it keeps all fields); otherwise CSV, or copy titles and abstracts.
- Overlap between databases is expected. Deduplicate by DOI, then PMID, then normalized title (lower case, no punctuation), and record all source databases for each record (e.g. `pubmed+epmc+scopus`). PRISMA counts records per database before deduplication.

## Citation table (after deduplication)

| Column | Type | Notes |
|---|---|---|
| record_id | text | R1, R2, ... |
| pmid | text / NA | |
| doi | text / NA | |
| title | text | |
| abstract | text | |
| authors | text | first author et al. is enough |
| year | integer / NA | |
| journal | text / NA | |
| source_db | text | e.g. pubmed+embase |

Use `NA` for missing values, never blank.

## Screening table

| Column | Notes |
|---|---|
| record_id | as in the citation table |
| pass_a | include / exclude / uncertain (rater A, e.g. Claude) |
| reason_a | one line |
| pass_b | include / exclude / uncertain (rater B, independent) |
| reason_b | one line |
| final_decision | include / exclude when A and B agree; NA (to Gate 2) when they disagree or either is uncertain |
| adjudicated_by | who decided at Gate 2 |

## Cohen's kappa (worked method)

κ measures agreement between two raters beyond what chance would give.

1. n = number of records screened by both.
2. Observed agreement p_o = (records where A and B gave the same label) / n.
3. For each label L (include, exclude, uncertain): pA(L) = share of A's labels that are L; pB(L) = share of B's labels that are L.
4. Expected agreement p_e = sum over labels of pA(L) × pB(L).
5. κ = (p_o − p_e) / (1 − p_e).

Example: 100 records; both include 20, both exclude 65, the rest disagree (15). p_o = 0.85. A: include 25, exclude 75. B: include 30, exclude 70. p_e = 0.25×0.30 + 0.75×0.70 = 0.075 + 0.525 = 0.60. κ = (0.85 − 0.60)/(1 − 0.60) = 0.625 → acceptable.

Threshold: κ ≥ 0.60 acceptable; under 0.60 → criteria are vague, revise at Gate 1. Also report the confusion counts (e.g. include→exclude: 7). If a code tool is available, compute κ with it; otherwise show the working as above.

## Arm-level extraction table

One row = one treatment arm of one study.

| Column | Type | Notes |
|---|---|---|
| study_id | text | unique, e.g. `zhang2021` |
| arm_id | integer | 1, 2, 3 ... |
| treatment | text | one consistent spelling across the whole project (case-sensitive); the reference treatment (placebo / usual care) is fixed at M0 |
| n | integer | number randomized in this arm |
| analysis_set | ITT / PP / mITT / unclear | |
| outcome_type | binary / continuous | one type per analysis |
| r | integer / NA | binary: number of events |
| n_total | integer / NA | binary: denominator analysed |
| mean | number / NA | continuous |
| sd | number / NA | continuous; standard deviation, not standard error |
| follow_up_weeks | number / NA | NA allowed when the outcome is fixed to a time point (explain in notes) |
| effect_modifiers | JSON text | e.g. `{"mean_age": 42, "pct_female": 61, "baseline_severity": "moderate"}` |
| confidence | high / medium / low | low = mandatory human extraction |
| source_locator | text | e.g. `Table 2`, `Fig 3`, `Suppl p.4` |

Example rows:

```csv
study_id,arm_id,treatment,n,analysis_set,outcome_type,r,n_total,mean,sd,follow_up_weeks,effect_modifiers,confidence,source_locator
example_study,1,Placebo,100,ITT,binary,23,100,NA,NA,8,"{""mean_age"": 42, ""pct_female"": 61}",high,Table 2
example_study,2,DrugA,102,ITT,binary,35,102,NA,NA,8,"{""mean_age"": 43, ""pct_female"": 59}",high,Table 2
```

### Extraction validation checklist (report each failure by row)
1. All 14 columns present.
2. arm_id is a whole number; treatment is not empty.
3. n is a whole number ≥ 1.
4. analysis_set, outcome_type and confidence use only the allowed values.
5. Binary rows: r and n_total present, whole numbers, and r ≤ n_total.
6. Continuous rows: mean and sd present and numeric; sd > 0.
7. follow_up_weeks numeric or NA.
8. effect_modifiers is valid JSON (double quotes, matching braces) or NA.
9. At least 2 distinct treatment names (otherwise no network); check spelling variants (e.g. "Drug A" vs "DrugA").
10. Warn for every `confidence = low` row.
11. If a value looks like a standard error rather than SD, or percentages rather than counts, flag it.

### Pre-statistics check (before M5)
- Extraction passes the checklist above.
- A risk-of-bias table exists; every study in the extraction table has a RoB row and vice versa.
- Every RoB row is confirmed by the student.

## Full-text tracking

| Column | Values |
|---|---|
| record_id | |
| status | open_access / supplied_by_student / pending |
| source | e.g. PubMed Central, Unpaywall, library |

Only open-access full texts are fetched automatically (if web search can reach them). Paywalled items go on a checklist (title + DOI/PubMed link) for the student to obtain legally. "Pending" studies do not block the rest; PRISMA reports the count of full texts not retrieved.
