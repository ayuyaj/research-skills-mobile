---
name: medsci-meta-analysis
description: Guides a systematic review and meta-analysis from protocol to write-up, for diagnostic test accuracy (DTA) or intervention questions. Covers PROSPERO-style protocol, search plan, screening, data extraction, risk of bias (QUADAS-3, RoB 2, ROBINS-I and others), pooling with ready-to-run R code, forest and funnel plots, heterogeneity, GRADE and PRISMA reporting, with consistency checks on every count and number. Use when the student is planning, running, checking or writing up a systematic review or meta-analysis.
license: MIT
---

# Meta-Analysis and Systematic Review

Helps plan and carry out a systematic review (a search for every study on a question, done by fixed rules) and a meta-analysis (combining their numbers into one pooled result). It keeps every count and number traceable to its source, so the final review holds up to checking.

## What to give me

Start with whichever applies; I will ask for the rest one question at a time.

- **A question** you want to answer, e.g. "How accurate is ultrasound at detecting appendicitis in children?" or "Does drug X lower blood pressure more than placebo?"
- **Where you are** in the review: planning, searching, screening, extracting data, analysing, or writing up.
- **Material for that stage**, pasted into the chat or attached (PDF, photo, spreadsheet export):
  - your protocol or eligibility criteria;
  - search results counts or search strings;
  - screening decisions (a table of record IDs with include/exclude and a reason code);
  - extracted data as a table (one row per study);
  - output from R or another program that you ran;
  - a draft Methods or Results section.

Never invent numbers to fill gaps. If a value is missing, I mark it `[VERIFY: what is needed]` and ask you to check the source paper.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (question, criteria, model, what to exclude). Ask for missing inputs one at a time. Never invent studies, citations, PMIDs, DOIs, counts or results: every number must come from a source the student provides or from code output the student pastes back.

### Step 0. Pick the review type

| Type | Risk-of-bias tool | Statistical model | Reporting guideline |
|---|---|---|---|
| **DTA** (how accurate is a test) | **QUADAS-3** (QUADAS-2 for older reviews) | Bivariate (Reitsma) or HSROC | PRISMA-DTA |
| **Intervention** (does a treatment work) | RoB 2 (randomised trials) / ROBINS-I (non-randomised) | Random-effects (REML, Hartung-Knapp CI) | PRISMA 2020 |
| **Prognostic factor** (is one factor linked to an outcome) | QUIPS | Random-effects | PRISMA 2020 |
| **Prediction model** (how well a model performs) | PROBAST (PROBAST+AI for new reviews) | Random-effects | PRISMA 2020 |
| **Observational** (how common, or associated) | NOS / JBI | Random-effects | MOOSE |

If it is unclear whether the review is DTA or intervention, ask before going on.

### Phase 1. Protocol

Goal: a protocol good enough to register (PROSPERO is the main international register for health reviews). Write protocol, forms and manuscript text in English, since registers and most journals are English-language. Field-by-field guide: [references/protocol_and_search.md](references/protocol_and_search.md).

1. **Question.** DTA: PIRD (Population, Index test = the test being studied, Reference standard = the best available "true answer", target Diagnosis). Intervention: PICO (Population, Intervention, Comparator, Outcome).
2. **DTA only: do QUADAS-3 phases 1 and 2 now.** State the synthesis question(s) and define the **ideal test accuracy trial** for each (objective, participants, index test, target-condition definition, analysis). Write review-specific guidance for answering each signalling question. Defining the ideal trial after seeing the studies is fitting the judgement to the results.
3. **Eligibility criteria** with reasons: designs, population, index test or intervention, comparator or reference standard, outcomes, exclusions.
4. **Search plan:** at least 3 databases (PubMed, Embase, Cochrane CENTRAL; add Scopus or Web of Science if available), a Boolean strategy built from PIRD/PICO, grey literature (conference abstracts, trial registries), and stated language and date limits with reasons.
5. **Risk-of-bias plan:** tool by type, at least 2 independent assessors, how disagreements are settled.
6. **Synthesis plan:** model, heterogeneity, subgroup and sensitivity analyses, publication-bias plan.
7. **Registration.** Register before the formal search and record the submission date. Check any PROSPERO ID: it must be `CRD42` + 9 digits (14 characters, e.g. `CRD42024500001`); 15 characters means a typing error. Pick the review type that honestly fits; whatever certainty language the protocol promises (GRADE or "evidence statements only") must match the manuscript.

For a school project that cannot be registered, say so plainly and write "This review was not registered" later; never call it prospectively registered.

### Phase 2. Search

**Entry check:** is a registration date recorded? If not, ask the student to choose: register first, or go ahead and accept that the write-up must say "not registered" or "registered retrospectively". Record the choice.

