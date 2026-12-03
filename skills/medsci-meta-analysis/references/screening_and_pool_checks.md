# Screening, reconciliation and pool lock

Load in Phase 3 and at the Phase 4 entry check. Every check here is applied by hand (or with a code tool if one is available) to tables the student pastes. Report each check as OK / FLAG / BLOCKER / NOT ASSESSED, citing the IDs involved. If the input for a check is missing, the verdict is NOT ASSESSED, never OK.

## Screening rounds

**Exclusion codes.** Define them from the protocol before screening, e.g.:

- Title/abstract: E1 = not target population, E2 = not intervention/index test, E3 = ineligible study type, E4 = non-human, E5 = duplicate.
- Full text: F1 = no extractable outcome, F2 = no comparative data (only if the protocol requires a comparator!), F3 = cannot separate target-population data, F4 = inadequate sample or follow-up, F5 = full text unavailable.

**Round 1** (one reviewer): each record INCLUDE / EXCLUDE / MAYBE with a reason code.

**Round 2** (second independent reviewer, or AI as a documented second pass with human checking): re-screen all records. `round2_tag` = INCLUDE / EXCLUDE / MAYBE, where MAYBE means the reviewers disagreed **or** either was unsure. Report Cohen's κ.

**Round 3** (adjudication by the first reviewer): MAYBE records first, then INCLUDE records for a quick confirmation pass. Record `round3_decision` (INCLUDE/EXCLUDE) and a reason only when overturning round 2.

Optional AI pre-screening for round 3: for each record I may give `ai_suggestion` (INCLUDE / EXCLUDE / UNCERTAIN / CONFIRM-INCLUDE) plus a one-sentence reason against the stated eligibility criteria, sorted UNCERTAIN → EXCLUDE → INCLUDE → CONFIRM-INCLUDE. The reviewer must confirm or overturn every one against the title, abstract and, if needed, full text. Methods wording:

> "Round 3 adjudication was performed by the first reviewer with AI-assisted pre-screening ({model name and version}). The AI was prompted with the prespecified PECOS criteria and produced a suggestion plus brief justification for each record; the first reviewer independently confirmed or overturned every suggestion. AI suggestions were not used as final inclusion decisions."

**Round 4** (full text): two independent reviewers, full-text codes, κ, consensus or third reviewer. Flag comparative studies for priority extraction.

### Agreement statistics use the independent decisions

κ describes the reviewers' decisions *before* either saw the other's. Keep a frozen copy of each reviewer's decisions as soon as both submit. Recomputing κ later on the working sheet, after people changed their minds in discussion, gives post-discussion agreement and silently inflates it.

Cohen's κ for two reviewers with include/exclude:

```text
               Reviewer 2: Inc   Reviewer 2: Exc
Reviewer 1 Inc       a                 b
Reviewer 1 Exc       c                 d          n = a+b+c+d
po = (a+d)/n
pe = [(a+b)(a+c) + (c+d)(b+d)] / n²
κ  = (po − pe) / (1 − pe)
```

If κ was not calculated, report the number of discrepant records and how they were resolved.

## Gate 3f: count reconciliation (before write-up)

Work only from raw ID lists, never from totals quoted in prose.

Define the sets:

- **A** = IDs marked INCLUDE in the full-text screening table
- **B** = IDs marked Exclude in the consensus table
- **C** = IDs added as Include-qualitative by consensus (flag-resolved additions)
- **T** = IDs in Table 1 / with an extractable 2x2 (bivariate-eligible)

Canonical totals:

- k_qualitative = |A \ B| + |C|
- k_bivariate = |T|
- k_narrative-only = k_qualitative − k_bivariate, and the explicit list (A ∪ C) \ B \ T
- k_FT-excluded = |full texts reviewed| − k_qualitative

Hard rules:

1. **List the narrative-only IDs.** A number claimed in prose that does not equal the size of the enumerated set is a FLAG.
2. **No "N → M" without ID receipts.** "k rose from 30 to 32 after consensus" must name the IDs added/removed. Without them: BLOCKER.
3. **Stage-transfer loss is a BLOCKER.** For every ID in A, check that the consensus table has a row for it. An ID missing from B because consensus said "include" is fine; an ID missing because the consensus table has **no row at all** was never adjudicated. Do not let it fall silently into narrative-only. Report narrative-only IDs in two groups: adjudicated (a decision exists) and unadjudicated (none does); only the first is legitimate.
4. **ID style.** Compare IDs exactly. `#12` vs `12`, or `Smith 2020` vs `Smith2020`, will look like a lost record: name the likely pair and ask the student to fix the style. Do not reduce IDs to their digits (`Smith2020_1` and `Smith2020_2` are different records).
5. **Decision labels** must be one decision word (Include / Exclude). Labels like "Yes - include", "No consensus", "pending" or blank cells cannot be classified: list them and ask.

Reconciliation table to fill:

| Quantity | Previous draft | Current (ID-verified) | Derivation |
|---|---|---|---|
| k_full-text | | | |
| k_FT-excluded | | | full-text EXCLUDE + consensus downgrades |
| k_qualitative | | | \|A \ B\| + \|C\| |
| k_bivariate | | | \|T\| |
| k_narrative-only | | (IDs listed) | (A ∪ C) \ B \ T |

Why this matters: reviews have reached submission with eligible studies missing that were inside their own retrieved records: one passed both screening rounds but was never entered into the consensus stage; others carried an exclusion code that contradicted the registered criteria. Every count still reconciled, because each was recomputed from a file the lost studies had already dropped out of.

