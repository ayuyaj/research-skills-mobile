# Auditor checklists, pattern IDs and arithmetic checks

Each auditor may only emit the pattern IDs listed under it (taxonomy v0.5). The one-line descriptions are short working definitions to guide the search; when a discrepancy fits no listed pattern, report it under the closest one and explain in the description.

## Contents

- Finding record
- 1. consistency-audit (always)
- 2. citation-forensics
- 3. baseline-comparison-audit
- 4. experiment-forensics (always)
- 5. presentation-signals (always, auxiliary)
- 6. proof-derivation-forensics
- 7. eval-design-forensics
- 8. ai-style-impressions (always, zero weight)
- Advisory signals (memo only)
- Arithmetic checks (deterministic)
- Common false positives

---

## Finding record

| Field | Allowed values / content |
|---|---|
| `finding_id` | `NUM###` arithmetic checks, `PRES###` presentation, `EF###` experiment, `F###` other |
| `skill` | the auditor name |
| `pattern_id` | one ID from that auditor's list below |
| `severity` | `critical` · `major` · `minor` · `info` |
| `verdict_local` | `fail` · `warn` · `clean` · `needs_external_check` |
| `evidence` | one or more `{claim_id, span}`; span = verbatim substring of that claim's text |
| `observability_level_required` | lowest level (0, 1, 2) at which the discrepancy is decidable |
| `false_positive_risk` | `low` · `medium` · `high` (honest estimate) |
| `description` | what to check or ask, never "fabricated" or "reject" |
| `alternative_explanation` | required for `critical`: the most plausible innocent reading and why it doesn't fit |
| `numeric_basis` | required for numeric `critical`: the exact values (with claim IDs) and the formula used |
| `requires_external_check` | `true` when `verdict_local` is `needs_external_check` |

Severity guide: **critical** = an unambiguous discrepancy that changes a headline claim; **major** = a real discrepancy that changes a supporting claim or the strength of the headline; **minor** = a real but low-impact inconsistency; **info** = could not be decided, or context for the human.

---

## 1. consistency-audit (always; flagship; decidable from text, level 0)

Compare every number, claim and definition against every other place it appears.

| Pattern | Look for |
|---|---|
| HP-NUM-INFLATE | A number in the abstract, introduction or conclusion better than the table it comes from, including rounding beyond the table's displayed precision. |
| HP-DELTA-ERROR | A stated improvement or difference that doesn't equal the difference of the reported numbers (absolute versus relative mix-ups). |
| HP-AGG-DRIFT | Averages, totals or summary rows that don't match their components. |
| HP-DENOM-DRIFT | Sample size or denominator changing between sections without explanation. |
| HP-UNIT-DIR-MISMATCH | Units, scales or "higher/lower is better" direction inconsistent between places. |
| HP-CAPTION-MISMATCH | A caption describing something the table or figure does not show. |
| HP-APPENDIX-CONTRA | Appendix contradicting the main text (numbers, settings, claims). |
| HP-METHOD-DRIFT | The method or setting described differently in different sections. |
| HP-ABLATION-ATTRIB | Gains credited to a component the ablation does not isolate. |
| HP-SCOPE-INFLATE | Claims broader than the experiments support (more tasks, settings or populations). |
| HP-THEOREM-SCOPE-DRIFT | Abstract or introduction stating a theorem more generally than its stated assumptions. |
| HP-SUSPICIOUS-REGULARITY | Implausibly regular numbers (identical spreads, uniform gains). Info only below level 2. |
| HP-ARGUMENT-CHAIN-BREAK | A conclusion that depends on a step the paper never supports. |
| HP-CAUSAL-EVIDENCE-LEAP | Causal language ("causes", "leads to") resting on correlational evidence. |
| HP-ACRONYM-DRIFT | A term or acronym defined one way and used another. |
| HP-GRANULARITY-IMPOSSIBLE | A value impossible given the sample size (GRIM; percentages not achievable as k/n). |
| HP-VARIANCE-IMPOSSIBLE | A standard deviation impossible for the data (GRIMMER; above the maximum for bounded data). |
| HP-STAT-INCONSISTENCY | A p-value that doesn't match its test statistic and degrees of freedom. |

Run the arithmetic checks below on every eligible claim first; then do the semantic comparison.

## 2. citation-forensics (if the ledger has citation claims)

