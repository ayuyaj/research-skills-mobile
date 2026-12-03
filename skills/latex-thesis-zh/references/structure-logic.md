# Structure, logic, literature review, method and results chapters, abstract, conclusion

Numbers below (character counts, citation quotas) are defaults from Chinese engineering theses. The school's rules, the template and the supervisor override them; never turn a default into a hard rule the school does not have.

## The thesis main line

A defensible thesis follows one line:

```
background → technical bottleneck / research gap → scientific question → this thesis's methods (chapter by chapter) → experimental evidence → contributions closed → limitations and outlook
```

Before editing chapters, write this line out with the student and check that every chapter advances it rather than sitting beside the others.

## Whole-thesis structure

**Front matter**: cover; originality declaration and authorization pages; Chinese abstract (often 500–1000 characters; check school) and keywords (often 3–5 or 3–8); English abstract and keywords matching the Chinese; table of contents; list of symbols and abbreviations (if needed).

**Body**:
- **Chapter 1, Introduction (绪论)**: research background and significance; state of research at home and abroad (国内外研究现状) with critical comment; bottleneck/gap; scientific question; research content and contributions; chapter arrangement.
- **Chapter 2**, one of two tracks: (a) *process/problem analysis* — the object, its process or data characteristics, the difficulties they cause, then the overall framework that maps each difficulty to a later chapter; or (b) *related work / theory* — the methods and theory the thesis builds on. The framework must come after the difficulties it answers.
- **Body chapters**: one method or system per chapter, each with an introduction, method, experiments and a chapter summary.
- **Conclusion and outlook (结论与展望)**.

**Back matter**: references; appendices (A, B, …); acknowledgements; publications and achievements during study; resume (as required).

**Numbering**: chapters "第1章" (or as template), sections 1.1, subsections 1.1.1; at most 4 levels; at most 5 direct sections per chapter; chapter titles and section titles should fit together (each section clearly part of its chapter).

**Lead-ins**: every heading that has child headings is followed by at least a short lead-in paragraph before the first child heading — never two headings in a row.

**Headings**: no formulas or symbols in headings unless unavoidable.

## Logic

### Paragraph level (AXES)

