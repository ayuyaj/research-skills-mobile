# Writing checks: expression, AI-style wording, claim placement, over-claiming, polishing, titles

Chinese example words are kept in quotes because the checks look for them; an English gloss follows each. Never change citations, labels, math, numbers or template commands while applying these checks (see the protected elements in SKILL.md).

## Expression (sentence level)

Two kinds of checks: **A** (the rule is clear, give a replacement) and **B** (candidate only, describe the issue and let the student decide).

| ID | What it finds | Exceptions | Kind |
|---|---|---|---|
| E-COLLOQ | Colloquial words (table below) | "特别是" (especially) is an accepted connector | A |
| E-ABSOLUTE | Absolute words: "显然" (obviously), "毫无疑问" (undoubtedly), "众所周知" (as is well known), "必然", "绝对", "完全", "最好", "最优", "肯定", "一定", "当然", "无疑" | When reporting someone else's view ("文献[N]指出…"); fixed terms like "绝对误差" (absolute error), "绝对值" | B |
| E-COLLOC | Wrong verb–object pairs: "增加效率" → "提高效率" (raise efficiency), "扩大精度" → "提高精度", "发挥问题" → "发现问题", "改进缺点" → "改正缺点" | — | A |
| E-INCOMP | Missing subject in "通过/经过/利用/借助/采用…，验证了…" (Through X, verified …) | Leaving out a subject carried over from the previous sentence is legal in Chinese — candidate only | B |
| E-PUNCT | English punctuation in Chinese sentences (or the reverse) | English phrases, all-English brackets, URLs, file names | B |
| E-NUMSPACE | Missing space between number and unit ("5kg" → "5 kg") | %, ‰, degrees, °C take no space | A |
| E-UNITFONT | Units in math typed in italics (`$5 kg$`) | Already `\mathrm{}`, `\text{}`, `\si{}` | B — report only; the student edits the math |
| E-NUMSTYLE | Wrong number style: exact values in Arabic digits, approximate values in Chinese ("几十", "数百"), ordinals "第一、第二" (not 1st) | Numbers after 图/表/式/章/节/页/第 | B |
| E-LONGSENT | Very long sentences that are hard to read | Formula, table and list lines | B |

Colloquial → academic:

| Colloquial | Academic |
|---|---|
| 很多 (a lot) | 大量、众多、若干 |
| 非常 (very) | 极为、显著、相当 |
| 特别 | 尤其、尤为 |
| 一些 (some) | 部分、若干、某些 |
| 很好 (very good) | 优异 — or better, the number |
| 我们 (we) | 本文、本研究 (this thesis / this study) — follow the school's rule on person |
| 用 / 做 / 看 / 想 / 试 (use / do / look / think / try) | 采用 / 进行、开展 / 观察、分析 / 认为、假设 / 尝试、验证 |

Connectors for real relations: progression "此外、进一步"; contrast "然而、相比之下"; cause "因此、由此可见"; examples "例如、具体而言". Word order: put the easier point first ("不仅降低了成本，而且提高了效率").

**Colons and semicolons in running text**: Chinese thesis prose should be full sentences. Avoid "label: content" shells ("结果：…；原因是：…；局限：…") and paragraphs strung together with semicolons. To rewrite: (1) protect data, citations, formulas and qualifiers; extract each clause's fact or claim; (2) decide whether a causal, contrast, condition or parallel relation is actually supported — an experiment or ablation alone does not prove cause; (3) delete the label, give each claim a real subject, split with full stops, add connectors only for confirmed relations; (4) recheck facts, strength and scope. Keep colons that genuinely introduce something ("主要研究工作如下：" — the main work is as follows), semicolons in complex parallel clauses, and punctuation required in keywords, formulas, citations and the template. Never infer AI authorship from punctuation.

Rewrites must not raise or lower claim strength ("可能" → "能够" is over-claiming, not better style). Self-weakening phrases belong to claim-forward below.

