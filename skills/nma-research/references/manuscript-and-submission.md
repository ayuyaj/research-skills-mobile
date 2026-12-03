# Protocol, manuscript QA and submission

## Protocol skeleton (PROSPERO format, M0)

```markdown
# [Title]: protocol for a systematic review and network meta-analysis

1. Review title
2. Review question (PICO): Population / Interventions / Comparator / Outcomes (primary, secondary) / Study designs
3. Eligibility criteria: table of include / exclude for population, intervention, outcome, design, language and years
4. Search strategy: databases (tiers chosen at Gate 1), registries, grey literature; full strings in an appendix
5. Screening and extraction: screening mode stated honestly (e.g. AI + one independent human rater + adjudication); extraction template; share double-checked
6. Risk of bias: RoB 2 for RCTs, ROBINS-I for observational; AI suggestions all confirmed by humans
7. Statistical analysis plan: frequentist (netmeta, random effects) + Bayesian (multinma, MCMC); inconsistency by node-splitting + design-by-treatment; heterogeneity tau², I², prediction intervals; ranking by P-score / SUCRA with uncertainty, never "best" in absolute terms; publication bias by comparison-adjusted funnel plot + Egger; transitivity by effect-modifier comparison (Gate 3); sensitivity analyses (exclude high RoB, fixed vs random, alternative priors); dual-paradigm thresholds (top-3 reversal, difference above 0.2 SMD, OR ratio above 1.5)
8. Certainty of evidence: GRADE-NMA / CINeMA, per comparison (Gate 4)
9. AI use statement (draft): which steps used which AI, all outputs human-checked; software and versions
10. Registration: PROSPERO number, protocol version and date
```

## Manuscript outline (Gate 5a, before any section is written)

1. Target journal and format: target and backup journals, word limit, structure, AI disclosure policy.
2. Title and abstract: title includes "network meta-analysis"; where the PROSPERO number goes; abstract structure.
3. Introduction: disease burden and clinical question; current treatments and uncertainty (why an NMA); difference from previous MAs/NMAs; aim (PICO in one sentence).
4. Methods: protocol and registration (deviations); search (databases = tiers chosen in M1, dates, PRISMA-S location); eligibility; screening and extraction (state AI involvement honestly, κ); risk of bias (human confirmation); statistics (both paradigms, heterogeneity, inconsistency, transitivity, software versions); GRADE-NMA / CINeMA; AI disclosure.
5. Results: PRISMA flow numbers; study characteristics (Table 1); network geometry (Figure 1); main outcome league table / forest plot (numbers only from pasted R output); rankings with uncertainty; heterogeneity and inconsistency; sensitivity and dual-paradigm results; GRADE summary of findings.
6. Discussion: main findings (wording strength decided at Gate 5); relation to previous evidence; strengths; limitations (missing full texts, single-pass AI screening, etc.); implications.
7. Other: figure and table list with sources; supplementary list; conflicts, funding, data availability.
8. Approval: student has reviewed and approved (name + date).

## PRISMA-NMA 32-item checklist (M7)

Based on Hutton et al. 2015 (Ann Intern Med 162:777–84): 27 standard items + 5 NMA items (S1–S5). Mark ✓ met / ✗ missing / NA.

