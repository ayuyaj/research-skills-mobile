# Risk of bias, transitivity and GRADE

## RoB 2 / ROBINS-I domain guidance (M4)

The AI gives a **suggested judgement + quoted evidence with its location** for each domain; the human reviews and confirms each domain. No domain may be judged without a quote: the quote is the evidence, not decoration.

### General method
1. Read each full text (and its protocol or registry entry if available) and answer the signalling questions domain by domain.
2. For each domain output: judgement + quote (short sentence and location) + reason (≤ 100 words). Record quotes as `{domain: quote}`.
3. Overall = the worst domain judgement (the RoB 2 algorithm; ROBINS-I likewise, any critical domain → overall critical).
4. If unsure, use `some_concerns` (RoB 2) or `no_info` (ROBINS-I) and write "insufficient information" for the human to decide. Never guess to look certain.
5. The whole table must be confirmed by the student before statistics.

### RoB 2 (randomized trials, 5 domains)

| Domain | Name | Core question | Typical low | Typical high |
|---|---|---|---|---|
| D1 | Randomization process | Truly random sequence? Allocation concealed? Baseline balanced? | Central randomization or opaque sealed envelopes; comparable baseline | Alternation, open lists; baseline differences suggesting failed randomization |
| D2 | Deviations from intended interventions | Blinding? Did deviations affect the outcome? ITT analysis? | Double-blind; or open with few deviations and ITT analysis | Open trial + many co-interventions or crossovers + per-protocol only |
| D3 | Missing outcome data | Outcome data complete? Missingness related to outcome? | Low, balanced missingness, handled sensibly | Differential loss to follow-up without sensitivity analysis |
| D4 | Measurement of the outcome | Objective, consistent measurement? Assessors blinded? | Objective hard outcome (death) or blinded assessment | Subjective outcome + unblinded assessor |
| D5 | Selection of the reported result | Pre-specified protocol? Reported analysis matches it? | Registered protocol available and consistent | No protocol + several time points or measures, only significant ones reported |

Judgements: `low` / `some_concerns` / `high`.

Notes:
- D2 has two versions: effect of assignment to the intervention (ITT effect) and effect of adhering to it. Default to the first, which matches the NMA pooling target.
- Open-label trials in children and newborns often carry D2/D4 risk because blinding is impossible: assess whether deviations affected the outcome, rather than rating "high" just because it is open.

### ROBINS-I (non-randomized studies, 7 domains)

| Domain | Name | Core question |
|---|---|---|
| D1 | Confounding | Were important confounders measured and controlled (by design or analysis)? |
| D2 | Selection of participants | Did selection into the study avoid links to exposure or outcome? |
| D3 | Classification of interventions | Were groups clearly defined and not influenced by knowledge of outcomes? |
| D4 | Deviations from intended interventions | Were co-interventions and switches balanced and negligible? |
| D5 | Missing data | As RoB 2 D3 |
| D6 | Measurement of outcomes | As RoB 2 D4 |
| D7 | Selection of the reported result | As RoB 2 D5 |

Official ROBINS-I levels: low / moderate / serious / critical / no information. Mapping for the combined table: low→`low`, moderate→`some_concerns`, serious→`high`, critical→`critical`, no information→`no_info`; keep the original word in the quote record for traceability.

### Quote format example

```json
{
  "D1": "p.3 'infants were assigned by sealed opaque envelopes in blocks of four'",
  "D2": "p.4 'parents and clinical staff were aware of group allocation; surfactant use was at clinician discretion'",
  "D4": "Table 2 footnote: BPD assessed by physiologic definition at 36 weeks PMA"
}
```

### RoB table

| study_id | tool (rob2 / robins-i) | D1 ... D5 or D1 ... D7 | overall | evidence_quotes | confirmed_by |
|---|---|---|---|---|---|

## Transitivity, homogeneity, consistency (Gate 3 worksheet)

