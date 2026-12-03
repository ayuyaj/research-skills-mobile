# Risk-of-bias tools

Load in Phase 5 (and Phase 1 for QUADAS-3 phases 1–2). The question lists below are short paraphrases for organising a first pass, not the official wording. Tell the student to complete the official form for anything they report (QUADAS tools from the QUADAS group at the University of Bristol; RoB 2 and ROBINS-I from riskofbias.info; PROBAST from probast.org; NOS from the Ottawa Hospital Research Institute; JBI from the JBI website). If web search is available, use it to confirm the current version; otherwise say which version is described here.

General rules for every tool:

- Two independent assessors, then consensus or a third reviewer.
- Record the information each judgement rests on (quote and page).
- Report agreement **per tool**; never one κ across different tools. Use weighted κ for ordered judgements (low / some / high).
- Output a per-study × per-domain table with a one-line reason per cell, plus a traffic-light plot and a per-domain summary. A figure alone does not satisfy PRISMA-DTA item 19 or PRISMA item 18: the per-study table is needed too.

## QUADAS-3 (DTA, current version)

Whiting PF et al. Ann Intern Med 2026 (DOI 10.7326/ANNALS-25-02104); Explanation & Elaboration by Davenport CF et al., same issue. Tool v1.2: 6 phases, 4 domains, 20 signalling questions (4/4/8/4).

Changes from QUADAS-2: assessed per **set of accuracy estimates**, not per study; judged against an explicit **ideal test accuracy trial**; several synthesis questions allowed; formal overall judgement; domains are Participants, Index Test, Target Condition, Analysis ("Flow and Timing" is gone); third level is "insufficient information" (II), not "unclear".

| Phase | What | When |
|---|---|---|
| 1 | State the synthesis question(s): population, index test(s), target condition | Protocol, once |
| 2 | Define the ideal test accuracy trial per question: objective, participants, index test(s), target-condition definition, analysis | Protocol, once |
| 3 | Draw the study's flow diagram | Per study |
| 4 | Choose which accuracy estimates to assess; record synthesis question, numbers, participants, index test and threshold, target condition, reference standard, unit of analysis, analysis method | Per study |
| 5 | Judge risk of bias and applicability | Per estimate |
| 6 | Overall judgement | Per estimate |

After the first estimate, reassess only domains whose characteristics differ between estimates.

**Domain 1: Participants.** 1.1 single-gate design (one group of people suspected of the condition, rather than separate groups with and without it)? 1.2 prospective enrolment? 1.3 consecutive or random sample? 1.4 representative of the intended-use population? Applicability: do participants match the ideal trial? (Drop-outs and exclusions belong in Domain 4.)

**Domain 2: Index Test.** 2.1 done and read as recommended? 2.2 read without knowing the reference standard result? 2.3 read with the same information as in practice (more information is as much a problem as less)? 2.4 threshold standard or pre-specified? Applicability: does the test and its conduct match?

**Domain 3: Target Condition.** 3.1 does the reference standard correctly classify the condition? 3.2 condition assessed in all participants (partial verification)? 3.3 assessed the same way in all (differential verification)? 3.4 reference standard does not incorporate the index test? 3.5 reference standard done and read as recommended? 3.6 read without knowing the index test result? 3.7 reference threshold standard or pre-specified? 3.8 appropriate interval between index test and reference standard? Applicability: does the target condition as defined match?

**Domain 4: Analysis.** 4.1 all participants analysed? 4.2 missing data handled appropriately? 4.3 unit of analysis matches the ideal trial (e.g. lesion-level vs participant-level)? 4.4 sensitivity and specificity calculated appropriately? No applicability judgement.

Answers: Y / PY / PN / N / NI. Domain: low / high / insufficient information.

Judgement rules:

- All Y/PY → can be low. A N/PN **flags potential** for bias; the reviewer decides, using the review-specific guidance. A study can be low risk with a "no". Never apply "any No → High".
- Insufficient information only when too little is reported; it is not a middle grade.
- Overall (separately for bias and applicability): any domain high → high; all low → low; any II and none high → II. Write a rationale naming the major limitations.
- **No "moderate" grade.** High in one domain means high.

Tailoring (at protocol stage, with clinical and methodological input): write review-specific guidance for every question and publish it as an appendix. Do not delete questions even when they cannot bite (record the "yes"). Added questions must address one issue, concern bias not reporting, and be phrased so yes = no bias.

