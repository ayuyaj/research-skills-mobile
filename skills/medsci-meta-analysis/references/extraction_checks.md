# Data extraction: forms and quality checks

Load in Phase 4. Apply the checks to the extraction table the student pastes (one row per study or per study-arm).

## AI-drafted starting material

If anyone (a teacher, mentor, collaborator, or an earlier AI chat, including me) supplied a study list, 2x2 cells or effect estimates:

- Label it "AI draft, do not use verbatim".
- Treat every per-study N, denominator, event count, OR/CI and author/year as suspect until checked against the source paper. AI drafts often merge different denominators (e.g. treatment-naive vs full cohort vs per arm) into one, or present a single-arm study as a two-arm comparison.
- Record each corrected discrepancy in the consensus log: the draft value word for word, the corrected value, and the page.
- Trust order: **source paper + own analysis output > a person's direct written text > an attached AI draft.** Never promote a draft up that ladder.

## Extraction suggestions (optional)

I can scan a pasted full text for fields and propose candidate values. Rules:

- Every value and quote is copied literally from the text, with its page; I invent nothing.
- A field not found is listed as `not_found`, not left out.
- A value whose unit is ambiguous (92% vs 0.92) is shown as both candidates for the student to choose.
- Each row has status `AI_SUGGESTED` until a human confirms it against the PDF. Only the human-confirmed table goes into the 2x2 QC below.

Suggestion table format:

| study_id | field | candidate value | page | verbatim quote | status |
|---|---|---|---|---|---|

## Extraction form fields

**Identity:** study_id (Surname_Year_seq), PMID, DOI, first author, year, country of the cohort, journal, design (retrospective / prospective / case-control / cross-sectional).

**Cohort source** (to catch overlap): cohort_source (institutional, multi-centre prospective, or a named database such as MIMIC-IV, eICU, UK Biobank, SEER, TriNetX, Optum, MarketScan, KNHIS), primary institution (verbatim), additional institutions, enrolment start and end (YYYY-MM), data-sharing statement, overlap flag from reviewer 1 and from reviewer 2.

**Sample sizes:** total N; training, internal test and external test N (for AI/model studies); N in the DTA pool; N in any prognostic pool; prevalence in the DTA pool = (TP+FN) / N_DTA. Report the DTA subset N separately from the overall N.

**DTA outcome (per contributing cohort):** cohort label, TP, FN, TN, FP, recomputed sensitivity and specificity, **sensitivity and specificity as reported in the paper**, **source page/table**, **verbatim quote**, extractor 1, extractor 2, consensus status (Resolved / Discuss / Conflict). Plus index-test details (technique, threshold, manufacturer, reader experience), reference standard, notes on partial or differential verification and unreadable results, AUC if reported.

**Intervention outcome:** intervention and comparator details; events and totals per arm, or means, SDs and Ns; effect measure (OR, RR, HR, MD, SMD) with CI; analysis population (ITT, per-protocol).

**Prognostic/prediction outcome:** outcome type, verbatim endpoint definition, AUC with 95% CI, validation type (internal / external / cross-validation), calibration reported yes/no, decision-curve analysis yes/no.

**Risk of bias:** per domain judgement with a one-line reason (see the risk-of-bias reference).

**Record:** initial extraction date, consensus date, pre-adjudication agreement per domain.

If the app can create files, offer this as a .csv or .xlsx template; otherwise give it as a markdown table header.

## Cross-verification between extractors (at least two)

0. **Agreement:** report % agreement or κ at title/abstract and full-text stages; if not calculated, the number of discrepancies and how they were resolved.
1. **Denominators:** do the Ns match between extractors? Watch per-patient vs per-lesion units. The denominator can differ between outcomes in one study (e.g. recurrence counted only in treatment-naive lesions, complications in all treated lesions). For each outcome, check events ÷ denominator gives the paper's percentage; if not, read the paper's Methods and flow diagram.
2. **Which statistic is it?** When a value (follow-up, N, a proportion) appears more than once with different numbers, find out whether each is a median, mean, maximum or range limit, and for which population and time point. "During 36 months of follow-up" may be the longest follow-up, not a typical one. Record the location and statistic chosen.
3. **Arithmetic:** back-calculate proportions (e.g. 78/91 = 85.7%) and compare with the text.
4. **Source type:** Kaplan-Meier curve estimates are not raw counts. Record table / text / figure / KM-reconstruction for every value.
5. **Discrepancies:** list them, check the original, reach consensus, otherwise a third reviewer. Log every decision.
6. **Lock** the dataset after resolving; later changes need a dated reason.

## Consensus log (one row per arm-specific value)

| study_id | arm | numerator | denominator | source_page | source_type (text / table / figure / KM-reconstruction) | extractor | second reviewer | date | notes |
|---|---|---|---|---|---|---|---|---|---|

Rules:

- **DI-1:** arm-specific and comparative values live here as rows, never only as comments in analysis code.
- **DI-2:** every 2x2 or comparative value needs a first extraction, an independent second extraction, a source recheck on any mismatch, and a log row.
- **DI-3:** values reconstructed from Kaplan-Meier curves keep the digitised points, the reconstruction output and the settings (tool, axis calibration, date), linked from the log.
- **DI-4:** a denominator change needs a source page/table, a one-sentence reason and a log row. Reject it if any is missing.
- **DI-5:** spot-check whether each study's analysis framework (per-protocol, intention-to-treat, intention-to-diagnose) matches the review's. Re-extract on mismatch.
- Pooled totals and arm-specific values never share a row.

## 2x2 cell QC (DTA)

For each row with TP, FN, TN, FP and the paper's reported sensitivity and specificity (as decimals):

```text
sens_ext = TP / (TP + FN)          spec_ext = TN / (TN + FP)
OK            if |sens_ext − sens_paper| ≤ 0.02 and |spec_ext − spec_paper| ≤ 0.02
FLAG_SWAP     else if |sens_ext − spec_paper| ≤ 0.02 and |spec_ext − sens_paper| ≤ 0.02
FLAG_MISMATCH otherwise (cite the source page to recheck)
PARSE_ERROR   if a cell is missing or not a number
```

Output table:

| study_id | sens_ext | spec_ext | sens_paper | spec_paper | sens_diff | spec_diff | status | swap suspected | message |
|---|---|---|---|---|---|---|---|---|---|

A swap matters most in a subgroup with one study, where it can flip the conclusion. Every FLAG needs a third reviewer before synthesis. A confirmed flag is resolved only when the extraction table row is actually corrected and the QC is re-done showing zero open flags. A correction written only in a note silently re-enters the analysis.

## Cohort overlap check

Pooling assumes the studies have different patients. Cluster the included studies:

| Confidence | Rule | Action |
|---|---|---|
| HIGH | Same public database (MIMIC-IV, MIMIC-III, eICU, MarketScan, Optum, NHANES, KNHANES, KNHIS, UK Biobank, Biobank Japan, TriNetX, All of Us, VA data warehouse, PCORnet, SEER, NSQIP) with overlapping enrolment periods | Limitations sentence + sensitivity analysis excluding one of the pair |
| MEDIUM | Same institution (with overlapping periods if known) | Check author institution and enrolment dates; ask authors if needed |
| LOWER | Same first-author surname within ±2 years | Check for duplicate reporting |
| UNDETERMINED | Not enough metadata | List what is missing |

Two periods overlap unless one ends before the other starts. If web search is available, use it to read the abstract or methods for the data source; otherwise ask the student to paste the paper's data-source sentence.

## Special cases

### Outcomes only reported as Kaplan-Meier curves

1. **Digitise** the curve with a free web tool such as WebPlotDigitizer (works in a browser). Calibrate the axes, check the range matches the labels, set negative y values to 0, and save `time, survival` per arm.
2. A rising curve can be converted (survival = 1 − y) **only** if the paper confirms it is 1 − Kaplan-Meier. A cumulative incidence function under competing risks (Aalen-Johansen, Gray's test, Fine-Gray, "death as a competing risk") is not 1 − KM: do not reconstruct from it. Example: 100 patients, 50 have the competing event first, 10 of the other 50 the target event; CIF = 0.10, but KM censoring competing events gives survival 0.80, not 0.90. Extract the reported CIF at a fixed time, or the subdistribution or cause-specific HR, and pool like with like.
3. **Copy the number-at-risk table** under the plot.
4. **Reconstruct individual data** with the Guyot method (R package IPDfromKM; code in the synthesis reference). Compare the rebuilt curve and any reported HR or median with the paper.
5. **Meta-analysis input:** for two arms, the log HR and its SE from a Cox model on the rebuilt data; for one arm, the KM estimate and SE at a pre-specified time. Never use events ÷ N from rebuilt data (it ignores censoring).
6. **Methods:** cite Guyot et al. 2012 (doi:10.1186/1471-2288-12-9) and name the studies reconstructed.

If there is no curve but the text says e.g. "0% recurrence at 12 months", extract from text with the page and exact quote.

### Composite interventions (several techniques combined)

1. Subgroup-specific KM curve → reconstruct as above.
2. Component-specific table → extract per component.
3. Text-only subgroup report → extract from the text.
4. None available → include as composite and flag it.

Always pre-specify a sensitivity analysis excluding composite-exposure studies, and note the strategy in the form's Notes.

## Lessons from real peer reviews

1. Two extractors + source page + verbatim quote are needed to catch swapped 2x2 cells.
2. Cluster for overlap by database, institution and author.
3. In mixed DTA + prognostic reviews, report the DTA subset N and prevalence separately.
4. Subgroups with k < 4 are descriptive only; post-hoc subgroups need a visible protocol amendment.
5. Outcomes with the same name but different definitions (imaging-detected vs clinically diagnosed; different thresholds) are not pooled together; split by definition.
6. Different risk-of-bias tools across studies → agreement reported per tool, weighted κ for ordered judgements.
7. Prognostic/survival reviews: report censoring handling, competing risks, cut-off derivation optimism, time-horizon alignment, which C-index (Harrell, Uno, IPCW) and calibration, per study.