The validity of an NMA rests on three assumptions. The R script produces **material**; the judgement is always human.

- **Transitivity:** patients in A-vs-B trials could plausibly have been enrolled in A-vs-C trials; effect-modifier distributions are comparable across comparisons. A clinical and epidemiological judgement; no statistical test replaces it.
- **Homogeneity:** differences between studies of the same comparison are no bigger than chance allows. Assessed with Q, I² and tau².
- **Consistency:** direct and indirect evidence for the same comparison agree. Assessed with node-splitting and the design-by-treatment test. Consistency is the testable part of transitivity, but consistent ≠ transitive (the tests have low power).

### Step 1: list effect modifiers (declared at M0 / Gate 1)
Common candidates:
- demographics: age (or gestational age), sex ratio, baseline severity;
- intervention details: dose, duration, timing, device or formulation;
- co-interventions: usual care, concomitant drugs;
- study features: publication era (care improves over time), region, follow-up length, outcome definition version.

Record them in `effect_modifiers`. Modifiers the papers do not report are information too: mark them "missing".

### Step 2: read the transitivity table
For each comparison (A vs B), the table gives the arm-level distribution of each modifier (mean, SD, range, number reported). For each comparison ask:
1. Do the distributions **overlap** across comparisons? (A:B studies at 26–28 weeks gestation and A:C studies at 30–32 weeks → no overlap; transitivity doubtful.)
2. Is the difference **big enough to change the direction or size of the effect**? (Small differences acceptable; crossing a clinical threshold is not.)
3. Could missing modifiers be systematically missing for some comparisons?

The R script flags a modifier when its comparison means differ by more than 0.5 × its overall SD. This is a prompt, not a verdict.

### Step 3: compare with statistical signals

| Signal | What it suggests |
|---|---|
| I² > 50% or large tau² | Homogeneity problem → look for clinical sources first, then consider meta-regression or exclusions |
| Node-splitting p < 0.05 for a comparison | Direct and indirect evidence conflict → re-check modifier distributions for that comparison |
| Design-by-treatment between-designs Q p < 0.05 | Global inconsistency → use node-splitting to locate the problem |
| Sparse node (1–2 studies) | Ranking and effects for that node are unreliable; downgrade (in one validation dataset a treatment with a single study ranked first) |

### Step 4: Gate 3 decision (choose one)
1. **Continue NMA (both paradigms):** all three assumptions defensible. Default.
2. **Continue with restrictions:** remove non-comparable comparisons or studies, or use meta-regression to adjust; record why.
3. **Downgrade to pairwise MA:** transitivity fails and cannot be fixed; analyse only direct comparisons.
4. **Qualitative synthesis only:** broken network or systematic modifier conflicts → narrative synthesis.
5. **Back to extraction:** too many missing modifiers → return to M3.

### What the Gate 3 slip must record (goes into Methods, "Assessment of transitivity")
- the pre-declared modifier list;
- for each modifier: comparable / doubtful / missing + one-line reason;
- the final choice (1–5) and why.

## GRADE-NMA (M6)

CINeMA input table (for the free CINeMA web tool):

| comparison | effect | se | measure | rob | indirectness_note |
|---|---|---|---|---|---|
| `A vs B` (A = reference so directions match) | point estimate on log OR or SMD scale | standard error > 0 | logOR / SMD / MD / logRR | low / some_concerns / high (RoB of the evidence dominating this comparison) | text or NA |

Effects and SEs come only from the pasted R output.

GRADE table (one row per comparison):

| comparison | rob | indirectness | heterogeneity | imprecision | publication_bias | inconsistency | overall_certainty | ai_suggestion | human_decision | decided_by | date |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A vs B | no_change | no_change | no_change | no_change | no_change | no_change | high | | | | |

Domain values: no_change / downgrade_1 / downgrade_2 (or upgrade where justified). Overall certainty: high / moderate / low / very low. Give the reason for every suggested change; the student decides at Gate 4.