Finding format: `% EXPRESSION (location) [Minor] [P2]: E-COLLOC — Original: 该策略有效增加了模型的效率。 Suggestion: 该策略有效提高了模型的效率。`

## AI-style wording (deai)

Purpose: make the text read like careful human academic writing. This is a readability review, not a promise to pass any AI detector.

**Red lines**: protect `\cite`, `\ref`, `\label`, math and terms; zero fabrication (where a concrete number or source is needed but missing, write 【待补证】 "evidence needed" and ask the student — never invent it).

### High-priority patterns

| Pattern | Example | Fix |
|---|---|---|
| Empty adjectives | "显著提升" (significantly improved), "全面系统" (comprehensive), "重要意义" (great significance), "新颖方法" (novel method) | The specific metric or content: "MAE 降低 12%"; "分析了 X、Y、Z 三方面"; "在 X 基础上引入 Y" |
| Absolute assertions | "显而易见", "必然", "总是", "从不" | "实验结果表明" (the results show), "在本文实验条件下" (under the conditions tested), "极少观察到" |
| Vague quantifiers | "大量研究" (many studies), "多次实验", "大幅提升", "绝大多数" | "三项研究 [1-3]", "在 X、Y、Z 三个数据集上", "提升了 12%", "78% 的案例" |
| Template openings | "近年来" (in recent years), "随着科技的飞速发展" (with rapid development of technology) | Start from the concrete problem or a specific period ("自 2018 年以来") |
| Filler connectors | "值得注意的是" (it is worth noting), "需要指出的是", "不难发现", "不可否认的是", "总之", "综上所述", "众所周知", "毋庸讳言" | Delete; make the noted content the main clause; the sentence should still be complete |
| Structure shells | "不是 A，而是 B" (not A but B), "真正的问题", "本质上", "我的结论是：", "原因很简单：" | Keep only contrasts with a real comparison axis and evidence; otherwise state the claim directly |
| Vague referents and comparatives | "这些东西", "几个方向", "更自然", "更适合" | Name the object, baseline and criterion |
| Stacked citations | "许多学者对此进行了研究 [1-5]" | At most 2 citations per sentence (except background facts); each cited work gets a sentence about its contribution, method or limit; group by method, discuss differences |
| Three consecutive sentences with the same opening | "本文…本文…本文…" | Vary by content, not by synonyms |

### Pattern clusters (judgment only; one word never makes a finding)

Before judging, note the span, what rhetorical move it makes, its local evidence (metric, figure, citation), its scope and certainty, and the protected units.

| Code | Hit when | Not a hit | Fix |
|---|---|---|---|
| H-ING | A trailing clause adds meaning, cause or consequence the evidence does not support ("…，体现了…的优越性") | It restates a reported metric or has a local figure/citation | Delete the unearned inference, tie it to evidence, or turn it into a testable hypothesis |
| H-PROMO | "突破性、变革性、重要" without an observable property, comparison or citation | The evaluation sits next to its evidence and scope | Write the property and evidence; if none exist, 【待补证】 |
| H-ATTR | Vague attribution ("专家认为" — experts believe) with no resolvable source | Named source with citation | Name and cite, or make it the author's own limited statement; never invent authorities |
| H-PRED | Inflated predicates ("表 2 作为结果的展示") | The predicate expresses a real technical relation | Simplify ("表 2 展示结果") only if meaning and certainty stay |
| H-TERM | The same entity renamed several times in a short span | Explicitly defined aliases | Use the student's chosen term consistently |
| H-SCOPE | "从 X 到 Y" ranges or enumerations that claim more than the material covers | Each item is real and supported | Narrow the scope; never add or remove real items for rhythm |
| H-OUTLOOK | A limitation followed by an empty upbeat slogan | A specific future test or honest scope statement | Delete the slogan or replace with a supported conclusion |