Each argumentative paragraph: **A**ssertion (topic sentence) → e**X**ample (evidence, data) → **E**xplanation (why the evidence supports the claim — only as far as it does) → **S**ignificance (link to the chapter's question; if the chapter goal is missing, say so rather than inventing one).

### Introduction chapter checks

| Code | Rule | Severity |
|---|---|---|
| L-SCI | Each scientific question is a full statement with object + problem + method, not a short noun phrase | Major / P1 |
| L-MAP | Scientific questions, research contents and contributions correspond one to one (or the text explains why not) | Major / P1 |
| L-FUN | The first paragraph funnels: field background → technical bottleneck → this thesis | Minor / P2 |
| L-DOM | A heading "国内外研究现状" (research at home and abroad) either separates domestic and foreign work or states that it is organized by theme | Info / P3 |
| C3 | Closure: introduction contributions ↔ chapters ↔ conclusion ↔ abstract say the same things | Major / P1 |

### Chapter 2 process/framework checks

| Code | Rule | Severity |
|---|---|---|
| P-FLOW | Process analysis section refers to a process flow figure | Major / P1 |
| P-DERIVE | Difficulty section names process/data characteristics and links them causally to problems (导致 causes, 使得 makes, 难以 hard to) | Major / P1 if characteristics missing, Minor / P2 if causal links missing |
| P-FRAME | Framework section has a framework figure and maps at least two method modules to later chapters ("第 3 章…") | Major / P1 |
| P-ORDER | Framework comes after the difficulties | Minor / P2 |

### Module connections inside method chapters

| Code | Finds | Severity |
|---|---|---|
| M-HEADING | Headings used instead of sentences that connect modules | Minor / P2 |
| M-SEQWORD | Section openings that only give order ("首先…接下来…") without the technical relation (input/output, dependency) | Info / P3 |
| M-EQUATION | A numbered formula with no explanation of its symbols ("式中" block) | Minor / P2 |

Useful exercise: list the subsections and fill a table "from section → to section → what passes between them (data, parameters, result)". Missing rows show missing connections.

### Chapter introductions (承上启下 — link back and lead forward)

Every chapter from 2 to before the conclusion opens with an introduction of 1–2 paragraphs, about 300–500 Chinese characters (longer if it doubles as a mini review with citations). It is not a summary and does not repeat the literature review.

Required moves:
1. **Problem**: the object's phenomenon or data property (with concrete quantities) → the technical problem and its consequence.
2. **Link back** (if the chapter depends on earlier ones): reuse an earlier result by its role, using the chapter number — "第 3、4 章构建的预测模型作为本章的适应度函数" (the prediction models of Chapters 3 and 4 serve as this chapter's fitness function). Write "第X章", not "上一章" (the previous chapter).
3. **Solution**: "针对该问题，本章提出<method>（English Full Name, ABBR），用于…".
4. **Route or payoff**: "本章首先…随后…最后验证…" and/or "为第 Y 章提供…支撑"; no section-number table of contents.

One paragraph (single problem, link back in one sentence; about 300–600 characters, 6–12 sentences) or two paragraphs (first: what the previous chapter achieved and its remaining limitation; second: this chapter's problem, core idea, advantage, route). Openings: straight to the object, a question, or the link-back sentence. Avoid repeating the general industry background and empty "具有重要意义" (of great significance) sentences.

Paragraph-role findings:

| Code | Finds |
|---|---|
| PR-INTRO-BG | Chapter introduction repeats general background without a link sentence |
| PR-INTRO-TOC | Introduction lists every section number in detail, or both a section list and a route |
| PR-LEAD-DUP | Section lead-in repeats the chapter introduction |
| PR-SUB-CHAL | Method subsection opens with a list of challenges instead of the method |
| PR-EQ-NARR | Paragraph after a formula just reads the formula aloud in words |
| PR-SUM-NEW | Chapter summary introduces new citations, formulas, figures or tables |
| CI-MOVES | Chapter introduction misses problem, solution or route |
| CI-LONG | One-paragraph introduction over about 600 characters — consider splitting at the solution sentence |

### Chapter summaries (本章小结)

Default one paragraph (unless school or supervisor want more), in this order: problem/goal → work/method → process/evidence → results/value (only what the chapter's evidence supports) → support for the thesis main line or later chapters. Cover every independent task in the chapter with its true evidence status; a task with only a design gets "构建/设计了" (built/designed), never "验证表明" (verification shows). No new citations, formulas or figures. Avoid three paragraphs of "本章首先介绍…" and numbered lists unless required.

### "Stitched papers" (P-PAPER)

Chapters that read like separate journal papers glued together — each restarting the background, using different notation and never referring to each other — are reported as Minor. Fix with link-back sentences, a common notation, and the framework mapping in Chapter 2.

## Literature review

| Check | Rule |
|---|---|
| A1 Topic clustering | Organized by theme or method family, not "Author (year) proposed…" three or more times in a row |
| A2 Critical comparison | Each cluster compares methods and states strengths and limits, not just lists them |
| A3 Gap | The review ends with the gap this thesis addresses |
| A4 Funnel | Citations narrow from broad field to the specific problem |

Argument chain inside each cluster: consensus → divergence → limitations → gap → this thesis's entry point.

Introduction citation checks (doctoral defaults; about half for master's):

| Code | Default |
|---|---|
| B1 | About 120–160 references in the thesis for a doctorate (halve for master's) — school rule wins |
| B2 | More than 3 citations in one bracket without discussion is a warning |
| B3 | The same first author cited 3 or more times in a short span — check balance |
| B4 | Recency: at least about 30% from the last 3 years and 50% from the last 5 years (check school) |
| B5 | A figure or table summarizing the state of research (method families, timeline) helps |

Each cited work gets at least one sentence on its contribution, method or limitation; prefer narrative citations ("张三等[1]提出了…") over bracket piles.

## Method chapters

- First decide the chapter type: framework/process chapter, method chapter, system/engineering chapter.
- Method chapter skeleton: introduction → problem formulation → overall framework (with a framework figure) → modules (each: input, processing, output, why this design) → experiments → summary.
- Claims about the method by evidence type: definition facts (what the formula does) need only the definition; mechanism claims need structure plus matching results; performance claims need experiments; causal claims need controlled comparisons that exclude alternatives.

## Experiments and results analysis

Per-chapter completeness checks:

| Code | Rule | Severity |
|---|---|---|
| E-DATA | Data source, sample size and split described | Major / P1 |
| E-ATTR | Enough attribution (why results happen, with evidence) — not just numbers; roughly at least 15% of analysis sentences explain | Major / P1 |
| E-REF | Experiment sections cite their tables and figures (`\ref{tab:…}`, `\ref{fig:…}`) | Major / P1 |
| E-FIG | Framework/method sections have an overall framework figure | Major / P1 |
| E-METRIC | Metrics (RMSE, MAE, R²…) defined by formula or by reference to where they are defined | Minor / P2 |
| E-PARAM | Parameter settings given (table or text) | Minor / P2 |
| E-ABL | Ablation or component analysis present | Info / P3 |
| E-ECHO | Chapter refers back to the Chapter 2 framework | Info / P3 |

False-positive red lines: do not demand ablations for a framework chapter, metrics for a pure design chapter, or causal language where evidence is only observational.

Results analysis:

| Code | Finds | Severity |
|---|---|---|
| RA-EQUIV | Claims statistical equivalence without an equivalence test or bound | Major / P1 |
| RA-CAUSAL | Causal attribution without component evidence nearby | Major / P1 (Minor if evidence exists elsewhere in the chapter) |
| RA-SECONDBEST | "Best" claimed without naming the actual second-best method and gap | Minor / P2 |
| RA-SHALLOW | Figure described by shape only ("呈上升趋势") with no numbers or metrics | Minor / P2 |
| RA-DISTVOCAB | Box plots discussed without separating median/quartile body from whiskers/outliers | Minor / P2 |
| RA-UNIVERSAL | "Better in all cases" without qualification | Info / P3 |
| RA-STAGE | Mixed names for the same data stage (selected vs generated vs raw samples) | Info / P3 |
| RA-TRANSITION | Results end without a link to the next section or chapter | Info / P3 |

Cross-surface consistency (RA-XS): the same final value must agree between table, body text, chapter summary, abstract and conclusion; same evaluation set names; two different metrics never presented as convertible. Check every number that appears in more than one place.

Evidence ladder for what results text may say:

| Evidence | May write | Verbs |
|---|---|---|
| Figure/table fact | Values and shapes directly observed | 为 (is), 低于 (lower than), 集中在 (concentrated in) |
| Structural fact | What the formula or algorithm defines | 使用, 保留, 调节 |
| Consistency explanation | Result shape matches the mechanism | 与…一致, 与…相符 |
| Component contribution | Controlled component change in the same framework | 去除后…变化 (after removing…, changes) |
| Causal attribution | Strictly controlled, equal budget, alternatives excluded | 由…带来, 主要归因于 |

Writing rules for analysis paragraphs: strictly based on given data (if no clear advantage, say "comparable" or "competitive"); compare trends against baselines, not lists of numbers; cover effectiveness, parameter sensitivity, efficiency trade-offs and ablation where data exist; mention variance or repeated runs; no bold or italics for emphasis and no `itemize` inside analysis — continuous paragraphs; variables and metrics in math mode (`$F_1$`); escape `%` and `_`.

Discussion: related work cited in the introduction should reappear when comparing results; findings → implications → limitations.

Engineering/system chapters: start from the engineering problem the research artifact meets; explain architecture by constraints; describe services by data and runtime behaviour; describe interfaces by operator tasks; separate offline replay, observation, pilot and production evidence and claim only up to the level shown; keep real fallback and failure boundaries; close with the contribution to the thesis.

## Abstract

Thesis abstract skeleton: (1) opening sentence that locates the research object (not a method); (2) pain points/challenges ("难以", "尚未", bottleneck); (3) a lead sentence ending in a colon ("主要研究工作如下："); (4) numbered work paragraphs (1)(2)(3)… each starting from its problem, using standard verbs (提出 propose, 建立 establish, 设计 design, 构建 construct, 研究 study, 采用 adopt), naming the verification (simulation, measured data, production data, field application); (5) optional closing.

| Code | Check |
|---|---|
| T-OPEN | First sentence positions the research object |
| T-PAIN | Pain point sentence present |
| T-LEAD | Lead sentence ending with "：" before the numbered paragraphs |
| T-ENUM | Numbered work paragraphs, numbering consistent |
| T-VERIFY | Verification named concretely, not "验证了有效性" |
| T-ABBR | Abbreviations defined at first use |
| T-INNOV | Innovation stated (or clear from the work paragraphs) |
| T-TOC-STYLE | Not a table-of-contents abstract ("第1章…第2章…"); background not too long |
| T-NUM-HEDGE | Numbers stated with appropriate qualifiers (约, 以上, ranges) |
| T-KW-FIRST | First keyword ≈ research object |
| T-VOICE | No "我/我们/笔者" (I/we); "本文" is fine |

Length defaults: doctoral about 900–1200 characters, master's about 500–650 (school rules, e.g. 800–1000, win). No citations, figures, tables or formulas in the abstract.

Bilingual consistency: B-ORD (same order of points), B-NUM (all numbers identical — an error if not), B-ENUM (same number of numbered items), B-LEN (English abstract not missing or much shorter); plus sentence-by-sentence meaning match. Keywords: same count and meaning in both languages.

Three-way closure: abstract work items ↔ innovation/contribution list ↔ conclusion items must match.

## Conclusion chapter

| Code | Rule |
|---|---|
| CC-TRIAD | Contains conclusions, limitations and outlook |
| CC-OPEN | Opens with one sentence summarizing the whole thesis's problem and approach |
| CC-ENUM | 3–4 numbered conclusions/contributions (matching the body chapters) |
| CC-SKELETON | Each item: 提出/建立/构建/设计 (proposed/established/built/designed) + object + effect with evidence |
| CC-QUANT | Key effects quantified where the body has numbers (copied exactly) |
| CC-VERBATIM | Not copied from chapter summaries (30% or more identical wording is a warning) |
| CC-NO-FIG | No figures, tables or citations (if the school says so) |
| CC-NEW-CONCEPT | No new concepts or results not in the body |
| CC-OUTLOOK-TRANS | A bridging sentence before the outlook ("上述不足有待后续工作…") |
| CC-OUTLOOK-EMPTY | Outlook items are concrete (what, how), not slogans |
| CC-OUTLOOK-COUNT | 2–3 outlook items, each linked to a stated limitation |

Never add results or contributions in the conclusion that the student has not shown.