| # | Item | Requirement | Evidence to check |
|---|---|---|---|
| 1 | Title | Identifies "systematic review and network meta-analysis" | title |
| 2 | Structured abstract | PRISMA for Abstracts; network size (studies, interventions) and main results | abstract |
| 3 | Rationale | Why an NMA rather than pairwise MA (added value of indirect evidence) | introduction |
| 4 | Objectives | PICO and the comparison network | PICO record |
| 5 | Protocol and registration | PROSPERO / protocol and how to access it | registration |
| 6 | Eligibility criteria | PICOS, follow-up; language, years | Gate 1 slip |
| 7 | Information sources | Databases + dates + registries / grey literature | search record |
| 8 | Search | Full strategy for at least one database (appendix) | search strategy |
| 9 | Study selection | Screening process (raters, disagreement resolution) | screening table + Gate 2 |
| 10 | Data collection | Extraction form and checking process | extraction records |
| 11 | Data items | Variables extracted, including effect modifiers | extraction table |
| S1 | Geometry of the network (planned) | How network geometry and sparsity were planned to be handled | Gate 3 slip |
| 12 | Risk of bias in studies | Tools and how used | RoB table |
| 13 | Summary measures | OR / RR / SMD and direction convention | settings |
| 14 | Planned methods of analysis | Model, software, priors, ranking method | sessionInfo + Gate 3 |
| S2 | Assessment of inconsistency | Planned node-splitting / design-by-treatment | R output |
| 15 | Risk of bias across studies | Publication bias / comparison-adjusted funnel | funnel plot + Egger |
| 16 | Additional analyses | Sensitivity, subgroup, meta-regression (planned vs post hoc) | Gate 3 slip |
| 17 | Study selection (results) | PRISMA flow diagram | screening counts |
| S3 | Presentation of network structure | Network plot: nodes = interventions, edges = direct comparisons, size/width coding | network plot |
| S4 | Summary of network geometry | Studies per comparison, connectivity, sparse nodes | connectivity + transitivity output |
| 18 | Study characteristics | Table of included studies | extraction summary |
| 19 | Risk of bias within studies | RoB summary table / figure | RoB table |
| 20 | Results of individual studies | Each study's effect and CI | forest plot / appendix |
| 21 | Synthesis of results | Pooled effects + CI + heterogeneity; rankings with uncertainty | league table + tau²/I² |
| S5 | Exploration of inconsistency | Node-split / design-by-treatment results | R output |
| 22 | Risk of bias across studies (results) | Funnel / Egger results | R output |
| 23 | Results of additional analyses | Sensitivity / subgroup | later outputs |
| 24 | Summary of evidence | Main findings + certainty (GRADE / CINeMA) | GRADE table |
| 25 | Limitations | Including transitivity, sparse nodes, weight of indirect evidence | Gate 3 slip |
| 26 | Conclusions | Wording consistent with certainty (12 overclaim patterns) | overclaim check |
| 27 | Funding | Sources and role | — |

Output format:

```markdown
| # | Item | Status | Location (page/section) | To do |
| 1 | Title | ✓ | title line | |
| S1 | Network geometry (planned) | ✗ | — | Methods lacks a "planned geometry handling" paragraph; add it |
```

## 12 overclaim patterns (M7)

Scan the manuscript (especially Abstract, Discussion, Conclusions). For each hit record: location | pattern # | original text | suggested rewrite. Patterns 6, 10 and 12 must be checked against the actual results (GRADE table, dual-paradigm check, tau²/I²), not just the wording.

| # | Pattern | Why it is wrong | Clues | Rewrite direction |
|---|---|---|---|---|
| 1 | Association stated as causation | NMA evidence is an aggregate; "causes / cures / prevents" goes beyond it | "causes", "reduces", "cures", "prevented" | "is associated with", "may reduce" |
| 2 | Absolute ranking | SUCRA / P-scores are probabilistic orderings, not clinical differences; sparse nodes are unreliable | "X is the best / first-choice treatment", "X ranks first" without uncertainty | "X ranked highly under current evidence, but CIs overlap / certainty is low" |
| 3 | Statistically significant = clinically important | p under 0.05 does not mean above the minimal clinically important difference (MCID) | "significantly improved" without effect size or MCID | Separate statistical and clinical significance; cite the MCID |
| 4 | Silence on the null network | Highlighting a few significant comparisons when most are null | Conclusions mention only significant comparisons | Present positive and null comparisons evenly |
| 5 | Population extrapolation | Results for the included population do not transfer to others | "applies to all patients" | "These findings are limited to ..." |
| 6 | Hidden heterogeneity / inconsistency | Firm conclusions despite moderate-high heterogeneity or inconsistency signals | No qualifier although tau²/I² or inconsistency tests show signals | Add qualifiers and possible sources |
| 7 | Follow-up extrapolation | Short-term outcomes presented as long-term effects | "long-term efficacy" with short follow-up | "short-term (× weeks) outcomes" |
| 8 | Indirect = direct | Indirect comparisons have lower certainty | "proves / confirms" for indirect-only comparisons | "indirect evidence suggests ... (lower certainty)" |
| 9 | Post hoc presented as planned | Post hoc analyses only generate hypotheses | "subgroup analysis confirmed", no post hoc label | "exploratory analysis suggests ... needs prospective confirmation" |
| 10 | GRADE downgrades ignored | Low / very low certainty stated confidently | GRADE low or very low but confident wording | High → "shows"; moderate → "probably"; low → "may / uncertain" |
| 11 | Surrogate as clinical outcome | Surrogate markers are not patient-important outcomes | Surrogate described as a clinical outcome | State "this outcome is a surrogate" |
| 12 | Paradigm cherry-picking | Reporting only the better-looking paradigm when they disagree | Only one paradigm's numbers, while the dual check triggered | Report both side by side and explain the difference |