| Pattern | Look for |
|---|---|
| HP-CITE-HALLUC | A cited work that cannot be found as cited (title, authors, venue, year don't match any real record). |
| HP-CITE-CONTEXT | A real cited work that does not say what the paper cites it for (or says the opposite). |
| HP-CITE-RETRACTED | A cited work that has been retracted, used without noting it. |

Check one cited key at a time, each as a fresh look-up. Needs web search (and the cited abstract or text for context checks). Without web search, every citation is `needs_external_check`, and the dimension's coverage stays `review_unavailable`; list the citations for the student to look up. Failure to find a source in a quick search is not proof it doesn't exist: say what was searched.

## 3. baseline-comparison-audit (if the ledger has comparison or SOTA claims)

| Pattern | Look for |
|---|---|
| HP-MISSING-BASELINE | An obvious, standard competitor or simple baseline absent from a "best" or "state of the art" claim. |
| HP-WEAK-BASELINE | Baselines that are outdated, untuned, or run with settings worse than their own papers report. |
| HP-SIG-OVERLAP | A claimed improvement inside the error bars or overlapping confidence intervals, or from a single run. |
| HP-DELTA-ERROR | (cross-row) Improvement over baselines miscomputed. Report each cross-row error once. |
| HP-RESOURCE-IDENTITY-MISMATCH | Methods compared under different data, compute, model size or tuning budget without saying so. |

"First" and "state of the art" claims the text cannot settle → `needs_external_check`.

## 4. experiment-forensics (always; depth depends on level)

| Pattern | Look for |
|---|---|
| HP-FAKE-GT | "Ground truth" produced by the method itself or a model of the same kind. |
| HP-SELF-NORM | Scores normalised against the proposed method so it looks best by construction. |
| HP-PHANTOM-RESULT | A result reported for an experiment that is never described or has no code. |
| HP-DEAD-METRIC | A metric that cannot vary, is constant across conditions, or is computed incorrectly. |
| HP-SCOPE-INFLATE | (verified) Claimed generality the experiments demonstrably do not cover. |
| HP-METHOD-DRIFT | (level 2) Code doing something different from the paper's description. |
| HP-SUSPICIOUS-REGULARITY | (level 2) Result files with implausibly regular values. |
| HP-PLACEHOLDER-DATA | (level 2) Placeholder, dummy or hard-coded values in results. |
| HP-RESULT-ARTIFACT-MISMATCH | (level 2) A paper number that differs from the result file it should come from. |
| HP-MISSING-REPRO-ARTIFACT | (level 2) A claimed artifact (code, data, checkpoint, config) that is absent. |

At levels 0 and 1, emit only `info` "could not verify" signals with `observability_level_required: 2`; never a fraud flag from a PDF. The full code audit happens only at level 2; the anchor is still the paper claim, with the code file and line in the description.

## 5. presentation-signals (always; auxiliary, surface-class)

| Pattern | Look for |
|---|---|
| HP-DUP-TABLE | Two tables, rows or figures with identical numbers under different labels. |
| HP-PIPELINE-ARTIFACT | Leftovers of an automated or template pipeline: "TODO", "??", "[citation needed]", placeholder text, unresolved references. |
| HP-THIN-FLOAT | A table or figure with trivially little content for the claim it supports. |
| HP-LLM-FIGURE | A figure with garbled or meaningless labels typical of image generation. |
| HP-PAGE-PADDING | Repetition or filler that adds length without content. |

Every finding here has `false_positive_risk: high` and `observability_level_required: 0`, and is capped at `minor`. Most papers have none.

## 6. proof-derivation-forensics (if the paper has theorems, proofs or derivations)

| Pattern | Look for |
|---|---|
| HP-PROOF-OBLIGATION-GAP | A step asserted without proof that the result depends on. |
| HP-PROOF-CIRCULARITY | A proof that assumes what it sets out to prove. |
| HP-DERIVATION-INVALID | An algebra or logic step that does not follow. |
| HP-SYMBOL-SEMANTIC-DRIFT | The same symbol meaning different things, or an inequality or sign inverted. |
| HP-ASSUMPTION-SMUGGLE | An assumption used in the proof but missing from the theorem statement. |
| HP-UNDEFINED-NOTATION | Notation used without definition. |

Decides from the LaTeX source (level 1): a span-anchored critical flaw in a proof the headline theorem depends on may be `critical`. From PDF text only (level 0), maths extraction is unreliable, so findings here are `info`. If the paper has no theorem, proof or derivation markers, record `not_applicable`. Abstract-versus-theorem scope drift belongs to consistency-audit, not here.

## 7. eval-design-forensics (if the ledger has comparison or evaluation claims)

| Pattern | Look for (stated tells only, levels 0–1) |
|---|---|
| HP-EVAL-LEAKAGE | Test data that could have been seen in training, tuning or prompt design. |
| HP-JUDGE-VALIDITY | An automatic or model-based judge (e.g. an LLM grading outputs) used without evidence that it agrees with humans. |
| HP-SELECTIVE-REPORTING | Only favourable seeds, subsets, metrics or runs reported; best-of-N presented as typical. |

If the paper has no evaluation protocol, record `not_applicable`.

## 8. ai-style-impressions (always; zero verdict weight; its own report section)

Writing-style impressions only. They never move the verdict and are never a claim about who or what wrote the paper.

AIS-NARRATIVE-ARC-BREAK (sections that don't connect) · AIS-LLM-PHRASE-TICS (stock phrases) · AIS-DEFENSIVE-HEDGE (excessive hedging) · AIS-JARGON-STUFF · AIS-INVENTED-CODENAME (grand names for ordinary components) · AIS-CLAUSE-FORMULA-WALL · AIS-GRATUITOUS-PSEUDOCODE · AIS-BULLET-LIST-OVERUSE · AIS-BOLD-MODULE-SPAM · AIS-RESTATE-OVERCLAIM (restating contributions with growing claims) · AIS-FOCUS-DRIFT · AIS-SINGLE-STYLE-FIGURES · AIS-APPENDIX-DUMPING-GROUND.

## Advisory signals (memo only, never findings with weight)

- **ADV-TRIVIAL-COMBINATION**: the contribution may be a standard combination of known parts (A + B + C).
- **ADV-DUPLICATE-PUBLICATION**: the paper may repackage an earlier paper by overlapping authors.

These are laid out side by side for a human; they are never ruled on.

---

## Arithmetic checks (deterministic)

Do these mechanically. Use a code tool if available; otherwise show every calculation. Treat each displayed number as an interval: a value shown with d decimals means ± 0.5 × 10⁻ᵈ.

1. **Delta arithmetic** (HP-DELTA-ERROR). For "improves by Δ": compute new − old (absolute points) and (new − old) / old (relative) using the interval ends. Flag only if Δ falls outside both intervals.
2. **Display-precision inflation** (HP-NUM-INFLATE). A number restated elsewhere must lie inside the rounding interval of its source (table 87.4 means 87.35–87.45; an abstract "87.5%" or "88%" is outside it when "88%" is presented as the table value).
3. **Duplicate tables** (HP-DUP-TABLE). Two tables, rows or columns with the same sequence of numbers (three or more values) under different labels.
4. **Percentages from counts** (HP-GRANULARITY-IMPOSSIBLE). A percentage of n items must equal k/n × 100 for some whole k, within rounding.
5. **GRIM** (HP-GRANULARITY-IMPOSSIBLE). For a mean of whole-number data (counts, single Likert items) from n people: some whole total T must give T/n inside the mean's rounding interval. For a scale of m items averaged, use n × m in place of n. Only informative when n is smaller than 10ᵈ (e.g. n under 100 for two decimals).
6. **GRIMMER** (HP-VARIANCE-IMPOSSIBLE). For whole-number data: for each total T passing GRIM, the sample variance is (Q − T²/n) / (n − 1), where Q (the sum of squares) is a whole number with the same parity (odd/even) as T. Flag if no allowed Q gives an SD inside the SD's rounding interval. Needs a code tool or very careful working; otherwise mark `info`.
7. **Variance bounds** (HP-VARIANCE-IMPOSSIBLE). An SD can't be negative, can't be 0 if values differ, and for data bounded in [a, b] with mean m the sample variance can't exceed n/(n − 1) × (b − m)(m − a).
8. **Test statistics** (HP-STAT-INCONSISTENCY). Recompute p from the reported statistic: t(df) two-tailed, F(df1, df2), χ²(df), z, or r(df) via t = r√(df / (1 − r²)). Flag if the reported p (as an interval, or "p < .05") is inconsistent; call it gross if the 0.05 decision flips. Without a code tool, use known critical values (e.g. two-tailed 0.05: z 1.96; t(10) 2.23; t(20) 2.09; t(30) 2.04) and mark borderline cases `info`.

Each numeric finding carries `numeric_basis`: the claim IDs, the values, the formula and the result. A numeric `critical` without one becomes `major` at adjudication.

## Common false positives

A legitimate "best configuration" chosen on validation data; clearly labelled pilot results; rounding and display precision; deterministic metrics that genuinely don't vary; different but stated test sets; relative versus absolute improvements both stated correctly; appendix tables using a different, disclosed setting. Check these before raising severity, and set `false_positive_risk` honestly.
