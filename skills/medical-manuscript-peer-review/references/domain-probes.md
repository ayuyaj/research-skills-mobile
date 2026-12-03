# Domain probes by study type

Apply every module whose trigger fits, on top of the general checklist. Each probe ends with its usual severity. Rules for all modules:

- **Leads vs findings.** A probe hit from a quick scan is a lead until the claim and its support (Methods, flow diagram, tables, figure legends, supplement, ethics statements) are read together. Under-reporting → ask to clarify; a real design flaw → Major.
- **Anchor** every comment to the exact location and the exact bias, not "the study is biased".
- **Severity follows what the flaw does**: a headline or design-level problem is Major (often Major #1, and usually stated to the editor); a stray adjective or missing detail is Minor.
- When a term is unfamiliar to the student, explain it briefly (e.g. AUC: how well a score separates people with and without the condition, 0.5 = chance, 1.0 = perfect; CI: the range of values compatible with the data; calibration: whether predicted risks match observed rates; leakage: test information reaching the model during training).

---

## 2A Systematic review / meta-analysis (P0–P21)

Trigger: article type is systematic review and/or meta-analysis. P21 also for any study where adherence to a reporting checklist is the outcome.

- **P0 Internal consistency first (gate before any fabrication claim).** Reproduce headline pooled statistics, paired study counts (k) and subgroup counts from the extraction table or supplement. If they reproduce, that shows consistency, not genuineness: pivot to table-vs-source fidelity, comparator definition and eligibility, not a fabrication framing. If they do not, ask the authors to explain first (a different analysis set or estimator, e.g. Hodges–Lehmann vs simple median, can explain it). An "AI-sounding" surface is not evidence of fabrication.
- **P1 Value vs source and comparator existence.** For ≥2 headline-driving or outlier studies, check each arm's value against the source paper (for diagnostic cells, watch for sensitivity/specificity swapped). Check the comparator arm actually exists and is defined the same way in each source. Per-study columns: Exists | Correct citation | Eligible | Same comparator | Value matches | Author-derived | Verdict. Under 1 percentage point or author averaging = Minor; wrong dataset/task/comparator = Major; unfindable or wrong citation = integrity concern to verify. Major #1 if a confirmed error drives a headline or subgroup P value.
- **P2 Non-independent cohorts.** Cluster included studies sharing an institution, author and similar years, a public database (MIMIC, eICU, UK Biobank, national claims) or a public benchmark (BraTS etc.). Request a data-provenance column, a Limitations statement and leave-one-dataset-out sensitivity; Major if absent. Map and request; do not assert a study used a dataset from coarse labels alone. When reading a leave-one-out table, say what each deletion removes and what changes.
- **P3 Diagnostic subset N.** Compare the bivariate pool's TP+FP+TN+FN total with the Abstract N; if the diagnostic subset is under half without a stated "subset N = X / Y" → Major.
- **P4 k = 1 subgroups.** A subgroup P value driven by a single-study stratum → Major; reframe as exploratory.
- **P5 Supplement completeness.** Must contain: PRISMA checklist with page numbers; full-text exclusion list with reasons; per-study extraction table; per-study, per-domain risk-of-bias table (QUADAS-2, PROBAST etc.); verbatim search strategy per database. Missing 3 or more → Major.
- **P6 PROSPERO ID.** Standard form "CRD42" + 9 digits (14 characters). Other forms → format anomaly (Major); always ask for a live registration link.
- **P7 Duplicate references** (same PMID or DOI twice) → Major; renumbering needed.
- **P8 AI-use disclosure.** Search the text for terms like ChatGPT, GPT, LLM, generative AI, AI-assisted, Copilot, Claude, Gemini, chatbot. None found while the journal requires a disclosure → Minor to Major.
- **P9 Non-significant result promoted to the Abstract.** Exploratory or non-significant results (a trend, a post-hoc subgroup) framed as findings → flag. Check each "significant" moderator survives the stated multiplicity procedure; ask how two moderators are distributed across studies before treating them as separate findings; check whether the promoted finding depends on a P1 error. "Non-inferior" or "equivalent" without a pre-specified margin → drop or document the protocol margin.
- **P10 Metadata confusion guard.** DOI-suffix digits that look like a wrong article number are cosmetic, not fabrication; do not escalate.
- **P11 Poolability.** Are pooled studies answering the same question on comparable populations, tests and reference standards? Is the quality tool valid for the study class (e.g. a radiomics tool applied to deep learning)? With small k reduced further by overlap, a descriptive synthesis may be the correct form. When present this is unfixable in current form and governs the recommendation.
- **P12 Risk-of-bias table arithmetic.** Each row's awarded items equal its stated total (e.g. stars = "N/9"); the figure and the table agree cell by cell. Mismatch → Major. The text should also say which domains were most often high/unclear risk and what that means for the pooled estimates.
- **P13 Included studies cited.** Every study in the characteristics table appears in the reference list (first author + year match). Ask where applicability descriptors (age, sex) are reported. Minor unless it blocks verification.
- **P14 Small-k enrollment overlap.** Compare enrolment windows of same-centre or same-author studies; recompute effective independent k (e.g. 8 → about 5) and ask whether pooling is still defensible. Major; toward unfixable if pooling itself fails.
- **P15 Mixed denominators.** Per-patient, per-session and per-lesion denominators pooled into one proportion → estimand undefined, Major; ask for unit-coherent pools.
- **P16 "Prospectively registered" chronology.** Compare registration date with search and screening dates in every place the claim appears (Abstract, Methods, cover letter). A choice called pre-specified needs a dated record from before results could inform it. Minor to Major depending on how much the claim matters.
- **P17 Boundary-degenerate proportions.** If ≥ k−1 studies sit at 0% or 100%, the pooled estimate and I² may show false precision; ask for each study's events and denominator, or a descriptive tally. For k = 1 report the study's own estimate; for k = 2 ask for both studies' data and the model.
- **P18 Apparent estimates in a "validation" pool.** A validation pool must contain only held-out, external or cross-validated estimates; studies' overall (apparent) estimates substituted where validation was unavailable → Major #1 if the headline rests on it.
- **P19 Reviewer-side cell audit.** Sample a few open-access included studies; check metric type (accuracy or another task's AUC tabulated as the target AUC), that each study meets the review's own eligibility, that tabled CIs appear in the source, and mislabels (5-fold CV as train/validation; scans counted as patients). Severity scales with the sampled error rate; a missing per-study 2×2 table is itself a PRISMA-DTA Major. Full re-extraction is not the reviewer's job.
- **P20 Diagnostic pooling model.** Default is a bivariate random-effects (or HSROC) model with a summary ROC curve; separate univariate pools ignore the sensitivity–specificity trade-off. Judge threshold effects from the thresholds used and the SROC pattern, not a single test. Check how studies with several thresholds or readers were handled. Ask for rationale first; Major if the choice could change conclusions.
- **P21 Reporting-adherence studies.** (a) Item-level agreement: κ misleads when prevalence is extreme; ask for agreement counts on key items. (b) Denominators: codes, eligible cells (not applicable vs not reported), numerator and denominator, pooled cells vs averaged study proportions. (c) How many studies were double-scored, how chosen, independently before consensus? (d) Planned analyses missing compared with the protocol. (a)–(c) Major when a headline figure cannot be reproduced; (d) Minor unless pre-specified or conclusion-bearing.
- **Own-draft overclaim sweep**: narrow your own claims to what you checked ("the sampled references exist" rather than "the references are real").

## 2B Survival / prognostic model (S1–S9, T1–T4)

Trigger: time-to-event outcomes (overall, disease-free, recurrence-free survival etc.) or prognostic model development (Cox, DeepSurv, random survival forest, nomograms, risk cut-offs). Not for pure diagnostic accuracy or cross-sectional risk models.

- **S1 Conditioning and time origin.** Is a "preoperative/screening/triage" model trained only on treated patients, or using post-decision inputs (margin status, adjuvant therapy, transplant)? Is the clock started at the right origin, with immortal time (a period when the event cannot happen, wrongly credited to one group) and delayed entry handled? An admission that a time-origin or selection issue was "not formally assessed" is itself Major.
- **S2 Censoring** (patients whose event was not observed by the end). Is censoring handling in the loss function stated? Unstated → Major (reproducibility). For screening/surveillance, is the endpoint onset or detection, and did visit schedules differ by risk group? Structural zeros (never-smoker pack-years = 0) treated as zeros, not dropped.
- **S3 Competing risks.** With several event types (local recurrence, metastasis, death), are cause-specific or Fine–Gray models used? Treating them as independent censoring → Major (1 − Kaplan–Meier overestimates cumulative incidence).
- **S4 Cut-off optimism.** Cut-offs from maximally selected log-rank, Youden's J or similar on the same data used for tuning, without correction (bootstrap optimism, Hothorn–Lausen) or sensitivity to cut-off choice → Major.
- **S5 Comparator horizon.** An external nomogram built for 5- or 10-year outcomes compared over shorter follow-up may look worse for that reason alone; ask for time-dependent analyses. Was the comparator applied as published, recalibrated or refit? Unclear → Major (a refit model is a "clinicopathologic comparator", not "the guideline model").
- **S6 C-index variant and follow-up.** Harrell's vs Uno's C vs time-dependent AUC; report time-dependent AUC at a clinical horizon and reverse Kaplan–Meier median follow-up per cohort and outcome.
- **S7 Calibration.** Calibration plot (intercept, slope) in all cohorts, Brier score, decision curves at relevant thresholds. Discrimination alone is insufficient for a model guiding treatment or surveillance. Results with no internal-validation word nearby (optimism, bootstrap, cross-validation, held-out, external) are presumably apparent (in-sample).
- **S8 Estimand provenance.** The survival estimand is stated and consistent across Abstract, Methods, Results; horizon and primary model fixed in advance; derived statistics (E-values etc.) trace to the declared primary. Post-hoc re-designation → Major; report pre-specified and revised versions equally.
- **S9 Panel/multistate variance.** Many transitions from fewer people (e.g. 470,000 transitions from 30,000 people) need person-clustered or person-bootstrap CIs; naive CIs → Major (precision overstated).
- **T1 Data/model flow.** Training, tuning, internal test and external validation kept separate, same unit throughout, no leakage path. Development-only presented as externally validated → Major.
- **T2 Discrimination and calibration** with CIs; decision curves when the model drives an action. AUC-only for a decision-driving model → Major.
- **T3 Subgroup performance** (age, sex, site, scanner) → Minor to Major depending on the deployment claim.
- **T4 Model availability and intended use**: full coefficients/baseline hazard or code/weights; intended use with oversight; no "deployment-ready" from one internal test set → Major if missing.

## 2C Radiomics / feature reproducibility (R1–R4)

Trigger: radiomic feature reliability mapping, acquisition/reconstruction parameter sweeps, or claims that reliability/harmonization filtering (ICC thresholds, ComBat) improves a clinical task or transports across scanners. Not for a single fixed-protocol model, end-to-end deep learning, or a plain replication.

- **R1 Design-grid circularity.** Predicting an outcome (e.g. reliability) from the very parameters varied to build the dataset guarantees high in-domain performance. Do not endorse it; the substantive finding is cross-domain transport. Major.
- **R2 Proxy-target gap.** Stable features are not necessarily biologically informative. Is a post-filter gain real signal, or just removing a degraded baseline? Untested link → Major.
- **R3 Transport failure framed as success.** Negative R² on a target domain means worse than predicting the mean; low overlap of selected features or calibration slope below 1 is failure. Framing it as generalization is a design-level finding, not a reporting fix.
- **R4 Multiplicity.** Models × thresholds × cohorts with a few P < 0.05: name the expected false positives (e.g. 15 tests ≈ 1 by chance). Small external cohorts (≤ about 30): do bootstrap ΔAUC intervals cross zero?

## 2D Narrative review (RV1–RV9)

Trigger: review, narrative review, primer, state-of-the-art or educational review. Not for systematic reviews with pooling (2A), original research, case reports or commentaries. Key inversion: for reviews, suggesting missing topics and literature is an expected part of the reviewer's role (but never new studies).

- **RV1 Novelty and value-add.** Against 2–3 recent reviews on the topic, does it say what it adds? Not positioned in a saturated topic → Major. Judge contribution only; scope fit is the editor's call.
- **RV2 Scope and aims** (SANRA items 1–2): importance and explicit inclusion/exclusion boundaries.
- **RV3 Evidence-gathering transparency** (SANRA item 3): suggest one paragraph on how literature was found. A suggestion, never a reject criterion; do not demand PRISMA.
- **RV4 Technical and medical accuracy**: itemize errors with locations.
- **RV5 Taxonomy coherence**: categories mutually exclusive and exhaustive, mapped to established taxonomies; integrative synthesis rather than a list.
- **RV6 Balance, currency, citation accuracy** (SANRA 4–5): conflicting evidence handled fairly; spot-check citations. Single-anchor overload: a load-bearing claim resting on one study called "landmark" in the Abstract but "thin evidence" in the body → Major; align both to "an early signal".
- **RV7 Load-bearing figures/tables**: comparison tables, a landscape figure, a worked clinical example, or decorative?
- **RV8 Gap-filling**: propose missing topics/frameworks as "consider adding X because it directly supports Y", never "must cite"; about ≤1 new reference per page; label preprints as preprints and verify their status. Also check whether the weakest, most-deferred axes coincide with the authors' own forthcoming work (intellectual conflict of interest), raised neutrally.
- **RV9 Bibliometric circularity.** A curated (not searched) review claiming field-level patterns ("the field has neglected Y") is measuring its own selection. Fatal candidate when that gradient is the main contribution. Two fixes: down-scope ("within the literature surveyed here", removed at every claim site) or measure (documented search, time window, counts per axis).

**SANRA** (Scale for the Assessment of Narrative Review Articles; Baethge et al., Research Integrity and Peer Review 2019) is an appraisal aid, not a reporting guideline. Six items scored 0–2: importance, aims, literature search description, referencing, scientific reasoning, presentation of relevant endpoint data. Novelty (RV1) and load-bearing figures (RV7) are editorial value axes, not SANRA items. For AI/LLM-in-radiology reviews, candidate additions include peer-reviewed reporting frameworks (TRIPOD-LLM, MI-CLAIM-GEN, STARD-AI, CLAIM 2024), hallucination taxonomies (intrinsic vs extrinsic; faithfulness vs factuality), retrieval-augmented generation failure modes, uncertainty calibration, report-level metrics (RadGraph, CheXbert-F1) and regulatory context; verify each before suggesting and only if not already covered.

## 2E Observational studies with an adjusted exposure–outcome claim (O1–O18)

Trigger: cohort, case-control, cross-sectional or registry studies whose main claim is an adjusted association. Not for RCTs, purely descriptive reports, or diagnostic accuracy studies.

- **O1 Measured-but-unadjusted confounders.** A covariate imbalanced by exposure in Table 1 (P < 0.05 or standardized difference > 0.1), plausibly causing the outcome, but not adjusted → Major; ask for an extended-adjustment sensitivity model. Exemption: components of a guideline-defined exposure (e.g. metabolic syndrome criteria) are not confounders to "fix".
- **O2 Adjustment-set provenance.** Chosen by causal reasoning (a DAG: a diagram of assumed causes) or by "Table 1 P < 0.05"/stepwise? No rationale per variable → Major.
- **O3 Selection/collider bias.** Self-selected samples (screening attendees, survivors), index-event bias, immortal-time bias, prevalent-user bias. Unaddressed → Major. Name the mechanism correctly: a reference group contaminated with competing causes is not collider bias.
- **O4 Exposure measurement.** An unvalidated binary flag (single reader's call, ICD code, self-report) with no reliability estimate → Major or a prominent limitation. Non-differential misclassification biases toward the null (an underpowered null is not reassurance).
- **O5 Missing data.** Mechanism stated and justified, missingness per variable reported; dose covariates with structural zeros (never-smoker = 0 pack-years) not dropped as missing, which collapses n in the unexposed group. Multiple imputation details reported. Undisclosed complete-case collapse → Major.
- **O6 E-value** (how strong an unmeasured confounder would have to be to explain the result) for the primary estimate and its CI bound; one computed on a supporting estimate is a provenance error. Non-null actionable claim with no residual-confounding quantification → Major.
- **O7 Over-adjustment.** Adjusting for a mediator or a consequence of the outcome (e.g. uric acid in a kidney-function outcome model) biases the estimate → Major; ask for a DAG and a model dropping the suspect covariate.
- **O8 Analysis unit.** Records vs people: repeat attendees make observations non-independent. Ask for a one-record-per-person sensitivity analysis or cluster-robust/mixed models; undisclosed → Major.
- **O9 Outcome construct validity** (report- or registry-derived): (a) composite homogeneity; (b) single unblinded read vs adjudicated with κ/ICC; (c) code meanings traced to a written data dictionary, not memory; (d) misclassification direction stated (non-differential bounds a negative conclusion). → Major when load-bearing.
- **O10 Overlapping-subset gradients.** A trend across nested cohorts is descriptive; "attenuated significantly" needs a formal difference/interaction test → Major if claimed. A P value comparing a subset with the parent cohort containing it is invalid.
- **O11 Complex surveys** (NHANES, KNHANES, BRFSS). Weights plus strata and clusters applied; correct weight type, divided by the number of pooled cycles; subgroups as domain analyses, not deleted rows; weighted vs unweighted N reported honestly. Ignored design → Major.
- **O12 Data-mined thresholds.** "Inflection point" from a recursive breakpoint search, with no pre-specified non-linearity test, no breakpoint CI, used as a clinical cut-off → Major.
- **O13 Cross-sectional mediation.** One time point cannot establish X → M → Y order; bootstrapped indirect effects do not fix identification; proportion mediated unstable when the total effect is small. Causal-chain framing without caveat or sensitivity analysis → Major.
- **O14 Interaction scale.** Synergy claims need additive measures (RERI, AP, synergy index with CIs); joint-category odds ratios and "stronger in stratum A" are not interaction tests → Major for synergy claims.
- **O15 Selection on availability.** Cohort defined by having an optional sequence or procedure (biopsy-only, surgery-only) → spectrum/verification bias; ask for consecutive enrolment or a subset-vs-source comparison. Major when it drives the estimate.
- **O16 Serial imaging growth endpoints.** In multi-lesion patients, state which lesion is tracked and how many had more than one; solitary-lesion sensitivity analysis; sensitivity to growth definition; category-crossing endpoints depend on starting position; thresholds near measurement variability. Missing tracking rule → Major.
- **O17 Many-exposure scans** (exposome, metabolome-wide). Correction method and true number of tests reported; independent replication; correlated exposures handled; full results available (not just hits); effect sizes alongside P values. Uncorrected or unreplicated top hits behind an actionable claim → Major.
- **O18 Pseudoreplication in agreement studies.** Tests on pooled reader-pair distances inflate n (e.g. 448 pairs from 112 aneurysms); ask for per-subject analysis or mixed models. Major when headline rests on it.

## 2G AI/ML overclaiming (AO0–AO7) and decision impact (DI1–DI5)

Trigger: an AI/ML primary study (diagnostic, prognostic, triage, detection) with a clinical claim in Title/Abstract/Conclusion.

- **AO0 Gate.** Find the load-bearing claims (Title, Abstract, Conclusion) and the exact evidence each cites (dataset, comparison, metric with uncertainty). Escalate only when a headline claim outruns its evidence; if hedged appropriately, record "claim matched to evidence". If saliency/Grad-CAM maps are offered as evidence, also apply MD9.
- **AO1 Generalizability from limited external validation** (one site, one vendor, narrow demographics, or none). Also the negative direction: "AI falls short" reaches only the model, version and configuration tested. Soften to the evidence. Major if headline, Minor if a single qualifier.
- **AO2 Superiority language** ("outperforms", "can replace") without the difference and its CI, with a CI including no difference, or beyond the comparison made. Ask for the paired difference with CI and test. Do not suggest "comparable" instead: no detected difference is not equivalence without a pre-specified margin.
- **AO3 Comparison-frame mismatch.** Model and clinicians must do the same task on the same inputs, time and decision point (not a curated single view vs full study, or a literature reader value). Major when it underpins a headline.
- **AO4 Deployment claims from retrospective evidence** ("ready for deployment", "will reduce workload", a proposed threshold) without prospective data, calibration or decision curves → Major; reframe to "supports prospective evaluation".
- **AO5 Optimistic metrics.** (a) Best fold instead of cross-fold mean ± SD; (b) unstated or test-tuned threshold; (c) accuracy or PPV/NPV on an artificially balanced set (ask for class distribution, AUROC and AUPRC with CIs, sensitivity at threshold, PPV/NPV at real prevalence); (d) code that does not match the described method (verify before asserting). Major if the headline rests on it.
- **AO6 Arm-defining task vs real workflow.** (a) A handicapped arm (AI read blind while real use provides clinical context); (b) success-conditioned selection (only cases where the model produced output). Design-level, beyond an ordinary Major; fix needs a redesigned arm and an unconditioned analysis set.
- **AO7 Unbenchmarked "within inter-expert variability".** The comparator quantity must be computed and reported; otherwise compute it or drop the framing. Major if headline.
- **DI1** Live/prospective (silent trial, shadow deployment) evidence vs retrospective accuracy. **DI2** Intended use (condition, decision, users, setting) stated and the claim kept within early-stage limits. **DI3** Thresholds justified with calibration and net benefit. **DI4** Real-use data: adherence, override rates, usability, learning curve. **DI5** Pre-defined error capture, safety profile, subgroup safety. Each missing behind a deployment claim → Major.

## 2H Randomised controlled trials (RC0–RC7, A1–A5)

Trigger: an RCT claiming an intervention causes an outcome difference.

- **RC0 Registration gate.** Find the registry ID and pre-specified primary outcome and time point; none → Major. Registered vs reported primary switched without a dated, justified amendment → Major (selective outcome reporting).
- **RC1 Sequence generation and allocation concealment** (two separate items: how the random list was made, and how the next assignment was hidden). Inadequate concealment → Major (or clarify).
- **RC2 Blinding**: who was blinded; for subjective outcomes, assessor blinding is critical; watch for functional unblinding (obvious side effects); ask for a blinding check.
- **RC3 Intention-to-treat** primary (all randomised, as randomised). Per-protocol primary → Major. Principled missing-data handling (mixed models, multiple imputation) rather than last-observation-carried-forward; high or differential dropout without this → Major.
- **RC4 Multiplicity**: one primary; secondaries and subgroups corrected; unplanned subgroup claims driving conclusions → Major, else label exploratory.
- **RC5 No baseline significance tests** (randomisation makes them meaningless; flag as Minor). A notable chance imbalance on a prognostic factor → ask for a pre-specified adjusted sensitivity analysis.
- **RC6 Early stopping** for benefit overestimates effects; needs pre-specified rules; unplanned looks → Major.
- **RC7 Power and estimand**: a priori sample size, or explicit pilot framing; definitive efficacy claims from an underpowered trial → Major; estimand (population, contrast, intercurrent events) clear.
- **AI trials (CONSORT-AI/SPIRIT-AI)**: **A1** algorithm version stated and locked → Major if not; **A2** input-data eligibility separate from patient eligibility, poor-input handling; **A3** human–AI interaction and how output fed the decision; **A4** performance-error analysis or plan; **A5** integration and code/intervention accessibility.

## 2I Diagnostic accuracy and reader studies (D1–D15)

Trigger: an index test against a reference standard, including multi-reader multi-case (MRMC) studies. For diagnostic meta-analyses use 2A.

- **D1 Reference standard.** Appropriate, applied to all (partial verification: only test-positives verified; differential verification: different standards by result; incorporation bias: index test part of the reference), read blind to the index, short interval. Otherwise → Major.
- **D2 Spectrum and sampling.** Single-gate consecutive series vs two-gate case-control (cases vs healthy controls inflates accuracy; Major for clinical-accuracy headlines). Threshold pre-specified? Subset vs parent cohort P values are invalid (nested). Sensitivity/specificity denominators equal reference-positive/negative counts. Validation samples stratified on the index result need reweighting. Outcome-selected subsets change prevalence; ask what population a PPV describes. Reconcile sampling strata with outcome categories.
- **D3 Blinding** of index and reference reads; thresholds (AI scores, ADC, SUV) pre-specified or data-derived "optimal" cut-offs (optimistic). A threshold-development study labelling its cut-off exploratory is fine.
- **D4 Indeterminate results**: excluded or counted? Ask for intention-to-diagnose analysis; undisclosed exclusion → Major.
- **D5 MRMC design**: fully crossed or nested; randomized reading order and washout between modalities (else memory bias → Major); readers representative of the intended population (2–3 experts cannot support "AI matches radiologists").
- **D6 MRMC analysis**: reader and case variance modelled (Obuchowski–Rockette, Dorfman–Berbaum–Metz); per-reader results; per-patient vs per-lesion; non-inferiority needs a pre-specified margin. Not significant is not equivalent. Ignoring reader variance or clustering → Major.
- **D7 Index test as enrollment criterion** (e.g. "included if score ≥ T" in a study validating that score) → circular, design-level beyond an ordinary Major.
- **D8 Flow vs Methods**: exclusions in the flow diagram match the prose; imaging safety and artifact exclusions listed; Results report what Methods promised (pre-specified primary metric first with CI and denominators; planned vs achieved N). Undisclosed outcome-dependent switch → Major.
- **D9 Confidence-weighted reader scores**: report the unweighted binary-call AUC alongside, and check the encoding is strictly monotonic. Major if missing for a headline.
- **D10 "No stratum met threshold X"** contradicted by a table row that does → Major; report qualifying strata as hypothesis-generating.
- **D11 Mixed normalisations** in one comparison column (different error definitions) → common-scale recomputation or a footnote.
- **D12 Standalone vs assisted arm.** Adoption claims need an AI-assisted arm; decompose assisted results by AI-correct vs AI-incorrect cases (automation bias: readers following wrong AI output); state the assistance paradigm (concurrent, second reader, triage) and what readers saw. Missing → Major.
- **D13 Role of the test** (replacement, triage, add-on): rule-out claims rest on sensitivity/NPV, rule-in on specificity/PPV at a realistic prevalence; replacement needs comparison with the existing pathway. Major only when the headline role claim is unsupported.
- **D14 Group differences are not diagnostic performance.** A significant mean difference does not classify individuals; ask for AUC with CI and accuracy at a stated threshold, or narrow the claim. Within-patient change claims need repeatability evidence.
- **D15 One metric chosen from many** (percentiles × sequences × readers): which was primary, all candidates reported, multiplicity handled (20 tests at 0.05 → about 64% chance of ≥1 false positive). Undisclosed post-hoc selection → Major.

## 2J Case reports and case series (CR1–CR9)

- **CR1 Teaching value**: why publishable (rare, diagnostic trap, complication, unexpected response)? "Rare" without a search boundary or lesson → Major.
- **CR2 Consent and de-identification**: written consent or stated waiver; images and details (dates, faces, initials, scan metadata) removed. Missing → Major even if the text says "de-identified".
- **CR3 Causal attribution**: n = 1 suggests, it cannot establish efficacy, risk or mechanism. Reframe "caused/proved/effective" to "temporally associated with / consistent with".
- **CR4 Similar cases**: compare with nearest prior cases (a table if 5 or more); "first case" needs a documented search.
- **CR5 CARE completeness**: patient information → findings → timeline → diagnostic assessment → intervention → follow-up and outcome; missing timeline or follow-up → fixable Major.
- **CR6 Teaching point**: narrow lesson, not a practice change; check Abstract and final paragraph together.
- **CR7 Adverse reactions**: a named causality instrument (Naranjo, WHO-UMC) with score; dechallenge and latency; rechallenge reported or withheld; alternatives excluded; a denominator rather than implied incidence. Mechanism-only attribution → Major.
- **CR8 Case series**: cohort-style methods, an all-cases table, selection and screened pool size; no rates or effectiveness from a referral series → Major if missing.
- **CR9 Imaging-led cases**: technique → findings → impression per modality with reproducible acquisition details; structured categories (BI-RADS, LI-RADS…) with meaning; quantitative values with method and honest thresholds; discordance resolved; DICOM-level de-identification; real figure alt text; device/vendor relationships disclosed.

## 2K Image synthesis / cross-modality generation (IS1–IS4)

Trigger: a generative model makes one modality from another (MRI→PET, MRI→CT, non-contrast→contrast, low-dose→full-dose) and claims functional/molecular information or a substitute for the real target.

- **IS1 Information ceiling.** The synthetic image is a fixed function of the source, so for the same reader "source + synthetic" cannot hold new patient information; a gain is presentation, not information, unless a direct source→label baseline shows otherwise. Major if read as new diagnostic information.
- **IS2 Target-derived preprocessing.** Masks, slice selection, normalization or registration derived from the target modality or the label → circular. An undescribed slice-selection strategy is itself a Major candidate. Usually unfixable in current form.
- **IS3 Global vs lesion-level agreement.** Whole-organ agreement (SUVR, PSNR, SSIM) does not show lesion-level fidelity; ask for tumour-level agreement.
- **IS4 Proxy-signal plausibility.** Name what each modality physically measures; image similarity is not recovered biology. Temper "metabolic information" claims. Usually unfixable in current form.

## 2L Fairness / subgroup performance (EQ0–EQ6)

- **EQ0 Gate**: apply only when a cross-population claim is made or subgroup analyses are presented as fairness. A study scoped to one population needs scope coherence instead.
- **EQ1 Disaggregated metrics** with CIs for pre-specified subgroups (age, sex, site, scanner, protected attributes where appropriate). Pooled-only behind a "works across patients" claim → Major; no CIs → Minor.
- **EQ2 AUC parity is not error-rate parity**: one threshold across groups with different prevalence gives different error trade-offs. Ask for the harm-driving metric (subgroup false-negative rate, PPV at threshold). → Major.
- **EQ3 Named fairness criterion** (equalized odds, calibration within groups; these can conflict) and a gap with CI, ideally pre-specified. Eyeballed parity → Major.
- **EQ4 Development cohort composition** vs deployment population; a covariate is not a validated stratum. Unrepresented subgroup in a deployment claim → Major; composition unreported → Minor.
- **EQ5 Underpowered nulls**: "no disparity" from few events is "could not detect"; descriptive only. → Major if claimed as fairness.
- **EQ6 Scope and reporting**: conclusions limited to evaluated populations; a fairness limitation is not an endorsement. Overreaching equity language → Major.

## 2M Mendelian randomization (MR1–MR8)

(Uses inherited genetic variants as natural "instruments" for an exposure.)
- **MR1** Exposure well-defined, modifiable, heritable; the estimate is a lifelong genetic-proxy effect, not a drug started in adulthood; triangulated with prior evidence. → Major if not.
- **MR2** Three instrument assumptions evidenced: relevance (F-statistic well above 10), independence from confounders, exclusion restriction (no horizontal pleiotropy); instruments not selected and weighted in the same sample (winner's curse). → Major if missing.
- **MR3** Selection threshold (P < 5 × 10⁻⁸), LD clumping, palindromic SNPs and allele harmonization handled; correlated cis variants need correlation-aware methods. → Major.
- **MR4** Pleiotropy-robust suite (MR-Egger, weighted median, weighted mode, MR-PRESSO) concordant; heterogeneity (Cochran's Q). IVW only → Major.
- **MR5** Direction: Steiger filtering or bidirectional MR where reverse causation is plausible → Major if absent.
- **MR6** Sample overlap between exposure and outcome GWAS reported; ancestry matched. → Major if undisclosed.
- **MR7** Non-linear MR shapes (residual or doubly-ranked methods) can be artefacts; need negative/positive controls and extreme-stratum sensitivity → Major.
- **MR8** Conclusions scaled to MR; drug-target MR with colocalization and positive controls; STROBE-MR reporting.

## 2N Polygenic risk scores (PG1–PG8)

- **PG1** Ancestry of the discovery GWAS stated; performance reported per target ancestry; claims beyond validated ancestries → Major (also an equity harm).
- **PG2** Discovery and target samples independent; tuning and evaluation in different data → Major if not.
- **PG3** Reproducible construction (variants, weights, PGS Catalog ID); effect per SD with CI; quantile groups with reference; absolute risk.
- **PG4** Incremental value over the guideline clinical model (ΔC with CI, reclassification, net benefit), not PRS-alone AUC → Major.
- **PG5** Incident (future) prediction vs prevalent case-control association → Major if a prediction claim rests on prevalent data.
- **PG6** Screening claims need detection rate at a fixed false-positive rate, likelihood ratios, numbers needed to screen → Major.
- **PG7** Calibration and absolute risk in the target population → Major for absolute-risk claims.
- **PG8** PGS-RS/TRIPOD reporting; a risk gradient is not clinical actionability.

## 2O Network meta-analysis (NM1–NM8)

- **NM1 Transitivity** (effect modifiers similar across comparisons) assessed → Major if not and indirect evidence drives conclusions.
- **NM2 Consistency** of direct vs indirect estimates, globally and locally; a star-shaped network cannot be checked and must say so → Major.
- **NM3 Network plot and connectivity**: headline comparisons resting on one small trial → Major or prominent limitation.
- **NM4 Rankings** (SUCRA, P-scores) are not significance tests; "best treatment" must come with effect sizes, CIs and certainty → Major.
- **NM5 Heterogeneity** reported and explored.
- **NM6 Certainty per estimate** (CINeMA/GRADE-NMA); low-certainty estimates cannot support definitive claims → Major.
- **NM7 Small-study bias** with comparison-adjusted funnel plots; under 10 studies → "not assessable".
- **NM8** Component NMA additivity stated; reference and estimand clear.

## 2P Health economic evaluation (HE1–HE8)

- **HE1** Decision question, all relevant comparators (true standard of care), perspective stated and consistent with costs counted → Major if not.
- **HE2** Time horizon long enough (often lifetime); costs and outcomes both discounted at a stated rate with sensitivity → Major.
- **HE3** Effectiveness source appropriate with uncertainty carried; QALYs from a named instrument and value set → Major.
- **HE4** Quantities and unit costs separate; currency and price year stated → Major.
- **HE5** Model structure justified, assumptions and extrapolation declared and tested, model validated → Major.
- **HE6** Probabilistic sensitivity analysis with justified distributions, cost-effectiveness plane and acceptability curve, not only a point ICER → Major.
- **HE7** Incremental costs and effects reported separately; dominance handled; ICER read against a stated willingness-to-pay threshold and the uncertainty → Major.
- **HE8** Equity and transferability discussed; funder role and conflicts disclosed (extra scrutiny for threshold-hugging industry results); CHEERS 2022.

## 2Q Routinely collected data (RD1–RD8)

- **RD1** Database named, type, coverage and window; can it actually observe the exposure and outcome? → Major if not.
- **RD2** Full code lists (ICD, ATC, lab thresholds) for population, exposure, outcome, confounders; validation cited or lack acknowledged → Major.
- **RD3** Linkage method and quality; non-linked people characterised → Major.
- **RD4** Flow from source to analytic cohort including data-quality filters with N at each step; analysis unit explicit → Major.
- **RD5** Coding misclassification acknowledged and quantified or tested with alternative definitions.
- **RD6** Informative missingness ("no record of X" is not "X absent") → Major if naive.
- **RD7** Unmeasured confounding addressed; immortal-time, prevalent-user and reverse-causation bias handled by design (new-user, active comparator) → Major.
- **RD8** Coding or eligibility changes over time (ICD-9→10) acknowledged; protocol, code lists and analysis code availability.

## 2R Surveys and questionnaires (SV1–SV8)

- **SV1** Target population and sampling frame, coverage, representativeness → Major if generalized without it ("among respondents" instead).
- **SV2** Probability vs non-probability sampling; sample-size or precision justification.
- **SV3** Response rate with a defined denominator; non-response bias assessed → Major for population claims.
- **SV4** Validated instrument or piloted new one; validity and reliability (Cronbach's α, ω) for scales → Major if the headline uses an unvalidated instrument.
- **SV5** Mode and coverage; for web surveys the CHERRIES items (open/closed, denominator, incentives, duplicate control).
- **SV6** Instrument available; no leading or double-barrelled items; sensible "don't know" options; Likert items treated appropriately.
- **SV7** Weighting where samples are skewed; consistent per-item denominators; missingness → Major if population values come from skewed unweighted data.
- **SV8** Conclusions match the sampled population; social-desirability bias; ethics; CROSS reporting.

## 2S Scoping reviews (SC1–SC8)

- **SC1** Genuinely a mapping question framed as Population–Concept–Context, not an effectiveness question avoiding appraisal → Major.
- **SC2** A priori protocol (OSF or similar; PROSPERO does not register scoping reviews).
- **SC3** Eligibility by concept and source type, with rationale.
- **SC4** Reproducible search, multiple databases and grey literature for a "map the field" claim.
- **SC5** Two-stage selection and a calibrated charting process ("charting", not "extraction").
- **SC6** Critical appraisal is optional: do not demand risk of bias; but no GRADE-style certainty claims without appraisal.
- **SC7** Synthesis is mapping, not pooled effect estimates → Major if pooled.
- **SC8** Conclusions descriptive (gaps, need for a systematic review), no practice recommendations; PRISMA-ScR flow and reporting.

## 2T Qualitative studies (QL1–QL8)

- **QL1** Qualitative approach fits the question; named approach (grounded theory, phenomenology…) with rationale.
- **QL2** Reflexivity: who collected data, their role and relationship to participants (most often omitted) → Major if absent.
- **QL3** Purposive sampling logic and saturation/information power; a small sample is not itself a flaw.
- **QL4** Interview guide, setting, recording and transcription described.
- **QL5** Analysis transparency: coders, coding framework, inductive vs a priori, audit trail. "Themes emerged" with nothing else → Major.
- **QL6** Trustworthiness (credibility, dependability, confirmability, transferability), not statistical validity. Do not demand power calculations or representative samples; authors must not claim statistical generalizability.
- **QL7** Themes supported by quotations and thick description; deviant cases considered.
- **QL8** Ethics and de-identified quotes; no causal or prevalence claims; COREQ or SRQR reporting.

## Clinical prediction models, tabular (CP1–CP8)

- **CP1 Apparent vs optimism-corrected**: if only the C-statistic is corrected, calibration and decision curves in the same sample must be labelled "apparent"; an in-sample calibration slope near 1.0 proves nothing; a non-significant Hosmer–Lemeshow test does not establish calibration. → Major if "well calibrated" without the caveat.
- **CP2 Two nulls**: "no incremental value" (ΔAUC ≈ 0 with a CI excluding a meaningful gain) vs "adjusted association inconclusive" (CI still admits an effect). Merged into "X did not predict Y" → Major. Match the claim's words to the metric (ΔC is discrimination, not risk).
- **CP3 Events per candidate parameter** for each nested model and subgroup; penalization helps but does not rescue a too-small sample (Riley et al., BMJ 2020). Major when instability undermines the claim.
- **CP4 Net benefit** compares a model with treat-all/treat-none; it is not an endorsement of a screening strategy → Major if read that way.
- **CP5 Decision-horizon leakage**: "preoperative/baseline" claims using features available only later → Major.
- **CP6 Validation wording**: internal validation (bootstrap, CV with all steps repeated) is not external validation or transportability → Major if it props up a generalizability claim.
- **CP7 Prediction vs association**: a significant odds ratio is not useful prediction; prediction coefficients are not causal → Major if the headline prediction claim rests on association only.
- **CP8 Predictor handling**: univariable screening, stepwise selection, dichotomizing at "optimal" cut-offs, complete-case exclusion; selection repeated inside validation; the published model matches the fitted one. A fully ticked checklist is not low risk of bias.

## Engineer-built imaging models (MD0–MD11)

- **MD0 Gate**: task, intended-use horizon, the single headline number, and which data trained, tuned and tested it.
- **MD1 Partition and leakage**: patient-level split; no preprocessing, normalization, feature selection or harmonization fit on the whole cohort before splitting. Decisive test: could any training value have needed knowledge of a test case? → Major (often fatal).
- **MD2 Tuning on test**: architecture, hyperparameters, early stopping, thresholds or "best checkpoint" chosen on the test set → Major.
- **MD3 Evidence ladder**: apparent → random split → cross-validation → temporal → external → multi-site external; CV is not external validation.
- **MD4 Seeds and run variance**: mean ± SD over ≥3 runs, or a fixed reported seed; single unexplained best run → Major.
- **MD5 Test-set events**: e.g. AUC 0.92 on 18 positives has a wide CI; calibration needs roughly ≥100 events; count lesions for per-lesion metrics.
- **MD6 Metric choice**: Dice plus a boundary metric for segmentation; class-aware metrics under imbalance; matching criteria for detection stated.
- **MD7 Reproducibility**: provenance, architecture, hyperparameters, library versions, preprocessing order, seed, code/weights/data availability; closed vendor models state their limits.
- **MD8 Labels**: who labelled, how many, adjudication, agreement; model-derived labels feeding the same model's evaluation → Major (fatal when circular).
- **MD9 Saliency maps** are not evidence without sanity checks (maps change when weights or labels are randomized) and a cohort-level localisation metric → Major if a trust claim leans on them.
- **MD10 Uncertainty and out-of-distribution inputs** for deployment claims: measured coverage, OOD guard tested, abstention rate reported → Major if a deployment claim rests on point predictions.
- **MD11 Deployment facts**: inference time, integration path (PACS/EHR), monitoring and update plan; these cap the claim rather than invalidate the accuracy.

## LLM / multimodal LLM clinical evaluation (ME0–ME8)

- **ME0 Gate**: task, exact model and version/date, decoding settings (temperature), comparator, what outputs are scored against.
- **ME1 Reference standard**: adjudicated expert reference, not a single unverified report or model labels → Major.
- **ME2 Clinical metrics** (RadGraph-F1, CheXbert-F1, RadCliQ) alongside BLEU/ROUGE, which measure word overlap only → Major if overlap is the headline.
- **ME3 Faithfulness/hallucination** measured (atomic-fact checks, false-premise probes, a fabrication rate) → Major if absent.
- **ME4 Benchmark contamination**: training cutoff vs benchmark release, held-out or post-cutoff data → Major if ignored for a pre-cutoff public benchmark.
- **ME5 Prompt sensitivity**: exact prompts, temperature/seed, ≥3 runs with variance, ≥2 phrasings; how queries were executed (context resets, cases sharing a prompt). Single run, undisclosed settings → Major.
- **ME6 Task metrics**: accuracy at real prevalence; how free-text answers were matched (and validation of any LLM judge); refusal scoring.
- **ME7 Reader study** for generated reports with an error taxonomy, severity scale and inter-reader agreement → Major if a deployment claim rests on automated metrics alone.
- **ME8 Calibration, abstention, safety**: confidence calibration, fabricated-citation rate, harmful-output screening, subgroup robustness.

## Self-improving / self-evaluating systems (SI1–SI7)

Trigger: the claimed improvement comes from the system judging, critiquing or training on itself. The question is not "did it improve?" but "what said so?". Signal ladder: 1 formal verifier (sound by construction) > 2 execution feedback or held-out labelled data (reliable, incomplete) > 3 learned judge or LLM-as-judge (bounded by its own competence) > 4 the model's own confidence or self-consistency (most gameable). A rung-1 conclusion from a rung-3 signal is the commonest failure; Major, and tell the editor.

- **SI1 Name the rung.** No named signal (the loop ran N times, final output called better) → Major: evidence of change, not improvement.
- **SI2 Self-confirming loop.** The same model (or family) is both system and judge, and the judge is never validated against humans or held-out labels → Major. No adversary is needed for this bias.
- **SI3 Reformulation vs progress.** Ungrounded self-critique tends to circle into rewording; ask for the per-iteration trajectory, a stopping rule, and whether gains are just longer or more hedged text. No external per-iteration measurement → Major.
- **SI4 Training on self-generated data.** Exogenous real-data fraction reported and kept; filter type stated; rare classes checked for erosion. None → Major (collapse risk).
- **SI5 Diversity collapse** of generated cases over rounds measured → Major if the curriculum is the contribution.
- **SI6 Result vs process evidence**: answer-only filtering admits lucky guesses; method claims need process-level checks → Major.
- **SI7 Human-in-the-loop honesty**: "fully autonomous" over a human-steered loop is an overclaim; post-deployment self-modification needs re-validation, monitoring and rollback → Major when deployment is claimed.

**Reading check** (replaces the original's text scan; deliberately conservative): flag (a) the same model named as both system and judge with no external validation of the judge anywhere in the text (Major); (b) an explicit self-refinement, self-critique or self-training claim with no external verification words anywhere (human expert, ground truth, held-out labels, test suite) (Major); (c) training on model-generated data with no mention of real-data mixing or an exogenous fraction (Minor). A paper that validates its judge against humans or held-out labels does not fire; the rest is judgement.
