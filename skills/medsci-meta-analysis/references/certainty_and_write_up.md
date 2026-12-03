# Certainty, write-up and final checks

Load in Phases 6b–10.

## GRADE: certainty per outcome

- Rate **each outcome** in the Summary of Findings table: high / moderate / low / very low. One review-level "moderate certainty" sentence tells a reader nothing about the outcome they care about.
- Domains: risk of bias, inconsistency (heterogeneity), indirectness (applicability), imprecision (wide CI, few participants), publication bias. DTA uses GRADE-DTA, with risk of bias from QUADAS-3 (or QUADAS-2).
- For every downgrade name the domain and the reason.
- With fewer than 4 studies, judge each domain in words and state the limitation.
- Single-arm proportions: GRADE-informed narrative starting at low; report the per-outcome rating, not "certainty was not assessed".

Summary of Findings table:

| Outcome | Studies (participants) | Pooled estimate (95% CI) | Prediction interval | Certainty | Reasons for downgrading |
|---|---|---|---|---|---|

## Source-fidelity audit (Phase 6b) record

| Claim (manuscript line) | Code output (file / line) | Primary source (paper, table/figure, page) | Match? |
|---|---|---|---|

Pick three numbers at random from Results each time the analysis changes. One mismatch blocks progress. Typical failure: a 2x2 table typed by hand into a `matrix()` from a misread paper table, with the data file correct; every later document repeats the wrong number, so internal consistency checks all pass and only a back-check against the paper finds it. If typing is unavoidable, add a comment:

```r
# source: extraction.csv row 7 (Smith 2020), events_arm1 = 0, events_arm2 = 1
# checked against Smith 2020 Table 2, page 5
fisher.test(matrix(c(0, 45, 1, 55), nrow = 2, byrow = FALSE))
```

## Trace every number (DI-6, DI-7)

- k for an analysis = number of **distinct studies** contributing to it, counted from the analysis data after confirming one row per study (a study may have several rows). The review-wide k is a separate number, taken from the pool lock. When writing k, state how it was counted.
- For every table, figure and reported number, record its source data, the code that produced it and where it went. Anything typed into a caption or edited by hand sits outside that chain and will not update when data change.

## PRISMA items most often missed (check by hand first)

From a published audit of radiology reviews against PRISMA 2020 (Park 2022, Korean J Radiol, PMID 35213097):

| PRISMA item | What is missing | Observed |
|---|---|---|
| 20a | For **each** synthesis, a brief summary of contributing studies' characteristics and risk of bias | 0/24 |
| 27 | Which of extraction forms, extracted data, analysis data and code are public, and where | 0/24 |
| 24a–c | Registration number, where the protocol is, any amendments (an explicit "not registered" satisfies 24a) | 0/24 |
| 22 / 15 | Certainty per outcome, and the method used | 9% |
| 13f / 20d | Sensitivity analysis method and result | 28% |
| 18 | Risk of bias per study, study by study | 32% |
| 13d | Rationale for the synthesis model | 28% |
| 16b | Studies that looked eligible but were excluded, cited individually with reasons | 25% |
| Abstract 3, 12 | Eligibility criteria and registration in the abstract | 0/24 each |

Then run the full checklist: PRISMA 2020 (27 items / 42 sub-items) or PRISMA-DTA, and **separately** the abstract checklist with its own denominator. A manuscript can meet all main items and still fail most abstract items; one combined score hides that. If web search is available, fetch the official checklist; otherwise use the items here and ask the student to check the official list.

## PRISMA-DTA (27 items)

PRISMA-DTA (McInnes MDF et al. JAMA 2018; correction 2020) **deletes PRISMA items 15 and 22** and **adds D1 and D2**. Paraphrased:

| # | Topic | What to check |
|---|---|---|
| 1 | Title | Identified as a systematic review/meta-analysis of DTA studies |
| 2 | Abstract | Scored with the abstract checklist below |
| 3 | Rationale | Why, against what is known |
| D1 | Clinical role of index test | Intended use and place in the care pathway; reasoning for a minimally acceptable accuracy |
| 4 | Objectives | Participants, index test, target conditions |
| 5 | Protocol/registration | Where to read it; registration number |
| 6 | Eligibility | Participants, setting, index test, reference standards, target conditions, design; report characteristics; reasons |
| 7 | Information sources | All sources with dates covered and last search date |
| 8 | Search | Full strategy for every source, repeatable |
| 9 | Study selection | Screening, eligibility, inclusion (and in meta-analysis) |
| 10 | Data collection | Piloted forms, independent/duplicate extraction, contact with authors |
| 11 | Definitions | Target conditions, index tests, reference standards, design, setting |
| 12 | Risk of bias and applicability | Methods |
| 13 | Accuracy measures | Principal measures **and unit of assessment** (per patient or per lesion) |
| 14 | Synthesis | Handling of multiple target-condition definitions, thresholds, readers, indeterminate results, test grouping, differing reference standards |
| D2 | Meta-analysis | Statistical methods |
| 16 | Additional analyses | Methods, and which were pre-specified |
| 17 | Study selection | Counts at each stage with reasons, ideally a flow diagram |
| 18 | Study characteristics | Per study: presentation, prior testing, setting, design, target condition, index test, reference standard, N, funding |
| 19 | Risk of bias and applicability | **Per study** |
| 20 | Individual results | Per analysis: **TP, FP, FN, TN** with estimates and CIs, ideally forest plot or ROC plot |
| 21 | Synthesis results | Accuracy and its variability; summary estimates with CIs |
| 23 | Additional analyses | Sensitivity, subgroup, meta-regression; test failure rates, inconclusive results, adverse events |
| 24 | Summary | Main findings with strength of evidence |
| 25 | Limitations | Of the studies (bias, applicability) and of the review process |
| 26 | Conclusions | Interpretation, research and practice implications, intended clinical role |
| 27 | Funding | Sources and role of funders |

Abstract checklist (score separately): title; objectives (participants, index test, target conditions); eligibility; information sources and search dates; risk-of-bias methods; synthesis methods (A1); included studies (number, type, participants, reference standard); synthesis results (accuracy, variability, summary with CIs); plus interpretation, funding and registration items as in PRISMA (check the official table before scoring).

## Registration wording

From the initial submission date, never from a template:

- "prospectively registered" only if it predates the start of screening;
- "registered retrospectively" if screening or extraction had begun;
- "This review was not registered" if there is no record.

Name the register actually used. Use identical wording in the abstract, Methods, cover letter and any submission form.

## Other Methods-section content

- Cite each method where named: PRISMA 2020, each risk-of-bias tool, the pooling method (e.g. GLMM, Hartung-Knapp), GRADE, and R packages with versions. Never cite from memory: if web search is available, verify each reference (first author, year, journal, PMID/DOI); otherwise mark `[CHECK REFERENCE]`.
- Kaplan-Meier reconstruction: cite Guyot 2012 and name the studies.
- AI use: state which AI tool (and version) was used, for what (e.g. screening suggestions, drafting), and that humans confirmed every decision. Many journals and schools require this.
- Protocol deviations: keep one list with date and reason for each; keep explanations in Methods to about 3 sentences each and put detail in the supplement.
- Interpretation: if I² = 0% but risk of bias (verification or timing items) is high or unclear in every study, say the apparent agreement may reflect a bias shared by all studies and frame the estimate as an upper bound.

## Data availability (item 27)

Name what is shared (extraction form, locked dataset, analysis code, risk-of-bias judgements) and where (repository with DOI, or supplementary file). "Available from the authors on reasonable request" no longer satisfies item 27.

## Supplementary package (8 parts)

| File | Content |
|---|---|
| S1 | Completed PRISMA / PRISMA-DTA (and PRISMA-S) checklist with page references |
| S2 | Registration record (at registration and at submission) with dated amendments |
| S3 | Full search strategy per database: date, exact string, filters, records retrieved |
| S4 | Full-text exclusions with first author, year, title, PMID/DOI and reason |
| S5 | Per-study extraction table with source page and quote for outcome cells |
| S6 | Per-study × per-domain risk-of-bias table with one-line reasons and agreement |
| S7 | Subgroup forest plots labelled pre-specified or exploratory, heterogeneity per stratum, k = 1 strata descriptive only |
| S8 | Sensitivity analyses (leave-one-out, overlap exclusion) and small-study-effect analyses where valid |