**Structure-level signs** (read the whole section): every section filled to the same shape; announced transitions ("在确立了 X 之后，接下来转向 Y"); discussion listing pros and cons without taking a position the evidence supports; uniform paragraph length; **defensive speculative explanation** — two or more concrete mechanisms offered for a result without evidence for each, then a closing "the current data cannot verify these". Fix: state the observation, keep only mechanisms tied to evidence, or say plainly that the mechanism is not yet determined. Adding "可能" does not license unsupported mechanism lists.

**English abstract**: check tense consistency (present tense for what the thesis shows; past tense for what was done), as the school requires.

### Section guidance

- Abstract: purpose → method → key results with numbers → conclusion; no "novel", "significant", "important" without content.
- Introduction: importance (with citations) → gap (specific) → contributions (checkable; no unsupported "first", "leading", "state of the art") → organization.
- Related work: group by method or paradigm, compare technical differences, state how this thesis differs; no vague praise.

### Rating (optional)

Estimate the share of sentences with these patterns (density per 10,000 visible Chinese characters, ignoring math, citations, tables): above 70% urgent rewrite; 50–70% rewrite soon; 30–50% review and revise; below 30% light polish. This is a readability heuristic, not an AI probability.

Edit types to propose: delete empty phrases, add specifics (from the student), split long sentences, restructure, downgrade certainty, remove redundancy, add missing subjects, replace templates.

### Policy note (2025–2026, check the school's current notice)

Most Chinese universities now run AI-generated-content (AIGC) detection before thesis review; public thresholds range from about 15% to 40% (some differ by discipline, some also require disclosure of AI use). Detection results vary widely between platforms and often misjudge formula-dense or standard-citing text; several universities say the result is only a reference. The common policy line is "assistance allowed, ghost-writing forbidden". This module improves wording only; it offers nothing to evade detection, and research content, data and conclusions must be the student's own.

## Claim-forward (claims before caveats)

**One rule: claim first, scope next, each limitation once.** Change only order and wording, never content.

Not allowed: deleting unfavourable comparisons or failed settings; rewriting a technical defect as a "scope choice"; picking baselines so the thesis cannot lose; raising a verb above its evidence.

Classify each sentence: claim (what was achieved) → paragraph start; evidence (table, figure, statistic) → right after the claim; scope (positive form, "在三个室内基准上" — on three indoor benchmarks) → in or after the claim; limitation → after the claim, once, or in a "limitations" subsection; process narrative ("first we tried…") → usually out of results, into methods or an appendix.

Five-step rewrite: (1) find the claim (if none, ask the student — never invent); (2) move it before disclaimers; (3) turn negative scope into positive scope (delete the negative only if the positive carries the same information); (4) keep each caveat in one place (where the evidence is discussed and in the limitations section); (5) minimal edit, then recheck every number, comparison and caveat.

| Code | Finds |
|---|---|
| CF-DISCLAIM | Paragraph opens with a disclaimer before the claim ("本文不试图解决…" — this thesis does not attempt to…) |
| CF-CAVEAT-POS | Caveat placed before the claim ("尽管评估范围限于一个数据集，…") |
| CF-SELFWEAK | Self-weakening words on own results: "遗憾的是" (unfortunately), "仅仅", "仅能", "效果有限", "存在严重不足" → replace with the measured value ("落后理想上界 4.1 个百分点") |
| CF-HEDGE-STACK | Three or more hedges on one claim ("可能在一定程度上或许能够") → keep one, check the certainty ladder |
| CF-CLOSE-NEG | A chapter or conclusion ends on a negative verdict with no direction → add the next step, keep the verdict |
| CF-LOSS-FRAME | (judgment) Chronicle of failed attempts in results or conclusion → move alternatives to methods or appendix |

Exemptions: real evidence boundaries (removing them would invite questions about validity) stay; a negative becomes positive only if the text already supports the positive statement. Self-check: is each contribution paragraph's first sentence a claim? Is each limitation after its claim and only once? Were self-weakening words replaced by measurements? Does the last limitation in the conclusion lead to a direction? If any answer required deleting a result or caveat, undo it.

