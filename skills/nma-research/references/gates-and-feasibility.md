# Decision gates and feasibility

## Rules for every gate

AI gives options + recommendation + reasons + risks → the human decides. Never ask only an open question, and never pass a gate on your own. After the decision, add the full slip to the decision log; it is not edited afterwards.

### Decision slip template

```markdown
# Gate N: [name]

- Background: [current progress and what needs deciding, one paragraph]
- Date: [YYYY-MM-DD]

## Options
| Option | Meaning |
|---|---|
| A | ... |
| B | ... |
| C | ... |

## AI recommendation
Option [X]

## Reasons
[Methodological basis + this study's data, citing specific indicators: κ, I², tau², connectivity, MCMC diagnostics, etc.]

## Risks
- Limits of the recommended option: ...
- Cost of the other options: ...

## Human decision
- Decision: ______
- Decided by: ______  Date: ______
```

## Gate index

| Gate | Trigger | Content |
|---|---|---|
| 0 | New topic, or after brainstorming | Feasibility GO / REVISE / STOP (16-point scorecard + NMA thresholds) |
| 1 | End of M0 and of M1 | PICO and search strategy confirmation (broad / medium / strict) |
| 2 | M2 disagreements, M3 low confidence | Item-by-item screening and extraction decisions |
| 3 | After network plot and transitivity tables | Transitivity, analysis type, dual-paradigm discordance review |
| 4 | After GRADE pre-fill | Six-domain GRADE upgrades and downgrades |
| 5a | Before writing in M7 | Manuscript outline approval |
| 5 | After manuscript skeleton | Interpretation and conclusion wording |

### Gate 1: PICO and search strategy
- Typical options: broad (recall first, many records), medium (balanced), strict (precision first).
- Basis: expected record counts for each version, clarity of the intervention definitions, available people and time.
- Attach the PICO completeness check (number of interventions, outcome type, study designs).

### Gate 2: screening and extraction disagreements
- Item-by-item list; for each, the AI suggestion (include / exclude + one-line reason + location in the text). The human confirms in bulk or changes items one by one.
- Record who decided and the final decision in the screening and extraction tables.

### Gate 3: analysis type
1. **Transitivity (human only):** using the transitivity table, are effect-modifier distributions clinically comparable across comparisons? The AI may point out comparisons with large differences but must not conclude "poolable".
2. Pairwise meta-analysis vs NMA: is the network connected, and is there enough direct evidence?
3. Frequentist vs Bayesian vs both (default both: "dual paradigm").
4. Fixed vs random effects: random effects when clinical heterogeneity is large or the network is sparse.
- If the dual-paradigm check raises any alarm, return here with the discordance report.

### Gate 4: GRADE
For each domain (risk of bias, indirectness, heterogeneity, imprecision, publication bias, inconsistency) give an upgrade / downgrade suggestion with reasons; the human decides.

### Gate 5: interpretation
AI drafts the key conclusions with three wording strengths (strong / moderate / weak) matched to GRADE: only high certainty allows strong wording. Red lines: conclusions never stronger than the GRADE rating supports; rankings always come with an uncertainty statement (SUCRA and P-scores do not guarantee a "best" treatment).

## Feasibility checklist (Gate 0)

Purpose: in about 4 hours, before any search strategy, extraction or tooling, decide whether the question is worth doing. A pilot project once spent 13 hours before finding that only 2 of 10 studies had usable data, heterogeneity was too large to pool, and the question did not match the literature; its score was 3/16, a clear STOP.

### Hour 1: literature landscape
Broad trial search in PubMed:
- Number of results: ≥ 50 (good) / 20–50 (marginal) / under 20 (alarm)
- Study types: mainly RCTs or cohorts? Or mainly reviews and case reports?
- Publication years: active in the last 5 years, or a quiet field?
- Languages: mainly English, or multilingual inclusion needed?

Read 15 abstracts and record: design, sample size, whether intervention comparisons are consistent, whether outcomes are reported quantitatively (HR, RR, OR, MD).

Red flags: mostly reviews (no original data); mostly case reports or series (cannot be pooled); all single-arm (no control); every study compares something different.

### Hour 2: pilot extraction (3 full texts)
Pick the newest, the largest, and one with a different intervention. Answer:
1. **Outcome reporting:** do all 3 report a quantitative effect (HR/RR/OR with 95% CI)? 0–1 of 3 → STOP.
2. **Clinical homogeneity:** are the interventions comparable? Completely different → cannot be pooled.
3. **Extractability:** can the key data be extracted within 20 minutes per paper? Data not reported → STOP.

### Hour 3: score (8 items × 0–2, maximum 16)

| # | Criterion | 2 points | 1 point | 0 points |
|---|---|---|---|---|
| 1 | Number of studies | ≥ 15 | 10–14 | under 10 |
| 2 | Study quality | mostly RCTs | mixed | mostly observational |
| 3 | Outcome reporting | all report effect sizes | over 50% | under 50% |
| 4 | Clinical homogeneity | same comparisons | similar | all different |
| 5 | Population similarity | same disease / stage | related | different |
| 6 | Data extractability | easy | moderate | hard |
| 7 | Recency | over 50% in last 3 years | 3–5 years | older |
| 8 | Precedent | similar meta-analysis exists | related one exists | none |

Interpretation:
- **14–16 GO**: excellent feasibility, go to M0/M1.
- **12–13 REVISE**: feasible but adjust the PICO, then a 2-hour mini re-assessment.
- **8–11 RECONSIDER**: major challenges expected; consider a narrative review instead.
- **0–7 STOP**: not feasible; change topic.

### Hour 4: decide and document
Feasibility report: research question, score table, GO / REVISE / STOP, reasons, expected challenges and responses. Then the Gate 0 slip.

### NMA-specific minimums
- At least 10 studies forming a **connected network**.
- At least 3 different interventions compared with each other.
- Transitivity pre-check passed (below).
- Enough data for each comparison node.
- Over 70% comparative studies (RCTs or controlled designs).

Transitivity pre-check:
- [ ] Patient populations similar across comparisons (age, stage, line of therapy)
- [ ] Settings comparable (region, health system)
- [ ] Outcome definitions consistent
- [ ] Effect modifiers balanced across comparisons
- [ ] No systematic differences in study era or standard care

Single-arm study share:

| Share | Advice |
|---|---|
| 0–10% | NMA feasible; exclude single-arm studies |
| 10–30% | Feasible with caution; sensitivity analysis with and without them |
| 30–50% | Strongly suggest pairwise MA + pooled single-group rates instead |
| over 50% | NMA not recommended: transitivity assumption too strong |

### Fatal flaws (STOP immediately)
1. No quantitative outcome reporting (only descriptive, no effect size can be computed).
2. Extreme heterogeneity (every study compares different interventions, populations or outcome definitions).
3. Too few studies (under 3, or mostly reviews or protocols).
4. Data inaccessible (only conference abstracts; full texts unobtainable).

### Flow
```
Topic → PICO draft → Feasibility (4 h, Gate 0) → GO → M0 → M1
                                    ↓ REVISE → revise PICO → 2 h mini re-test
                                    ↓ STOP → change topic (archive the search record)
```
