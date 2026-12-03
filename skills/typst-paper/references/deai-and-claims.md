# De-AI editing and the over-claim guard

`deai` reduces the habits that make academic text sound machine-written (empty praise, template phrases, mechanical rhythm) while keeping every fact, claim and Typst anchor. It is about writing quality: it does not detect AI authorship and never promises a score on any detector.

## Contents
- [Inputs](#inputs)
- [Humanization contract](#humanization-contract)
- [Rule scan (counts and patterns)](#rule-scan-counts-and-patterns)
- [Trace types and fixes](#trace-types-and-fixes)
- [Judgement clusters (H-*)](#judgement-clusters-h-)
- [Structural traces](#structural-traces)
- [Section guidelines](#section-guidelines)
- [Output format](#output-format)
- [Over-claim guard](#over-claim-guard)

---

## Inputs

Ask, one at a time if missing: (1) which **section** the text is from (Abstract, Introduction, Related Work, Methods, Experiments/Results, Discussion, Conclusion); (2) the **source** pasted with its original line breaks; (3) the **tier** if the student cares (light / medium / heavy; default medium).

## Humanization contract

1. **Protect** first: `@cite`, `<label>`, `$math$`, `#set`, `#show`, `#let`, custom functions, markup (`*bold*`, `_italic_`, `` `code` ``), source layout, and the protected tokens in [language-checks.md](language-checks.md#protected-tokens).
2. **Extract the academic payload**: facts and evidence (data, settings, figures, metrics), the author's stance (conclusions, method choices, uncertainty, limitations), the logic (role of each paragraph, claim–evidence links), and the boundaries (conditions, assumptions, missing evidence).
3. Only then remove the rhetorical shells.
4. **Default output is diagnosis**: findings, a risk summary, or a rewrite blueprint. Give rewritten prose only when the student asks for it.
5. **Never add** facts, data, conclusions, metrics, experimental settings or citations. Where support is missing, write `[PENDING VERIFICATION]` and say what evidence is needed.
6. Only visible prose and heading text may change.

## Rule scan (counts and patterns)

These were the script's mechanical checks; apply them by reading (or with a code tool if available). All are low-confidence signals, tagged `[Rule]`.

### Overused terms (per document)
Flag a word when its count **exceeds** the cap:

| Word | Cap | Word | Cap | Word | Cap |
|---|---|---|---|---|---|
| significant | 5 | important | 5 | moreover | 3 |
| comprehensive | 3 | various | 5 | notably | 3 |
| effective | 5 | several | 5 | remarkable / remarkably | 3 each |
| novel | 4 | numerous | 3 | obvious / obviously | 3 each |
| robust | 4 | furthermore | 3 | clearly | 4 |

Chinese papers (word, meaning, cap): 首先 "first" 4 · 其次 "second" 4 · 然而 "however" 5 · 因此 "therefore" 6 · 显然 "obviously" 3 · 显著 "significant" 5 · 全面 "comprehensive" 3 · 深入 "in-depth" 3 · 重要 "important" 5 · 关键 "key" 5 · 核心 "core" 4.

**Tier scaling**: light = caps × 1.5 (fewer flags); medium = as listed; heavy = caps × 0.6 (more flags).

### Other rule checks

| Check | Rule | Dimension |
|---|---|---|
| Repeated openings | 3 consecutive paragraphs starting with the same first 8 characters ("Furtherm…") | D2 |
| Throat-clearing openers | Paragraph or sentence starting "In order to better", "In this section/paper/work, we", "It is worth noting/mentioning that", "It should be noted that", "As mentioned/stated/discussed earlier/before/above", "Notably,", "Furthermore,", "Moreover,", "In summary,", "To summarize,"; in Chinese papers the equivalents ("to sum up", "all in all", "it can be seen that", "it is worth pointing out that", "it needs to be noted that", "it is not hard to see", "as everyone knows", "first," / "second," as openers). More than 1 per document is flagged | D2 |
| Em dashes | More than 5 per document (light: 8, heavy: 3) | D2 |
| Exclamation marks | Any in the body text | D2 |
| Low information density | A passage with 2+ boilerplate phrases (empty phrases, vague quantifiers, template expressions, filler connectors) and **no** evidence marker (no `@cite`, no number) | D3 |
| Uniform sentence length | Tier light/heavy only, at least 5 sentences in the section: coefficient of variation (standard deviation ÷ mean of sentence lengths, counting English words or Chinese characters) below 0.30 (light 0.21, heavy 0.42) means a monotonous rhythm | D1 |
| Over-claim phrases | "caused by", "determines", "proves that" → soften causal; "for the first time", "unprecedented" → qualify novelty; "universally", "in all cases", "in every case" → bound the scope; "will revolutionize" → hedge the application | D5 |
| Tense signals | In Methods/Experiments/Results: present-tense reporting verbs "shows, reveals, demonstrates, indicates, presents, confirms, achieves, outperforms" → usually past tense. Skip when the subject is a figure, table or equation, a software capability, or a definition | — |

**Dimensions** (when a tier is chosen, tag each finding and add one teaching sentence):
- **D1 sentence-length variation**: human prose mixes short and long sentences; an even cadence reads as generated.
- **D2 paragraph structure**: repeated openings, boilerplate leads and heavy em dashes signal templated prose.
- **D3 information density**: long passages with little evidence look padded; add concrete methods, numbers, comparisons (from the paper only).
- **D4 connector frequency**: over-frequent connectors (furthermore, moreover, therefore) are a strong tell.
- **D5 term–context fit**: generic praise words detached from specifics are the most common fingerprint.

A rough "trace density" for the summary = number of findings ÷ number of lines × 100. Present it as a readability signal, never as an AI probability.

## Trace types and fixes

| Type | Examples | Problem | Fix |
|---|---|---|---|
| Empty phrases | significant improvement, comprehensive analysis, effective solution, important contribution, robust performance, novel approach | No specifics | The paper's own metric and number ("reduces error by X%"), the list of what was analysed, the condition ("maintains accuracy under Y"), what exactly is new ("extends X by introducing Y") |
| Over-confidence | obviously, clearly, necessarily, completely, undoubtedly, always, never | Absolute without evidence | "the results indicate", "under these conditions", "consistently in our experiments", "rarely observed" — choose by the evidence (over-claim guard) |
| Mechanical parallelism | "fast, accurate, and efficient" with nothing behind it | No substance | State the measured properties: "processes 1000 samples/s with 95% accuracy" (only with the paper's numbers) |
| Vague quantification | many studies, numerous experiments, substantial gain, the majority | No number or source | "three recent studies @a @b @c", "experiments on X datasets", "78% of cases" |
| Template expressions | "In recent years…", "With the rapid development of…", "more and more", "plays an important role", "X is an important problem with wide applications" | Could open any paper | Start with the specific problem; "since [year]", "increasingly", "enables / is critical for", applications with citations |
| Empty contrast shell | "not merely A but B" (Chinese: "not A but B") | No comparison axis, baseline or evidence | Keep only if it names the baseline, criterion and evidence |
| Fake insight marker | "the real problem is", "essentially", "the key is" | A signal phrase instead of a supported judgement | Delete the marker; state the evidence-backed claim |
| Lecture colon | "The conclusion is:", "My conclusion is:" | Classroom tone | A normal academic sentence |
| Vague referent | "this shows", "these things", "factors" | Unclear subject | Name the object, method, mechanism, result or limitation |
| Vague comparative | "more suitable", "more natural" | No baseline or criterion | Name both |
| Tense signals | "shows / presents" in Methods/Results | Past tense expected | See [language-checks.md](language-checks.md#tense-by-section) |
| Over-claims | caused by, for the first time, universally | Exceeds evidence | Over-claim guard below |

Rewriting techniques allowed: split long sentences (English > 50 words, Chinese > 50 characters); reorder words naturally; replace empty statements with the paper's specific claims; delete redundant phrases; add a missing subject (without new facts).

Quick replacements: significant improvement → [the paper's metric + number]; comprehensive study → "analyse X, Y, Z"; clearly/obviously → "the results indicate"; many studies → "[number] studies [citations]"; in recent years → "since [year]"; more and more → "increasingly"; play an important role → "enables / is critical for".

## Judgement clusters (H-*)

These need reading, not word lists; tag them `[Judgement]`. Before classifying, note for the span: the rhetorical move, the claim, its local evidence anchor, its scope and certainty, and the protected units.

| Cluster | Flag when | Keep when | Repair |
|---|---|---|---|
| **H-ING** unsupported analytical tail | A trailing "…, highlighting / ensuring / demonstrating …" adds significance, cause or scope the evidence does not support | It restates a reported metric or has a local figure, analysis or citation | Remove the unearned inference, bind it to visible evidence, or mark it as a testable hypothesis |
| **H-PROMO** promotional evaluation | "groundbreaking", "transformative", "important" without an observable property, comparator, condition or citation | The property and evidence are local and bounded | State the property and anchor, or mark `[PENDING VERIFICATION]`; never supply a number or source |
| **H-ATTR** vague attribution | "experts argue", "studies show" with no source | Author named, citation resolves, claim bounded | Name and cite the source (from the student), or recast as the paper's own bounded claim |
| **H-PRED** indirect predication | "serves as", "represents", "marks" only lengthen a simple verb ("Table 2 serves as a presentation of the results" → "Table 2 presents the results") | The predicate is a precise relation (mapping, proxy, representation) | Simplify only if relation and certainty stay the same |
| **H-TERM** synonym cycling | One entity gets several undeclared names in a short span | A defined subtype or alternate label | Use the author's canonical term consistently |
| **H-SCOPE** manufactured breadth | "from X to Y", item counts or symmetry imply more coverage than the evidence | The range is exact and every item real | Narrow the scope; never add or delete items to break a rule of three |
| **H-OUTLOOK** empty recovery ending | A limitation followed by a generic positive rebound | It returns to a supported result, a concrete future test, or an honest limit | Delete the slogan or state an evidence-supported conclusion; keep adverse results and honest hedges |

**Defensive speculative explanation** (distinct from H-OUTLOOK): a result followed by two or more specific mechanisms without per-mechanism evidence, then a final caveat that the data cannot verify any of them. Fix: state the observation first; keep only mechanisms tied to a visible metric, figure, ablation, controlled comparison, citation or discriminating test; if none distinguishes them, say "the mechanism remains undetermined" and move testable alternatives to future work. "May", "could" or "results suggest" calibrate wording; they do not supply evidence. If both apply to one span, report one finding (the defensive explanation is primary).

## Structural traces

Judge by reading the whole draft:
1. **Over-symmetric IMRAD** (Introduction–Methods–Results–Discussion): every section padded to the same shape (introduction always 4 paragraphs, discussion always recap + compare + implication + limitation).
2. **Declarative scaffolding transitions**: "Having established X, we next turn to Y." Real writing enters the next topic directly.
3. **Stance-less discussion**: pros and cons listed but nothing concluded. If the evidence distinguishes the alternatives, say which is more plausible and why; if not, say it is undetermined.
4. **Uniform paragraph length**: most paragraphs 5–7 sentences. Real cadence varies.
5. **Defensive speculative explanation** (above).

Fix: merge thin paragraphs, split overloaded ones, delete announced transitions. Changing paragraph order needs the student's `restructure` permission.

## Section guidelines

| Section | Focus | Constraint | Typical trap → better (using the paper's own numbers) |
|---|---|---|---|
| Abstract | Purpose → method → key results with numbers → conclusion | No generic contribution claims | "Experimental results show significant improvements." → "On dataset X, our method reduces MAE by 12% compared with the baseline." |
| Introduction | Importance → gap → verifiable contributions → organisation | Restrained wording; no "novel/first/state-of-the-art" without evidence | "However, existing methods have limitations." → "However, existing methods fail to capture long-term dependencies in noisy data @a @b." |
| Related Work | Group by approach; concrete differences | Specific comparison, no vague praise | "Our method is different from them." → "Unlike @a @b, our method incorporates…" |
| Methods | Reproducibility: procedure, parameters, metric definitions | Implementation details; how well it works belongs in Results | "We use a neural network. It is very powerful." → "We use a 3-layer LSTM with 256 hidden units." |
| Results | Facts and numbers only | Do not explain causes here | "The results demonstrate the effectiveness of our method." → "@tab:results shows the lowest MAE on 4 of 5 datasets." |
| Discussion | Mechanisms, boundaries, failures, limitations | Critical analysis tied to evidence | "Our method has no limitations." → "Our method needs more training time (2.3 h vs 1.5 h)." |
| Conclusion | Answer the research question | No new experiments or claims; specific future work | "In the future, we will continue to improve our method." → "Future work will extend the method to multivariate series with missing data." |

## Output format

Summary first (section, tier, number of findings by dimension, trace density), then a table of findings (line, type, evidence, suggested fix), then — only if prose was requested — one block per edited passage:

```typst
// ============================================================
// DE-AI EDITING (Line 23 - Introduction)
// ============================================================
// Original: This method achieves significant performance improvement.
// Revised:  The proposed method improves performance in the experiments.
//
// Changes:
// 1. Removed empty phrase: "significant"
// 2. Kept the original claim; no metric added
//
// Changed: empty intensifier removed
// Protected: claim, scope
// Meaning-Check: NEEDS-REVIEW
// Risk-Flags: none
//
// ⚠️ [PENDING VERIFICATION]: add the specific metric from your results
// ============================================================
```

Change categories: (1) removed empty phrase, (2) added specificity (from the paper), (3) split long sentence, (4) reordered structure, (5) downgraded claim (only when the evidence requires it, reported as an over-claim finding), (6) deleted redundancy, (7) added subject, (8) fixed template expression.

**Fidelity audit after any rewrite**: check that no protected item disappeared or appeared; certainty did not rise or fall; scope did not widen or narrow; no hedge was added just to remove a shell. Flag a fall as `understatement`, a rise as `overstatement`.

If the student shares a sample of their own writing, it may calibrate rhythm and tone, but never overrides terminology, evidence, claim strength or scope. Without one, do not invent personality, opinions, humour or first person.

---

## Over-claim guard

Goal: wording that matches the evidence. Strong evidence earns strong wording; weak evidence gets weak wording. First decide whether the visible evidence supports the claim at all; then choose the wording.

### Certainty ladder (strongest → weakest)
```
demonstrate / prove                        <- intervention + controlled experiment
reveal / identify / find                   <- strong effect, several methods or replicated
indicate / suggest                         <- significant but single method
support / be consistent with               <- trend, agrees with prior work
may indicate / could suggest / appear to   <- marginal or predictive
hint at / point toward                     <- very weak signal or hypothesis
```

### Substitution tables

| Kind | Over-claim → conservative |
|---|---|
| **Causal** (correlation stated as causation) | caused by → associated with / linked to; drives → contributes to; determines → influences; responsible for → implicated in; results in → is followed by / co-occurs with; proves that → indicates / provides evidence that. Causal wording is fine only with a controlled intervention (ablation, randomised assignment, A/B test), an instrumental-variable design, or an established mechanism the data reproduce |
| **Novelty** | the first to → to our knowledge, among the first to; novel (self-labelled) → say what is new; unprecedented → substantial / notable; previously unknown → not extensively studied |
| **Universality** | always / never → generally / rarely; in all cases → in the cases studied; universally → across the benchmarks evaluated; any dataset → the datasets sampled |
| **Effect size** | strong improvement → reduces error by X%; large effect → β = X.XX (95% CI …); significant gain → improved from X to Y (p = …); robust → consistent across N runs. If the number carries the weight, drop the adjective |
| **Temporal** | X drove the change → the change is consistent with X; occurred at time T → estimates suggest about T |
| **Application** | will revolutionize → has potential implications for; will be widely used → may be useful for; solves the problem of X → addresses one aspect of X; ready for deployment → a candidate approach for [setting] |
| **Comparison** | previous methods failed to → were limited by; outperforms all prior work → compares favourably with [named methods]; resolves the debate → adds evidence to one side |

Trap phrases: "Our results demonstrate X" (X causal) → "are consistent with X"; "This is the first work to…" → "To our knowledge, among the first to…"; "X plays a critical role in Y" → "X has been implicated in Y"; "These findings have important implications for…" → "These findings provide a basis for further study of…"; "X is a key driver of Y" → "X is associated with Y"; "strongly supports" → "is consistent with".

### Reverse calibration (when not to hedge)
Use strong wording when a controlled intervention gives a causal result ("demonstrate"); several methods, datasets or seeds replicate it ("robustly", naming the evidence); an established mechanism is reproduced ("confirms"); or a large effect has a strong statistic (strong wording plus the number).

### Self-check after a paragraph
- [ ] "first" / "novel": was the literature actually searched, or should it say "to our knowledge"?
- [ ] "cause" / "drive" / "determine": is there an intervention? If not, "associated with".
- [ ] "all" / "always" / "universally": is the scope limited to what was studied?
- [ ] "significant" / "strong" / "substantial": is a number attached?
- [ ] Implications not demonstrated: add "may" / "could".
- [ ] Prior work disparaged: "limited by", not "failed".

### How over-claims are reported
In rewriting modules the rewrite keeps the source's strength; the over-claim is a separate finding:
```typst
// OVERCLAIM (Line 88) [Major] [P1] [Judgement]: Causal wording without an intervention
// Original: The attention module causes the accuracy gain.
// Suggested: The accuracy gain is associated with the attention module.
// Rationale: No ablation isolates the module; if you have one, cite it (@tab:ablation) and keep "causes".
```