## Over-claim guard

Choose wording that matches the evidence strength; substance comes first.

Certainty ladder (strong → weak): 证明 (prove; only with substantial evidence and stated scope) → 揭示 / 发现 (reveal; strong, multi-method or replicated) → 表明 / 提示 (indicate; significant, single method) → 支持 / 与…一致 (support, consistent with; trend) → 可能表明 / 似乎 (may indicate; marginal) → 暗示 / 倾向于 (suggest; very weak signal).

| Over-claim type | Instead |
|---|---|
| Causal: 导致 (cause), 驱动, 决定, 根本原因, 证明了 | 与…相关, 影响, 可能与…有关, 提供了…的证据. An ablation's name does not grant causality; ablations with different training budgets are confounded |
| Priority: 首次 (first), 新颖的, 前所未有的 | Without a documented search, remove the priority claim or mark it to verify; say what is new instead. "据我们所知" (to our knowledge) does not replace a search |
| Universal: 总是, 在所有情况下, 任意数据集 | 通常, 在所研究的情形中, 在所评测的基准上 |
| Effect size: 大幅提升, 显著的效应, 鲁棒 | The number: "误差降低了 X%", "从 X 提升到 Y（p = …）", "在 N 次独立运行中一致" — only with recorded values; "significant" only with a test |
| Temporal: X 驱动了该变化 | 该变化与 X 一致 |
| Application: 将带来变革, 可直接落地部署, 解决了 X 问题 | 对…具有潜在意义, 为[场景]提供了候选方法, 处理了 X 的一个方面 |
| Comparison: 前人方法未能…, 优于所有已有方法 | 前人方法受限于…, 与[具体方法]相比具有优势 |

Calibration goes both ways: over-claim guard lowers wording that exceeds evidence; claim-forward raises wording that is weaker than the evidence — both use the same ladder. Checklist: every strong verb has matching evidence; every "first" is backed by a search or removed; every "significant" has a test; every application claim is either demonstrated or marked potential.

## Polish (unit by unit with drift checks)

1. **Split into units**: one subsection (depth 3, `\subsubsection`) or, without subsections, a group of paragraphs; split any unit above about 1,200 Chinese characters.
2. **Agree the goal and strength** with the student: grammar only, clarity, or coherence; minimal or moderate edits.
3. **Polish coarse to fine** within the unit: argument order, then sentences, then words.
4. **Return each unit** with the four-field contract (Changed / Protected / Meaning-Check / Risk-Flags) from SKILL.md.
5. **Drift check** (compare original and rewrite): UP-SCOPE, UP-CITE, UP-REF, UP-LABEL, UP-MATH, UP-NUM are errors that must be fixed before delivery; UP-TOKEN, UP-TERM, UP-STRENGTH are warnings to explain; UP-NEG and UP-LENGTH are notes.
6. The student accepts or rejects each unit; move to the next.

## Title and headings

### Thesis title

Score 0–100 with weights: conciseness 25, searchability (key terms a reader would search for) 30, length 15, specificity (object, problem, method) 20, compliance with school rules 10.
- Typical length 15–25 Chinese characters; the school's limit wins (template notes: thuthesis 25, pkuthss 20, national standard 20; some schools allow 35 with a subtitle).
- Remove empty frames: "关于…的研究" (a study on…), "…的探讨", "浅谈", "基于…的研究" when "研究" adds nothing.
- Avoid uncommon abbreviations, symbols, formulas; the same title everywhere it appears; English title matches.
- Offer 3 options with scores and the trade-off of each; the student chooses.

### Chapter and section headings

- At most 5 direct sections per chapter; depth at most 4 levels (school may say 3).
- Headings name object + problem + method rather than generic words ("实验结果" → "噪声条件下的定位精度对比"); body chapters should not have identical generic headings.
- No citations or formulas in headings; keep length moderate (some schools limit to about 15 characters).
- Parallel headings at the same level use parallel grammar.
