# Structure checks: logic, literature, method, experiment, abstract, title, adapt

These modules diagnose first and rewrite only on request. They never add data, results, citations or claims; missing evidence is marked `[NEEDS EVIDENCE]`.

## Contents
- [Logic](#logic)
- [Literature](#literature)
- [Method section](#method-section)
- [Experiment](#experiment)
- [Abstract](#abstract)
- [Title](#title)
- [Adapt](#adapt)
- [Reviewer view](#reviewer-view)

---

## Logic

Goal: each paragraph flows into the next, every claim has support, and the method is argued, not just described.

### Paragraph model (AXES)

| Part | Meaning | Example |
|---|---|---|
| **A**ssertion | Topic sentence with the main point | "Attention improves sequence modelling." |
| e**X**ample | Concrete evidence or data | "In our experiments, attention reached 95% accuracy." |
| **E**xplanation | Why the evidence supports the point | "The gain comes from capturing long-range dependencies." |
| **S**ignificance | Link to the larger argument or the next paragraph | "This finding motivates our architecture." |

### Transition signals

| Relation | Words |
|---|---|
| Addition | furthermore, moreover, in addition |
| Contrast | however, nevertheless, in contrast |
| Cause | therefore, consequently, as a result |
| Sequence | first, subsequently, finally |
| Example | for instance, specifically, in particular |

(Use them when the relation needs to be visible; overuse is itself an AI-tone signal, see deai.)

### Method-depth checklist
- [ ] Every claim has evidence (data, citation or reasoning).
- [ ] Each method choice is justified (why this method rather than another?).
- [ ] Limitations are acknowledged.
- [ ] Assumptions are stated.
- [ ] Reproducibility details are given (parameters, datasets, metrics).

### Common problems

| Problem | Symptom | Fix |
|---|---|---|
| Logical gap | Paragraphs not connected | A transition sentence stating the relation |
| Unsupported claim | Assertion without evidence | Add a citation, data or reasoning — from the student |
| Shallow methodology | "We adopt X" with no reason | Explain why X suits the problem |
| Hidden assumption | Preconditions not stated | State them |

Output example:
```typst
// LOGIC (Line 45) [Major] [P1]: Gap between paragraphs
// Problem: jumps from problem description straight to the solution
// Original: The data contain noise. We propose a filtering method.
// Revised:  The data contain noise, which interferes with later analysis. We therefore propose a filtering method to address it.
// Rationale: A cause-and-effect link connects the problem and the solution.

// METHOD DEPTH (Line 78) [Major] [P1]: Method choice not justified
// Original: We adopt ResNet as the backbone.
// Revised:  We adopt ResNet as the backbone because its residual connections mitigate vanishing gradients.
// Rationale: Justify the architecture by its technical property (the student confirms the reason is theirs).
```

### Section focus

| Section | Flow to check | Depth to check |
|---|---|---|
| Abstract | purpose → method → result → conclusion | Core contribution stands out |
| Introduction | problem → gap → contribution | Significance argued |
| Related Work | grouped by theme, explicit comparison | Position relative to prior work |
| Methods | steps follow logically | Each design choice argued |
| Experiments | set-up → results → analysis | Choice of metrics explained |
| Discussion | findings → implications → limitations | Boundaries acknowledged |

Best practice: one paragraph, one point; topic sentence first; complete evidence chain; explicit transitions where needed; explain *why*, not only *what*.

### Literature checks inside logic (Related Work)

| # | Check | How | Severity |
|---|---|---|---|
| A1 | Enumeration instead of themes | 3+ consecutive sentences of the form "Author (Year) proposed…" / "@key proposed…" | Major P1 |
| A2 | No synthesis | Each theme group should end with a comparing or evaluating sentence | Judgement |
| A3 | No research gap | The last ~10 lines of Related Work contain none of: gap, limitation, remains, lack, overlooked, under-explored | Major P1 |
| A4 | Citation density not funnel-shaped | Broad → focused → specific | Judgement |

### Cross-section closure (C3)
List the contribution claims in the Introduction ("we propose / we show / our contributions…"). Check the Conclusion answers them ("we have shown", "results show", "this paper proposed…"). Introduction claims with no answering language in the Conclusion → Major P1.

### Motivation thread (on request: "follow the motivation thread")
A strong paper is one problem → solution arc: each Introduction promise is tested in Results and resolved in Discussion/Conclusion.
- **Promise Map**: each Introduction promise → the Results/Experiments line that tests it, or `[NO EVIDENCE FOUND]`.
- **Closure Map**: each Introduction claim → the Discussion/Conclusion line that resolves it, or `[UNCLOSED]`.
- **Evidence without promise**: numeric Results lines that trace back to no Introduction promise.

Match by shared key terms. This is a navigation aid, not a verdict: ask the student to confirm each link.

```typst
// PROMISE MAP
// P1 "reduce memory use for long inputs" (Line 12) -> Line 140 "@tab:memory: peak memory fell from ..."
// P2 "generalise to unseen domains" (Line 15) -> [NO EVIDENCE FOUND]
// CLOSURE MAP
// C1 (Line 12) -> Line 210 "Our method reduced memory use ..."
// C2 (Line 15) -> [UNCLOSED]
```

---

## Literature

Only for the Related Work section. Goal: an analytical conversation, not a citation list.

Core checks: A1 enumeration, A2 missing comparative synthesis (trade-offs, differences, shared limitations), A3 no evidence-backed gap near the end (see table above).

**Rewrite chain**: `Consensus → Disagreement → Limitations → Gap → This paper`
1. Summarise what several papers agree on.
2. Bring out one disagreement or trade-off.
3. Isolate the remaining limitation.
4. Turn it into a gap backed by the cited evidence.
5. Connect the gap to the present paper.

**Anti-citation-stacking rules** (Introduction and Related Work):
1. At most **2 clustered citations** without discussion per sentence. "Many methods have been proposed @a @b @c @d @e." is not acceptable.
2. Every cited work earns its place with at least one of: a clause on its contribution, a comparison with another cited work, or a specific limitation that motivates this paper.
3. Prefer narrative citations ("@smith2020 showed…") for key works; keep grouped parenthetical citations for well-established facts.
4. Funnel density in the Introduction: background up to 2 clustered citations; problem statement — each citation discussed; gap — every limitation tied to a specific paper.
5. Group Related Work by method or approach, not by year; inside each group give each work's contribution and limitation and compare ("Unlike @a, @b addresses…").

Good pattern:
```typst
*Transformer-based methods.* @vaswani2017 introduced self-attention for sequence modelling.
@li2019 adapted it to time series, but their method needs $O(n^2)$ memory.
@zhou2021 reduced this to $O(n log n)$ with sparse attention, at the cost of approximation error.
```
(Citation keys in examples are illustrations; use only the student's own keys and facts.)

Boundaries: keep `@cite`, `<label>`, math intact; do not force a gap when the cited evidence is thin or contradictory; give a diagnosis and a blueprint before new prose.

---

## Method section

Check that the method reads as connected modules with clear interfaces, not a list of responsibilities.

**Edge table** — fill one row for every pair of adjacent `==` / `===` subsections before rewriting transitions:

| Upstream module | Upstream output | Connection type | Intermediate transform | Downstream use |
|---|---|---|---|---|
| `== Encoder` | `z_enc` | serial data | projection of `z_enc` | direct input to `== Decoder` |
| `== Candidate generator` | `candidates` | calibration / selection | threshold and budget filter | weighted supervision |

Each row must pass the producer → transform → consumer test; a row that cannot be filled shows a missing interface in the text.

| Code | Check | Severity |
|---|---|---|
| M-HEADING | In a run of 3+ run-in headings (`*Input contract.*` style), 2+ open with an announcement ("This module is used to / aims to / is responsible for / serves to…", "We now introduce the … module") | Minor P2 — lead with the active constraint and the upstream/downstream interface |
| M-SEQWORD | A subsection opens with a sequence word only ("Next, we…", "Then, this section…", "Subsequently, we…") and no causal or constraint signal (therefore, thus, however, to address, due to, because, since, remaining) | Info P3 — open with the upstream output, the remaining constraint, or the needed capability |
| M-EQUATION | A labelled display equation (`$ ... $ <eq:x>`) has no "where" gloss within the next 3 non-empty lines | Minor P2 — explain new symbols and the output's meaning, then its downstream use |

Typst forms: subsection `== Encoder`; run-in heading `*Input contract.*` followed by prose that carries the interface; labelled equation `$ ... $ <eq:aligned>` followed by "where $x$ denotes…".

---

## Experiment

Two jobs: (1) turn the student's results (pasted data or draft) into an analysis paragraph; (2) check the Discussion and Conclusion.

### Writing an analysis paragraph
- **Data truth**: every statement comes from the student's numbers. No invented data, exaggerated gains or invented phenomena. If there is no clear advantage, say so plainly.
- **Analysis, not a list of numbers**: compare and describe trends. Cover, where data exist: effectiveness against baselines, parameter sensitivity, performance–efficiency trade-off, ablation contributions.
- **Statistics**: if variance, standard deviation or several runs are given, mention significance or confidence intervals; otherwise do not claim significance.
- **Format**: start each point with a bold run-in summary in Typst strong emphasis `*Core Conclusion.*` (single asterisks are bold in Typst; `**…**` is not), then a flowing paragraph in the same paragraph. No bullet lists. No other bold or italics inside sentences. Math as `$...$`. One blank line between points.
- **Tone**: objective ("outperforms", "achieves a relative gain of X%", "performs consistently across settings"); no "crushes", "far exceeds", "huge jump"; avoid filler such as "demonstrates robust performance".
- **Tense**: present for general conclusions and model capabilities; past for completed procedures.
- **Output**: Part 1, the Typst code only; Part 2, a plain-language explanation (or a translation into the student's first language if they want one) so they can check accuracy.

Example shape (numbers are placeholders for the student's own):
```typst
*Accuracy Gains Concentrate on Long Inputs.* On the long-sequence split, our model reached X% accuracy, a relative gain of Y% over the strongest baseline @tab:main, whereas on short inputs the two were within Z points. ...
```

### Discussion and conclusion checks

| # | Check | Rule | Severity |
|---|---|---|---|
| B3 | Discussion explains, not repeats | Share of Discussion lines with attribution markers (because, due to, mechanism, explains, stems from, driven by, suggests that, indicates that) below 15% | Major P1 |
| B3b | Each mechanism has its own evidence | For every mechanism kept, point to a visible metric, figure, ablation, controlled comparison, citation or discriminating test. Two or more mechanisms without per-mechanism support followed by "the current data cannot verify these" = defensive speculative explanation; say the mechanism is undetermined instead | Judgement |
| B4 | Results echo the literature | At least one `@key` cited in Related Work reappears in the Discussion; zero overlap | Major P1 |
| B5 | Conclusion complete | Core findings ("we have shown", "results show", "findings indicate") — missing: Minor P2. Implications ("enables", "paves the way", "contributes to", "potential for") — missing: Minor P2. Limitations ("limitation", "future work", "remain", "challenge", "further research") — missing: Major P1 | as stated |

---

## Abstract

Find the abstract in `#abstract[...]`, in `abstract: [...]` inside `#show: ieee.with(...)` or another template, or under a `= Abstract` heading (`= 摘要` in Chinese papers).

### Five elements

| Element | Purpose | Markers (English) | Markers (Chinese, glossed) | Strong when |
|---|---|---|---|---|
| Background | Context and gap | however, remains unclear, limited research, growing interest, challenge, gap, despite, little is known | "however", "remains unclear", "insufficient research", "challenge", "gap", "despite" | Goes from broad context to a specific gap in 1–2 sentences |
| Objective | What this study answers | this study aims, we investigate, the purpose of, this paper presents, we propose, our goal, in this work, we address | "this paper aims to", "this study explores", "this paper proposes", "research purpose" | Specific and testable, not "we study X" |
| Methods | Approach, data, tools | using, dataset, participants, method, approach, framework, model, algorithm, collected, trained, evaluated, sample, experiment | "adopt", "method", "dataset", "sample", "model", "algorithm", "experiment", "training", "evaluation" | Names the technique, data source or set-up |
| Results | Key findings | results show, achieved, outperforms, accuracy, improved, reduced, found that, numbers, percentages, p-values | "results show", "reached", "better than", "accuracy", "improved", "reduced", "found" | Contains at least one number; without a number it is **VAGUE** |
| Conclusion | Contribution, implications | our findings suggest, contributes to, implications, enables, provides, advances, potential | "provides … for", "helps", "has … significance", "can be used for" | Goes beyond repeating the results |

Each element is **PRESENT** ✅, **VAGUE** ⚠️ or **MISSING** ❌, with the quoted evidence.

### Length limits

| Context | Limit |
|---|---|
| Default English | 150–250 words |
| Default Chinese | 200–300 characters |
| IEEE conference | 150–200 words |
| ACM conference | 150–250 words |
| NeurIPS / ICML | ≤ 200 words (strict) |
| Chinese thesis | 300–500 characters |

The venue's own limit wins.

### Common defects
Missing background (starts with "We propose…") → add one sentence of context. Vague objective → state the question. No methods → add the core technique and data. Data-free results ("performs well") → add the key metric from the paper. Echo conclusion → add an implication.

A five-sentence pattern that works for many papers: (1) what you achieved; (2) why it is hard and important; (3) how, with the field's keywords; (4) what evidence; (5) the most important number. Delete generic openings ("Large language models have achieved remarkable success…").

### Output
```
Background:  ✅ PRESENT  — "Despite growing interest in X, the impact of Y remains unclear."
Objective:   ⚠️ VAGUE    — "This paper studies X." → state the research question
Methods:     ✅ PRESENT  — "We propose a framework based on Z, evaluated on dataset W."
Results:     ❌ MISSING  — no quantitative finding → add the key metric from your results
Conclusion:  ⚠️ VAGUE    — repeats the results → add the practical significance
Length:      231 words (limit 150–250) ✅
```
If the student asks for a polished version, mark every change `[ADDED: …]` or `[REVISED: …]`; never add results or claims that are not in the paper; keep citations, labels and math.

---

## Title

### Scoring (0–100)

| Criterion | Points | Rule |
|---|---|---|
| Concision | 25 | Minus 10 per filler phrase: "A Study of", "Research on", "Novel", "New", "Improved", "Enhanced", "Based on", "Using", "Utilizing" (Chinese: "research on…", "exploration of…", "new-type", "improved", "based on…") |
| Searchability | 30 | English: 2+ key technical terms in the first 65 characters = 30, one = 20, none = 10. Chinese: method and problem keywords both in the first 20 characters = 30, one = 20, none = 10 |
| Length | 15 | English 10–15 words = 15, 8–20 = 10, otherwise 5. Chinese 15–25 characters = 15, 10–30 = 10, otherwise 5 |
| Specificity | 20 | No generic word (method, approach, system, model, algorithm) = 20, one = 15, two or more = 10 |
| Conventions | 10 | No obscure acronyms = 10, otherwise 5. Fine: AI, ML, DL, LSTM, GRU, CNN, IoT, 5G, GPS, DNA, RNA, MRI. Avoid: lab-specific or non-standard abbreviations, uncommon chemical formulas |

Score by hand and show the breakdown.

### Generating candidates
1. From the abstract and introduction, pull out: the problem, the method, the application domain, the main result (optional).
2. Pick 3–5 keywords (method, problem, domain).
3. Use a template: **Method for Problem** ("Transformer for Time Series Forecasting"); **Method: Problem in Domain** ("Graph Neural Networks: Fault Detection in Industrial Systems"); **Problem via Method** ("Time Series Forecasting via Attention Mechanisms"); **Method + Key Feature** ("Lightweight Transformer for Real-Time Detection").
4. Give 3–5 candidates: method-focused, problem-focused, application-focused, balanced (usually recommended), concise.
5. Score each; the student chooses.

Placement: most important words (method + problem) first; do not start with "A", "An", "The"; nouns and technical terms rather than verbs and adjectives.

Good vs bad: "Attention-Based LSTM for Multivariate Time Series Prediction" vs "An Improved LSTM Model Using Attention Mechanism for Prediction".

### Venue habits
IEEE Transactions: Title Case, 10–15 words, no formulas with subscripts. ACM: colon subtitles acceptable, 8–12 words. Springer: descriptive, up to 20 words. NeurIPS/ICML: short (8–12 words), method name prominent.

### Output
```typst
// ============================================================
// TITLE OPTIMIZATION REPORT
// ============================================================
// Current Title: "A Novel Study on Time Series Forecasting Using Deep Learning"
// Quality Score: 75/100 (concision 0, searchability 30, length 15, specificity 20, conventions 10)
//
// Issues Detected:
// 1. [Critical] Filler words: "Novel", "Study on", "Using"
// 2. [Major] [Judgement] Method too broad ("Deep Learning"): name the actual model
//
// Recommended Titles (Ranked):
// 1. "Transformer-Based Time Series Forecasting for Industrial Control" [Score: 95/100; 8 words, length 10/15]
// 2. "Attention Mechanisms for Multivariate Time Series Prediction" [Score: 90/100; 7 words, length 5/15]
//
// Suggested Typst Update:
// #align(center)[#text(size: 18pt, weight: "bold")[Transformer-Based Time Series Forecasting for Industrial Control]]
// ============================================================
```
For a template (`#show: ieee.with(title: [...])`) change only the `title:` argument. A Chinese paper may show the Chinese title with the English title below it in a smaller size and a Latin font.

Candidates must describe what the paper actually does; never put a method, domain or result in a title that the paper does not support.

---

## Adapt

Moves a paper from one venue to another without changing its substance.

1. **Identify source and target.** Source: the template `#import` / `#show` line, or the `#set page/text` rules. Target: the student names it; a pasted author guide outranks everything. If the target is unknown, ask for its guidelines rather than guessing.
2. **Diff checklist** across five dimensions:
   - References: citation style (`style:` in `#bibliography`), et al. threshold, DOI expectations.
   - Abstract: word limit, structured or not, number and format of keywords.
   - Numbers and units: see [language-checks.md](language-checks.md#numbers-and-units).
   - Figures and tables: caption case, caption position, resolution, colour vs greyscale, table style.
   - Layout: margins, columns, spacing, font and size, header/footer, page numbering, page limit.
3. **Apply** the source changes Claude can make (bibliography style switch, `#set` rules, caption style, number formatting; flag abstracts over the limit rather than cutting content) and mark each with `// [ADAPTED: reason]`.
4. **Output** (a) the adapted source and (b) a manual checklist:

```markdown
## Manual adaptation checklist
### Page layout
- [ ] Margins [X] · Columns [1/2] · Line spacing [..] · Font [..] · Size [..]
### Figures
- [ ] Resolution [min DPI] · Greyscale if required · Placement
### Tables
- [ ] Style matches venue · Caption position
### Other
- [ ] Page numbers · Running header · Supplementary limits · Total pages [N max]
```

Never alter arguments, data, method or conclusions; flag any guideline that is ambiguous for the student to check. Venue-to-venue notes are in [typst-checks.md](typst-checks.md#venue-settings).

---

## Reviewer view

Useful when the student asks "is it ready?" — a summary they can act on, not a score prediction.

| Criterion | Reviewers look for | Typical deductions |
|---|---|---|
| Quality | Sound methods, supported claims | Flawed proofs, missing baselines, unfair comparisons |
| Clarity | Clear writing, reproducible | Ambiguous notation, missing details |
| Significance | Advances understanding | Incremental, narrow |
| Originality | New insight (not necessarily a new method) | Known results, obvious extensions |

Reading order of most reviewers: title → abstract → introduction → figures → (maybe) the rest. So the abstract, introduction and Figure 1 deserve as much care as everything else combined. The contribution should fit in one sentence, with 2–4 verifiable contribution bullets in the introduction.

Things that often move a borderline paper up: a limitations section that pre-empts obvious criticism, one more strong baseline or ablation, a sharper contribution statement, reproducibility details.

For a rebuttal: acknowledge the concern fairly, agree where possible, show what changed (new table, new section), then answer disagreements with evidence; never argue that the reviewer is wrong or promise future work instead of results.