**Comparative accuracy (two or more index tests):** use QUADAS-C alongside, with domains renamed to QUADAS-3's. Preliminary changes: C3.2 removed (overlaps 3.4); C4.2 (interval between index tests) moves to Domain 2; C4.3 (same reference standard for all index tests) moves to Domain 3. Assess the comparative measure (e.g. difference in sensitivity), which you often must compute yourself. Overall: low if all low; high if any high; II if any II and none high.

## QUADAS-2 (DTA, legacy reviews)

Whiting PF et al. Ann Intern Med 2011. Four phases: state the review question; tailor the tool (pilot with two people); draw the flow diagram; judge bias and applicability. 10 questions (3/2/2/3), Yes = low risk.

- **Patient selection:** consecutive or random sample? case-control design avoided? inappropriate exclusions avoided? Applicability: patients and setting.
- **Index test:** read without knowing reference result? threshold pre-specified? Applicability.
- **Reference standard:** likely to classify correctly? read without knowing index result? Applicability: target condition as defined.
- **Flow and timing:** appropriate interval? same reference standard for all? all patients analysed? No applicability.

Judgements: low / high / unclear (unclear only for poor reporting). A "No" means potential bias, not automatic High. **No summary quality score.** Report counts per domain across studies. Prefer including all studies and exploring heterogeneity by risk of bias over restricting to low-risk studies. Common DTA biases: partial verification, differential verification, incorporation, review bias, clinical review bias, excluded uninterpretable results.

## RoB 2 (randomised trials)

Sterne JAC et al. BMJ 2019 (version 22 August 2019). Applied to **one result** (one outcome, one number, in one trial). Answers Y / PY / PN / N / NI (NA where a conditional question does not apply). Domain judgement: Low / Some concerns / High. Optional predicted direction of bias.

Before Domain 2, declare whether the interest is the effect of **assignment** (intention-to-treat) or of **adhering**.

- **D1 Randomisation:** 1.1 sequence random? 1.2 allocation concealed until assignment? 1.3 baseline differences suggesting a problem? (Chance imbalances are expected.)
- **D2 Deviations, assignment version:** 2.1 participants aware? 2.2 carers/deliverers aware? 2.3 (if aware) deviations due to the trial context? 2.4 (if yes) likely to affect the outcome? 2.5 (if yes/NI) balanced between groups? 2.6 appropriate analysis for the effect of assignment? 2.7 (if no) potential for substantial impact of analysing people outside their randomised group?
- **D2 Deviations, adherence version:** 2.1, 2.2 as above; 2.3 important non-protocol interventions balanced? 2.4 implementation failures affecting the outcome? 2.5 **non-adherence** that could affect outcomes? 2.6 appropriate analysis for the effect of adhering?
- **D3 Missing outcome data:** 3.1 data for all or nearly all randomised? 3.2 evidence the result was not biased? 3.3 could missingness depend on the true value? 3.4 is that likely? "Nearly all" is **not a percentage**: so few missing that whatever their outcomes, the estimate could not change importantly. Low risk if any of: nearly all available; evidence of no bias; missingness could not depend on the true value.
- **D4 Measurement of outcome:** 4.1 method inappropriate? 4.2 could measurement differ between groups? 4.3 assessors aware? 4.4 could knowledge have influenced assessment? 4.5 is that likely?
- **D5 Selection of the reported result:** 5.1 analysed per a plan finalised before unblinded data? 5.2 result selected from several outcome **measurements** (scales, definitions, time points)? 5.3 selected from several **analyses**?

Overall: Low if all low; Some concerns if some concerns anywhere but no high; High if any high, **or** some concerns in several domains that substantially lower confidence. Cluster and crossover trials have their own variants.

## ROBINS-I (non-randomised studies of interventions)

Sterne JAC et al. BMJ 2016 (2016 version; a version 2 is in draft, so check before choosing). Before starting, specify the target trial (the ideal randomised trial), the effect of interest and the important confounders.

Seven domains: **pre-intervention** 1 confounding, 2 selection of participants; **at intervention** 3 classification of interventions; **post-intervention** 4 deviations from intended interventions, 5 missing data, 6 measurement of outcomes, 7 selection of the reported result.