Readiness check for each file:

- **De-scaffold:** remove internal working material: tool verdict blocks ("Assessed by …", "READY FOR SUBMISSION"), planning notes, `[Check on execution]` placeholders, expected-yield estimates, version-history notes.
- **Blind:** remove author names and initials where the journal requires blinding.
- **Consistent:** every number matches the main text (PRISMA counts, k and N, search description, risk-of-bias counts).
- **Reproducible code:** run it from a clean copy; it must read the bundled data file and regenerate every pool in the results table. A hard-coded subset (k = 7 in code vs k = 9 in the paper) is a blocker.
- Supplements get their own reference and cross-reference check.

## Tag clean-up (DI-8)

Before submission, search every manuscript, supplement, figure caption, table and code file for:

```text
VERIFY-CSV   TODO   FIXME   XXX   to be regenerated   PH TODO   to-do
```

Zero hits are required. If the student pastes the documents, search them for these strings and list every hit with its location. Tag life cycle: attach → verify → mark → remove at submission.

Also re-sync side documents whenever counts change: cover letter and title page (reference count, word count) must match the final manuscript.

## Internal review before sharing

- Plan dual-rated outputs (risk of bias, GRADE) as figure + per-study table + supplement together.
- Confirm the second rater's availability before circulating a draft.
- Ask a critical reader to check: over-defensive Methods prose, homogeneity that may be bias-driven, and whether estimates should be framed as upper or lower bounds.
- Response-to-reviewers table: reviewer's text, response, where the manuscript changed, and whether a number changed (tag `[VERIFY-CSV]` until checked).

When sharing a draft with supervisors or co-authors: send the manuscript with figures inline and, from version 2 on, a change summary; hold back extras (cover letter, graphical abstract, forms) until the target is fixed; give a clear deadline (about a week); log each reply and whether it triggers the recovery steps below.

## Recovery when a structural error is found

Triggers (any one):

| # | Trigger |
|---|---|
| T1 | Extracted value disagrees with the paper for a cell feeding a pooled or subgroup estimate |
| T2 | An included or excluded study breaks the pre-specified criteria on re-reading |
| T3 | A hand-typed number in the code is wrong |
| T4 | Protocol and delivered analysis disagree (outcome, subgroup, eligibility) |
| T5 | Consensus record and locked dataset disagree on inclusion |

Steps:

1. Audit log: per item, the study, the cell or claim, the source of the error, the proposed fix.
2. Re-verify every flagged cell against the paper (page); tag new values `[VERIFY-CSV]`.
3. Re-run the whole analysis fresh (fixed random seed); do not reuse old partial output.
4. Pull every number in the manuscript from the new output; search the text for old values.
5. Regenerate (not patch) the consensus log, risk-of-bias tables, GRADE table and PRISMA flow.
6. Regenerate all figures and check captions.
7. Change summary:

   | Item | Old version | New version | Reason |
   |---|---|---|---|
   | k | | | |
   | Primary pooled estimate (95% CI) | | | |
   | Heterogeneity (I², τ²) | | | |
   | Studies added | | | |
   | Studies removed | | | |
   | Subgroup changes | | | |

8. If registered and eligibility, population or outcomes changed, file an amendment. Compare against the current registry record field by field. If the criteria are unchanged and only their application was wrong, frame it as an application correction: "The pre-specified inclusion criteria are unchanged. The amended application corrects the eligibility decision for {N} study(ies) after re-review."
9. Re-share with a plain first paragraph: "On re-review of version N, we identified {N} study(ies) whose data did not meet the pre-specified inclusion criteria. These were excluded and the analysis regenerated. A change summary is attached."

Never: hide the error, call the fix "minor" without an audit trail, or mention it only in a cover letter while Methods stay silent. If already submitted, tell the editor immediately with a corrected manuscript. Self-correction is always better than a reviewer finding the error.
