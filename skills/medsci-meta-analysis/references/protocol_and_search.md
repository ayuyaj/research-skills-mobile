# Protocol, registration and search

Load in Phase 1 (protocol) and Phase 2 (search).

## Registration timing

PROSPERO states that reviews which have started data extraction at the time of first submission are not eligible, and that a record with an incorrect status or completion date will be marked as retracted. So:

- Submit before the formal search, and in any case before screening. Registering before screening is what allows "prospectively registered" in the manuscript.
- A pilot search before submission is fine. The formal search, screening and extraction are not, and an AI first-pass screen or extraction draft counts as screening or extraction.
- Record the initial submission date (not the later date the record is published).
- If extraction has already begun, the review is not eligible for PROSPERO. Use a register that accepts ongoing reviews (for example OSF Registries), state the real stage, and write "registered retrospectively".
- Students who cannot register: write "This review was not registered". It still satisfies PRISMA item 24a.

**PROSPERO ID check:** pattern `CRD42` followed by exactly 9 digits, 14 characters in total (e.g. `CRD42024500001`). Count the characters of every ID in the draft. A 15-character ID is a typing error that a reviewer will catch against the live record.

**Review type:** choose the least-wrong type the form offers and note any constraint. A descriptive single-arm proportion synthesis is not an "intervention review". Whatever certainty language the protocol commits to (GRADE, or "evidence statements only") must match the manuscript word for word; a guideline-style "we recommend" is not licensed by a descriptive review.

## PROSPERO field guide (with word limits)

| # | Field | Limit | Guidance |
|---|---|---|---|
| 1 | Review title | 50 words | Name the design (systematic review / meta-analysis), condition, intervention or test, population qualifier |
| 2 | Review question | 250 | Structured by PICO/PIRD; primary and secondary objectives. For pooled designs separate pooled-proportion and comparative questions |
| 3 | Condition/domain | 200 | Define it, why it matters, the gap |
| 4 | Keywords | – | Semicolon-separated, include MeSH-equivalent terms |
| 5 | Population | 200 | Included and excluded populations: age, disease status, anatomy |
| 6 | Intervention/exposure | 200 | Every eligible intervention with specifics (technique, device, guidance). Minimum reporting requirement ("must report at least one clinical outcome") |
| 7 | Comparator/control | 200 | If both comparative and single-arm studies are included, say so explicitly |
| 8 | Types of study | 150 | Included and excluded designs listed separately; minimum sample size (e.g. case reports under 5 patients excluded) |
| 9 | Searches | 300 | Databases, date range, language limits; refer to supplementary strategies |
| 10 | Search strategy | 300 | Search blocks with Boolean structure |
| 11 | Data extraction | 300 | Variables by category; unit of analysis (patient vs lesion); cite Kaplan-Meier reconstruction methods if used (Tierney 2007, Guyot 2012) |
| 12 | Risk of bias | 200 | Tool per design; number of assessors; disagreement resolution |
| 13 | Reporting bias | – | See below |
| 14 | Certainty | – | "No" unless GRADE is really planned (it requires a Summary of Findings table) |
| 15 | Primary outcomes | 300 | Precise definition, time points, effect measure (proportion, OR, HR …) |
| 16 | Secondary outcomes | 300 | All secondary and "extracted if reported" outcomes |
| 17 | Data synthesis | 400 | 1) primary analysis: model, estimator, transformation; 2) secondary analysis; 3) heterogeneity: τ² (estimator named), I² and 95% prediction interval, not I² threshold labels (DTA: bivariate variance components and prediction region); 4) publication bias; 5) software with versions |
| 18 | Subgroups | 250 | Numbered pre-specified subgroup and sensitivity analyses; interaction test; leave-one-out if planned |
| 19 | Review stage | – | See stage table |
| 20 | Review status | – | Usually "planned or ongoing" |
| 21 | Team | – | All authors with ORCID and affiliation; one guarantor and named contact |
| 22 | Funding | – | If none: "This review received no specific funding from any agency in the public, commercial, or not-for-profit sectors." Do not claim institutional support that does not exist |
| 23 | Peer review | – | Usually "Not peer reviewed" |
| 24 | Additional info | 250 | "Any important protocol amendments will be documented in the PROSPERO record and clearly reported in the final publication." |
| 25 | MeSH terms | – | Review the auto-generated list and add missing ones |