Key points per domain (abbreviated, not the tool's signalling questions): (1) uncontrolled confounding, and methods used (matching, regression, propensity scores); (2) selection related to both intervention and outcome, and whether start of follow-up and intervention coincide; (3) clearly defined groups, recorded at the start, not influenced by outcome knowledge; (4) deviations and co-interventions balanced; (5) outcome data complete, exclusions for missing data, similar missingness across groups, appropriate handling; (6) assessor knowledge, blinding, comparable measures; (7) result chosen from several measurements or analyses.

Judgements: Low / Moderate / Serious / Critical / No information. Overall: Low only if low in all (comparable to a good randomised trial); Moderate if low or moderate in all; Serious if serious in at least one and critical in none; Critical if critical in any (exclude from synthesis, list separately); No information if information is lacking in key domains with no sign of serious/critical bias. Run a sensitivity analysis excluding serious-risk studies.

## Newcastle-Ottawa Scale (cohort and case-control)

Star system, maximum 9.

Cohort: **Selection** (max 4): representativeness of the exposed cohort (truly or somewhat representative ★); selection of non-exposed from the same community ★; ascertainment of exposure (secure record or structured interview ★); outcome not present at start ★. **Comparability** (max 2): controls for the most important factor ★, and for any additional factor ★. **Outcome** (max 3): independent blind assessment or record linkage ★; follow-up long enough ★; adequacy of follow-up (complete, or losses unlikely to bias: small number lost below a threshold **the reviewer pre-specifies**, or losses described) ★.

Case-control: Selection (case definition adequate; representativeness of cases; selection of controls; definition of controls), Comparability (same 2-star rule), Exposure (ascertainment; same method for cases and controls; non-response rate).

The NOS sets **no** good/fair/poor bands. The common 7–9 good, 4–6 fair, 0–3 poor convention comes from outside practice; if used, pre-specify it and say where it came from. NOS gives a total, not domain judgements.

## PROBAST (prediction models, 2019)

Wolff RF et al. Ann Intern Med 2019. For new reviews, and any machine-learning model, PROBAST+AI (Moons KGM et al. BMJ 2025) replaces it; ask the student to obtain the official PROBAST+AI form. 20 questions in 4 domains (2/3/6/9), each domain judged for risk of bias **and** applicability (Low / High / Unclear). Overall high if any domain high; low only if all low.

- **Participants:** 1.1 appropriate data source (cohort, trial, nested case-control); 1.2 appropriate inclusions/exclusions.
- **Predictors:** 2.1 defined and assessed the same way for all; 2.2 assessed without outcome knowledge; 2.3 all available when the model is used.
- **Outcome:** 3.1 determined appropriately; 3.2 pre-specified or standard definition; 3.3 predictors kept out of the outcome definition; 3.4 same definition for all; 3.5 determined without predictor knowledge; 3.6 appropriate interval between predictor assessment and outcome determination.
- **Analysis:** 4.1 enough participants with the outcome; 4.2 continuous and categorical predictors handled appropriately; 4.3 all enrolled participants analysed; 4.4 missing data handled appropriately; 4.5 no predictor selection by univariable analysis; 4.6 complexities (censoring, competing risks, control sampling) accounted for; 4.7 relevant performance measures evaluated; 4.8 overfitting, underfitting and optimism accounted for; 4.9 final predictors and weights match the reported multivariable analysis.

## JBI checklist for case series

Munn Z et al. JBI Evid Synth 2020. Answer Y / N / U (unclear) / NA.

| # | Question (paraphrased) |
|---|---|
| Q1 | Clear inclusion criteria? |
| Q2 | Condition measured in a standard, reliable way for all? |
| Q3 | Valid methods used to identify the condition for all? |
| Q4 | Consecutive inclusion? |
| Q5 | Complete inclusion (all eligible people in the period)? |
| Q6 | Clear reporting of participant demographics? |
| Q7 | Clear reporting of clinical information? |
| Q8 | Outcomes or follow-up results clearly reported? |
| Q9 | Clear reporting of the site(s)/clinic(s) demographic information? (NA for a single site covered by Q6) |
| Q10 | Appropriate statistical analysis? |

Overall appraisal: include / exclude / seek further information. A working rule is include with ≥ 7 "Yes", exclude with fewer or with critical methodological concerns, and seek more information when key items cannot be judged; pre-specify whatever cut-off is used and state it in Methods. With mixed designs, use NOS (or ROBINS-I) for comparative studies and JBI for case series; in PROSPERO choose "Other" and name both.