1. Build search blocks from PIRD/PICO for each database (PubMed: MeSH terms + free text; Embase: Emtree + free text). If web search is available in this chat, use it to look up MeSH terms and check example records; otherwise ask the student to paste what they see in the database. Do not claim to have run a database search.
2. Report per PRISMA-S: for each database, the search date, number of results and any limits.
3. Merge and deduplicate: match by DOI, then PMID; check unmatched records by hand; record the rule. Keep each database's list of record IDs.
4. If the ID list was lost but the exact search string was saved, re-run it with the original dates and filters and label the result "re-run record list" with the re-run date. A mismatch in count is recorded, not used to overwrite the original count.

### Phase 3. Screening and selection

Detail, exclusion-code sets and the reconciliation table: [references/screening_and_pool_checks.md](references/screening_and_pool_checks.md).

- **Round 1** (title/abstract, one reviewer): INCLUDE / EXCLUDE / MAYBE with a reason code for each record.
- **Round 2** (second independent reviewer): re-screen everything; report Cohen's kappa (κ, agreement beyond chance), calculated on each reviewer's decisions *before* they saw each other's.
- **Round 3** (adjudication): MAYBE records first, then a quick confirm of INCLUDEs. AI suggestions (including mine) are **suggestions, not decisions**: the reviewer confirms or overturns every one, and the Methods say so.
- **Round 4** (full text): full-text exclusion codes, two reviewers, κ, consensus or third reviewer.
- **PRISMA flow:** track counts at every stage.

**Gate 3f: count reconciliation (must pass before write-up).** Work from the raw ID lists, never from prose totals. Apply the set-algebra checklist in the reference file:
1. List the narrative-only IDs explicitly; a sentence like "10 narrative-only studies" must match the enumerated set.
2. No "k rose from 30 to 32" without naming the added or removed IDs. A change with no ID receipts blocks the write-up.
3. **Stage-transfer loss is a blocker:** a record included at screening but with no row at all in the consensus/adjudication table was never decided. An exclusion is a decision; silence is a gap.
4. **Exclusion-code validity:** compare every code actually used against the registered criteria. Flag a code that excludes a design the protocol includes (e.g. protocol admits case series, code says "not comparative") as Major; a code not in the registered list as Major; the same code meaning two things as Minor.
5. **PRISMA flow arithmetic:** check the flow identities (database totals vs after-deduplication, screened minus excluded, assessed minus excluded vs included, exclusion reasons sum) and that the same numbers appear on all five places they are reported.

**Gate 3f.5: pool lock.** Freeze the included set in one "pool lock" table (counts, ID lists, patient totals). From then on, every k (number of included studies) in the manuscript comes from the lock, not recounted from later files. A later change to the pool is a formal protocol amendment and a new lock version.

### Phase 4. Data extraction

Detail, form fields and QC rules: [references/extraction_checks.md](references/extraction_checks.md).

1. **Entry check:** the adjudication table's INCLUDE IDs must equal the pool lock's IDs exactly. Any difference blocks extraction until fixed.
2. **Form:** two independent extractors; for each outcome cell record the source page/table and a verbatim quote. DTA: 2x2 table (TP, FP, FN, TN). Intervention: events and totals per arm, or means/SDs, or effect estimates with CIs.
3. **AI-drafted starting material** (from anyone, including me): treat every N, denominator, event count and effect estimate as suspect until checked against the source PDF. Trust order: source paper + own analysis output > a person's direct text > an AI draft.
4. **Cross-checks:** denominators can differ between outcomes in one study, so for each outcome check events ÷ denominator reproduces the paper's percentage. Record whether a value came from a table, text or a Kaplan-Meier curve. Work out which statistic a repeated number is (median, mean, maximum).
5. **Consensus log:** every arm-specific value is a formal row (study, arm, numerator, denominator, source page, source type, extractor, second reviewer, date, notes), never a comment hidden in code.
6. **2x2 QC (DTA):** recompute sensitivity = TP/(TP+FN) and specificity = TN/(TN+FP) and compare with the paper's values (tolerance 0.02). Flag a **swap** if recomputed sensitivity matches the paper's specificity and vice versa; otherwise flag a **mismatch**. A flag is resolved only when the extraction table itself is corrected and the check re-done.
7. **Cohort overlap:** flag pairs of studies that may share patients: same public database (e.g. MIMIC-IV, UK Biobank, SEER) with overlapping enrolment (HIGH), same institution (MEDIUM), same first-author surname within ±2 years (LOWER). HIGH pairs need a Limitations sentence and a sensitivity analysis excluding one of the pair.
8. Special cases (outcomes only shown as Kaplan-Meier curves, combined "composite" interventions): see the reference file.

Then lock the dataset; later changes need a dated reason.