The overclaim list goes with the Gate 5 slip; the student accepts or rejects each rewrite.

## AI disclosure (PRISMA-trAIce style)

Draft from the AI-use log: which AI, which steps (screening, extraction suggestions, RoB suggestions, drafting), the supervision mode (single-pass AI + human review, or independent human double screening), and roughly how many items. Then check wording against the target journal's AI policy.

## M8 submission readiness scorecard

Score each component 0–12.5 (total 100). Recommend submission only at 95 or more.

| # | Component | Check | Evidence |
|---|---|---|---|
| 1 | Registration and protocol | PROSPERO registered; number in abstract and methods; deviations listed | protocol, PROSPERO receipt |
| 2 | Reporting guideline | PRISMA-NMA 32/32; PRISMA-S search documentation complete | PRISMA checklist |
| 3 | Statistical reproducibility | Every number traceable to R output; script, data and package versions in supplement | R output, script |
| 4 | Figures and tables | All figures at least 300 DPI; network, forest, funnel plots and league table present and consistent with text | images |
| 5 | Certainty of evidence | GRADE-NMA table complete and decided at Gate 4; summary-of-findings table matches conclusion strength | GRADE table |
| 6 | Wording compliance | Overclaim scan cleared; wording matches GRADE (Gate 5) | overclaim list |
| 7 | AI disclosure | Per journal policy + PRISMA-trAIce | AI log, disclosure text |
| 8 | Journal fit | Word count, structure, references, figure count | journal check notes |

PROSPERO check: if not registered, register now and state honestly if registration came after extraction started. List deviations from the protocol (outcomes added or dropped, analysis changes) in a "Differences from protocol" subsection.

Journal format (order of magnitude only; always check the journal's current instructions):

| Journal family | Main text (approx.) | Structure notes |
|---|---|---|
| Lancet journals | ~4,500–5,000 words | "Research in context" panel; single-paragraph structured abstract |
| JAMA journals | ~3,500 words | Key Points (3); strictly structured abstract |
| BMJ | ~4,000 words | "What is already known / What this study adds" box |
| Cochrane | no hard limit | Fixed template; summary-of-findings table up front |

Supplementary materials checklist:
- [ ] PRISMA-NMA checklist with page numbers
- [ ] Full search strings for every database (PRISMA-S)
- [ ] Excluded studies with reasons (full-text stage)
- [ ] RoB table by domain with quotes
- [ ] Extraction table
- [ ] R script + package versions (sessionInfo)
- [ ] Transitivity assessment and full inconsistency results
- [ ] GRADE-NMA worksheet
- [ ] AI assistance statement

Final thresholds: κ at least 0.60 (or human double screening done and reported honestly); figures at least 300 DPI; PRISMA-NMA 32/32; readiness at least 95; all decision gates signed; AI log complete.

Deliverables: scorecard, journal check notes, supplementary list, cover letter skeleton.