Search sub-fields: unpublished studies yes/no; main databases (Embase.com and Embase via Ovid are different options); language and date limits; other methods (reference lists, contacting authors, conference proceedings, trial registers, forward citation) ticked **only if actually done**; selection process ("Two reviewers independently …" plus disagreement resolution).

Extraction sub-fields: "independently by at least two people"; author contact yes/no; individual participant data usually no.

Risk-of-bias tool mapping:

| Design | Tool |
|---|---|
| Randomised trial | Cochrane RoB 2 |
| Non-randomised comparative | NOS or ROBINS-I |
| Single-arm / case series | JBI checklist (select "Other") |
| DTA | QUADAS-3 (QUADAS-2 for a legacy review) |
| Prediction model | PROBAST |

Reporting-bias field: for pooled proportions do not promise funnel-asymmetry or Egger/Begg tests (they are invalid for proportions). For comparative reviews with fewer than 10 studies: visual funnel inspection only. Do not promise trim-and-fill or contour-enhanced funnels unless really planned.

Review-stage table on the day of submission:

| Stage | Allowed at registration |
|---|---|
| Pilot work | Started or completed |
| Formal searching | Started or completed |
| Screening | Started or completed, but then the paper must say "registered retrospectively" |
| Data extraction | **Not started** |
| Risk of bias | Not started |
| Data synthesis | Not started |

Enter the actual stage of every step. Extraction later discarded still "started" on the day it started.

### Pitfalls checklist (put at the end of the protocol draft)

- [ ] Symbols such as ≥, <, & display correctly in the preview (not as `&gt;`, `&lt;`, `&amp;`)
- [ ] Each field within its word limit (give a word count per field)
- [ ] Correct database names (Embase.com vs Embase via Ovid)
- [ ] Only methods actually performed are ticked
- [ ] JBI selected as "Other"
- [ ] Certainty/GRADE "No" unless planned with a Summary of Findings table
- [ ] Funding text matches reality
- [ ] Every review stage entered as it stands today; extraction genuinely not started
- [ ] Similar existing records checked and confirmed not similar
- [ ] All authors with correct ORCID and affiliation
- [ ] End date in the future
- [ ] Comparator field covers both comparative and single-arm inclusion if relevant

**Output format for a protocol draft:** one markdown document with every field as a heading, its word count, fields needing the student's decision flagged (e.g. author contact, unpublished search), and the checklist above. If the app can create files, offer it as a .docx.

## Building the search

1. Split the question into concept blocks (PIRD/PICO). Within a block combine synonyms with OR; combine blocks with AND. Avoid restricting by outcome terms in DTA searches (accuracy terms are poorly indexed).
2. PubMed: controlled MeSH terms (`"Appendicitis"[Mesh]`) plus free text in title/abstract (`appendicit*[tiab]`). Embase: Emtree terms (`'appendicitis'/exp`) plus free text (`:ti,ab`). Cochrane CENTRAL: MeSH plus free text.
3. Grey literature: conference abstracts, trial registries (ClinicalTrials.gov, WHO ICTRP), reference lists of included studies.
4. State language and date limits with a reason.
5. If web search is available in this chat, use it to check MeSH headings and synonyms; otherwise ask the student to paste the MeSH entry. Never report a results count the student has not given.

Example layout to fill in:

```text
#1 Population:   "Child"[Mesh] OR child*[tiab] OR paediatric[tiab] OR pediatric[tiab]
#2 Index test:   "Ultrasonography"[Mesh] OR ultrasound[tiab] OR ultrasonograph*[tiab]
#3 Condition:    "Appendicitis"[Mesh] OR appendicit*[tiab]
#4 Final:        #1 AND #2 AND #3
Database: PubMed | Date searched: [student] | Limits: [none / stated] | Results: [student]
```

## Reporting the search (PRISMA-S)

One section per database: date of search, exact final string (copied from the interface), filters used, number of results. Keep each database's exported ID list with the counts.

## Merging and deduplication

Match by DOI first, then PMID. Records left unmatched (no identifier, or different identifiers) are checked by hand; record the rule used. Save raw counts for the PRISMA flow.

If an ID list was not kept but the executed string was archived word for word: re-run it with the original date range and filters (capped at the original search date where possible, naming the date field), label it a "re-run record list" with the re-run date and whether the count matched. Database contents change over time, so a mismatch is recorded as such and never used to overwrite the reported count; a matching count does not prove the same records.