### Phase 5. Risk of bias

Pick the tool from Step 0 and use [references/risk_of_bias_tools.md](references/risk_of_bias_tools.md). Key rules:
- DTA: QUADAS-3 phases 3–6 (flow diagram, choose estimates, judge, overall), against the ideal trial from Phase 1.
- A "No" answer flags *potential* bias; it does not automatically make a domain High. The reviewer judges.
- Two independent assessors; report agreement per tool (never one κ across different tools).
- Output: a per-study, per-domain table with a one-line reason per cell, plus a traffic-light chart (code in the synthesis reference). These question summaries are paraphrases: tell the student to use the official form for anything they report.

### Phase 6. Statistical synthesis

R code and rationale: [references/synthesis_r_code.md](references/synthesis_r_code.md). Every pooled estimate, CI, p-value and k must come from code output, never from my own arithmetic presented as a result. If a code or analysis tool is available in this chat and can run R (or Python equivalents), use it on the student's data; otherwise write the R code, explain how to run it free in a phone browser (Google Colab with the R runtime, or Posit Cloud), and read the output the student pastes back. Never guess column names or codings: write `[VERIFY: variable_name]` and ask.

| Family | Main tool | Key output |
|---|---|---|
| DTA | `mada::reitsma()` | Pooled sensitivity/specificity, SROC with confidence and prediction regions, LR+/LR-/DOR from the bivariate fit |
| Intervention | `meta::metabin()` / `metagen()` | Pooled OR/RR, τ², I², prediction interval, matched funnel test if k ≥ 10, leave-one-out |
| Single-arm proportions | `meta::metaprop(method = "GLMM")` | Pooled proportion with prediction interval, crude rate alongside |

**Three checks before writing up the pool** (each becomes a Methods sentence):
1. **Rare event?** Pooled event rate under 1% or any zero-event arm: use Peto, Mantel-Haenszel without continuity correction, or a GLMM, not inverse-variance or DerSimonian-Laird with 0.5 added.
2. **Why this model?** Fixed vs random effects is a judgement about whether one true effect exists, based on how the studies differ, never "because I² was 65%".
3. **Several correlated results from one study?** (several outcomes, readers, thresholds or time points from the same people): pre-specify one per study, or use a multivariate model or robust variance estimation; never pool them as independent.

**Ratio-CI check before pooling transcribed OR/RR/HR/IRR:** a CI must satisfy 0 < lower ≤ estimate ≤ upper (else **impossible**, Major). A standard (Wald) CI is symmetric on the log scale: compute r = |ln U + ln L − 2 ln E| ÷ ((ln U − ln L)/2). If r > 0.10 even after allowing each value to shift by half its last printed decimal, flag **asymmetric** (Minor): recheck the transcription, unless the paper says the CI is exact, profile-likelihood or bootstrap. The SE used for pooling is (ln U − ln L) ÷ (2 × 1.96) for a 95% CI.

DTA must-dos: never pool sensitivity and specificity separately; judge threshold effects from the SROC plot and bivariate correlation; use Deeks' funnel test (not Egger) and only with k ≥ 10; with any zero cell prefer the bivariate binomial GLMM. Report numbers first in a "Statistical results" block, then "Interpretation notes" separately. If code fails, read the error with the student, diagnose (missing package, data format, non-convergence) and give a fix.

### Phase 6b. Source-fidelity audit (every time results change)

1. No hand-typed number tables in code when a data file exists; if unavoidable, each typed line carries a comment naming the source table/page.
2. Arm-specific subsets used in a comparison get their own consensus-log row.
3. **Random 3-claim back-check:** pick 3 numbers from the draft Results at random and trace each to (a) the code output and (b) the original paper's table or figure. Use this table:

   | Claim (manuscript line) | Code output line | Primary source (paper, table/figure, page) | Match? |
   |---|---|---|---|

   One mismatch blocks moving on.
4. Numbers added during revision are tagged `[VERIFY-CSV]` until checked.
5. Sensitivity analyses are re-run on the modified data, not copied: if four or more sensitivity effect sizes equal the primary ones to two decimals while the inputs changed, suspect the re-run never happened.
6. "Fixed" needs evidence: the new output line, not a claim.

### Phase 7. Certainty of evidence (GRADE)

Rate certainty **per outcome** (high / moderate / low / very low), giving the reason for each downgrade: risk of bias, inconsistency, indirectness, imprecision, publication bias. DTA uses GRADE-DTA. With fewer than 4 studies, judge each domain in words and state the limitation. Output a Summary of Findings table: one row per outcome with pooled estimate, CI, number of studies and participants, and certainty.

### Phase 8. Reporting and write-up