## Exclusion-code validity check

Compare the codes **actually used** in the screening tables with the code legend and eligibility text in the registered protocol.

| Verdict | Severity | When it fires |
|---|---|---|
| CODE_CONTRADICTS_ELIGIBILITY | Major | A used code's reason excludes a design the protocol's eligibility text explicitly admits, on the same axis. Axes to check: **comparator** (code says "not comparative / no control group"; protocol admits single-arm, case series, uncontrolled studies) and **randomisation** (code says "not randomised / not an RCT"; protocol admits observational or non-randomised studies). |
| CODE_NOT_REGISTERED | Major | A code appears in the screening tables but not in the protocol's legend (off-protocol reason; also PRISMA item 16a drift). Only assess if a legend was found. |
| CODE_RENUMBERED | Minor | The same code appears in both but with a different meaning (no shared content words). |

Be conservative: fire CONTRADICTS only if the protocol sentence affirmatively says the design is eligible (not "single-arm studies were excluded"). If no code or reason column can be found, the verdict is NOT ASSESSED.

## PRISMA flow arithmetic and five-way consistency

Ask the student for one source-of-truth list of flow numbers:

```text
databases:        pubmed, embase, cochrane, …
other_sources_before_dedup (if a PRISMA 2009-style flow)
after_dedup
title_abstract_excluded
full_text_assessed
full_text_excluded
exclusion_reasons: {reason: count, …}
included_reports (optional)   included_k (studies)
```

Identities to check:

| Identity | Result |
|---|---|
| sum(databases) (+ other sources) ≥ after_dedup | FAIL if smaller; NOT ASSESSED if after_dedup is larger and other sources were not declared |
| full_text_assessed − full_text_excluded = included_reports | strict only if included_reports is given; versus k a mismatch is NOT ASSESSED (one study can have several reports; one report can hold several DTA cohorts) |
| included_reports ≥ included_k | NOT ASSESSED (read it) if fewer reports than studies |
| sum(exclusion_reasons) = full_text_excluded | FAIL if smaller (some report has no reason); NOT ASSESSED if larger (several reasons per report) |

Optional PRISMA 2020 report-level counts, if the student has them:

- records_screened − title_abstract_excluded = reports_sought
- reports_sought − reports_not_retrieved = reports_assessed
- reports_assessed − reports_excluded + other_reports_included = reports_included
- reasons sum = reports_excluded (above it: NOT ASSESSED)
- studies_included ≤ reports_included (above it: NOT ASSESSED)

Not checkable from these numbers: after_dedup → full_text_assessed (records removed before screening by automation tools have no field).

**Five surfaces** that must show the same numbers: (1) the original search exports, (2) the screening flow summary, (3) Methods text, (4) Results text, (5) the Figure 1 (PRISMA diagram) caption and the diagram. Fix the prose first, then draw the diagram. In prose, finding the right number does not prove it refers to the right thing ("12 studies" vs "12 months"): read those sentences rather than marking them OK.

PRISMA flow as Mermaid (fill only with the student's numbers):

```mermaid
flowchart TD
  A["Records from databases (n = …)<br/>PubMed … / Embase … / CENTRAL …"] --> B["Duplicates removed (n = …)"]
  B --> C["Records screened (n = …)"]
  C --> D["Excluded on title/abstract (n = …)"]
  C --> E["Full texts assessed (n = …)"]
  E --> F["Full texts excluded (n = …)<br/>reason 1 … / reason 2 …"]
  E --> G["Studies included (k = …)<br/>in meta-analysis (k = …)"]
```

## Gate 3f.5: pool lock

Once 3f passes, freeze the pool in one table. Every later count must agree with it.

```text
POOL LOCK v1
freeze_date:        YYYY-MM-DD
freeze_stage:       round 3 adjudication
screening source:   (which sheet)
AI-assisted round:  yes/no
final_pool_n:       = number of distinct IDs in include + mixed
include_count:      = length of include list
exclude_count:      = length of exclude list
mixed_count:        = length of mixed list (eligible for some outcomes only)
include_ids:        [...]
exclude_ids:        [...]
mixed_ids:          [...]
patients_total:     (arm-separable vs both-arm noted per study)
```

Self-consistency checks on the lock:

- final_pool_n equals |include ∪ mixed|; each count equals the length of its list.
- No ID in two lists.
- Optionally a fingerprint: if a code tool is available, the SHA-256 hash of the sorted ID list joined by line breaks, so any later edit is visible.

Rules:

- Never recount k from the extraction sheet at write-up time; always use final_pool_n.
- Patient and lesion totals are locked too. A study contributing only one arm to a comparison must not have its whole-cohort count added to a pooled total. A headline total that cannot be re-derived from per-study locked values is a BLOCKER.
- A change after the freeze is a formal protocol amendment: new lock version (v2), and update every document.

## Phase 4 entry check: lock vs adjudication sheet

Compare the IDs with `round3_decision` = INCLUDE (or INCLUDE_MIXED) in the adjudication sheet with include_ids ∪ mixed_ids in the lock. Report:

```text
match:              yes/no
lock_include_n:     …
sheet_include_n:    …
in_lock_not_sheet:  [IDs]
in_sheet_not_lock:  [IDs]
lock_integrity:     [any self-consistency errors]
conflicting_ids:    [IDs with two different decisions in the sheet]
```

Any difference blocks extraction. Fix by re-freezing the lock with the correct IDs (and updating downstream) or correcting a mislabelled sheet row.