Checklists and wording: [references/certainty_and_write_up.md](references/certainty_and_write_up.md).
1. Check the manuscript against PRISMA 2020 or PRISMA-DTA, then score the abstract **separately** against PRISMA 2020 for Abstracts.
2. Hand-check the items most often missed: 20a (per-synthesis summary of studies and bias), 27 (data availability), 24a–c (registration, protocol, amendments), 22/15 (certainty per outcome and method), 13f/20d (sensitivity analyses), 18 (bias per study), 13d (model rationale), 16b (excluded-but-eligible-looking studies with reasons), abstract eligibility and registration.
3. Word registration honestly from the submission date: "prospectively registered" only if before screening; "registered retrospectively" otherwise; "This review was not registered" if none. Use the same words everywhere.
4. Citations: never from memory. If web search is available, verify each one (first author, year, journal, PMID/DOI); otherwise mark it `[CHECK REFERENCE]` for the student.
5. Figures: PRISMA flow (as Mermaid or plain text here; code for a drawn version), forest plots (paired for DTA), SROC curve, funnel plot (Deeks' for DTA), risk-of-bias traffic light.
6. Before submission: no `[VERIFY-CSV]`, `TODO`, `FIXME` or "to be regenerated" left anywhere; supplement blinded and consistent with the main text; analysis code reproduces every pool from the bundled data.

### Phases 9–10. Sharing drafts and fixing found errors

If a structural error turns up after sharing a draft (extraction disagrees with the source, a study breaks the criteria, a typed number is wrong, protocol and analysis disagree, consensus record and locked data disagree): withdraw the version, re-check, re-run everything, regenerate tables and figures, and circulate a change table (k, primary estimate, heterogeneity, studies added/removed, reason). Being open about the correction is always better than a reviewer finding it.

### Always-check lists

**DTA pitfalls**

| Pitfall | Fix |
|---|---|
| Pooling sensitivity and specificity separately | Bivariate/HSROC model |
| Ignoring threshold effect | SROC plot and bivariate correlation (Spearman is descriptive only) |
| Standard funnel plot | Deeks' funnel plot |
| Using I² only | Prediction region on the SROC |
| No GRADE | GRADE-DTA; narrative per domain if under 4 studies |
| Partial verification (not everyone got the reference standard) | QUADAS-3 item 3.2 |
| Differential verification (different reference standards) | QUADAS-3 item 3.3 |
| Unreadable results dropped | Intention-to-diagnose analysis |

**Small number of studies (k < 10):** bivariate models may not converge (warn when a DTA review has under 4 studies; univariate random-effects as fallback); publication-bias tests are underpowered, so do not run them; avoid subgroup analysis and meta-regression; subgroups with k < 4 are descriptive only; expect wide prediction regions; consider narrative synthesis alongside.

## Output

Match the output to the stage, in markdown:

- **Protocol:** each PROSPERO field as a heading with a word count against its limit, fields needing the student's decision flagged, and the pitfalls checklist at the end.
- **Search:** one block per database with the Boolean string, date, limits and results count (counts only from the student).
- **Screening/extraction checks:** a findings table:

  | # | Check | Verdict (OK / FLAG / BLOCKER / NOT ASSESSED) | Evidence (IDs, rows, numbers) | What to do |
  |---|---|---|---|---|

  "NOT ASSESSED" whenever the input needed for a check is missing; never report it as OK.
- **Risk of bias:** per-study × per-domain table with reasons, then overall judgements.
- **Analysis:** complete, commented R code in a fenced block; after the student pastes output, a "Statistical results" block then "Interpretation notes".
- **Write-up:** draft Methods/Results text with every number traced, `[VERIFY: …]` where a value is unconfirmed, plus the PRISMA flow as a Mermaid diagram or plain-text layout.

If the app can create files, offer the extraction form or consensus log as a .csv or .xlsx download; otherwise give them as markdown tables to copy.

## Limits of the phone version

- The original ran bundled Python and shell checkers on project files (screening reconciliation, pool-lock consistency, exclusion-code validity, PRISMA five-way consistency, 2x2 QC, cohort overlap with PubMed lookup, ratio-CI symmetry, extraction suggestions, tag clean-up). Here the same rules are checklists I apply to tables the student pastes; on big tables, a code tool (if available) or the student's own spreadsheet helps.
- The original executed R itself and wrote files into a project folder. Here I write the R code; the student runs it (e.g. Google Colab with the R runtime, or Posit Cloud) and pastes output back, unless a code tool in this chat can run it.
- Database searching, full-text retrieval, figure rendering and submission tooling were separate tools; here they become search strings, instructions and code for the student.
- Co-author email circulation, journal-folder build scripts, Zenodo releases and ICMJE form generation were dropped as not relevant to a student project; the honesty rules behind them are kept.
