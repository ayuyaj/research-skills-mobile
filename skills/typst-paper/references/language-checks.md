# Language checks: grammar, sentences, expression, translation, protected tokens, tense, numbers

All rewrites here follow the SKILL's rewrite contract (`Changed`, `Protected`, `Meaning-Check`, `Risk-Flags`) and the edit axes (goal, strength). They never raise or lower claim strength; see [deai-and-claims.md](deai-and-claims.md#over-claim-guard).

## Contents
- [Protected tokens](#protected-tokens)
- [Grammar](#grammar)
- [Sentences](#sentences)
- [Expression](#expression)
- [Translation](#translation)
- [Tense by section](#tense-by-section)
- [Numbers and units](#numbers-and-units)
- [Clear-writing principles](#clear-writing-principles)

---

## Protected tokens

Typst syntax (`@cite`, `<label>`, `$math$`, `#set`, `#show`, `#let`, function calls, raw blocks) is never edited. The harder cases are plain words that carry facts. They fall into three tiers:

| Tier | What Claude does | Categories and examples |
|---|---|---|
| **A — always protect** | Never rewrite; list in `Protected:` | p-values (`p < 0.05`, `p<=0.01`); percentages (`92.1%`); number + unit (`3.2 GB`, `15 ms`, `2.4 GHz`, `5 kg`); identifiers ending in or containing digits (`ResNet-50`, `CIFAR-100`, `GPT-4`, `VGG16`, `TP53`); capitalised hyphenated names (`BERT-base`, `T5-small`); all-capital acronyms of 2+ letters (`SOTA`, `GPU`, `RMSE`) |
| **B — candidate** | Report a suggestion but do not apply it; `Risk-Flags: not-assessed` | Names that look like ordinary words: `Transformer`, `ImageNet`, `Adam` |
| **C — judgement** | Keep exactly as written; if a rewrite would touch one, keep the original wording and say so | Gene/protein names not in capitals (`p53`, `Shh`, `mTOR`); chemical names (`sodium dodecyl sulfate`, `2,4-D`); statistical phrases tied to a test ("significant at the 5% level") |

Protection is deliberately generous: protecting one ordinary word too many costs one polishing suggestion; failing to protect a metric silently corrupts a result.

---

## Grammar

Goal `grammar`, strength `minimal` by default. A request for concision goes to [Sentences](#sentences); a request for coherence goes to the `logic` module.

### Focus areas
1. **Subject–verb agreement**: "the data shows" → "the data show" ("data" is plural in formal academic usage); "this approach get" → "this approach gets".
2. **Articles (a/an/the)**: "we propose method" → "we propose a method"; "deep learning is popular technology" → "a popular technology".
3. **Number agreement**: "these method" → "these methods".
4. **Tense consistency**: "We proposed… The results shows" → "…The results show"; see [Tense by section](#tense-by-section).
5. **Chinglish** (English shaped by Chinese grammar):

| Pattern | Wrong | Right |
|---|---|---|
| Topic-prominent structure | "This method, its advantage is obvious." | "The advantage of this method is obvious." |
| Run-on sentence | "We propose a method it can solve the problem." | "We propose a method that can solve the problem." |
| Direct translation | "more and more" | "increasingly" |
| | "in recent years" | "recently" / "since 2020" |
| | "play an important role" | "is crucial for" / "enables" |
| | "made great progress" | "has advanced significantly" |
| | "with the development of X" | "as X advances" |

6. **Prepositions and collocations**:

| Wrong | Right |
|---|---|
| according with | according to |
| based in | based on |
| different with | different from |
| focus at | focus on |
| do an experiment | conduct / perform an experiment |
| make a conclusion | draw / reach a conclusion |
| rise a question | raise a question |

7. **Redundancy**: "completely eliminate" → "eliminate"; "past history" → "history"; "basic fundamentals" → "fundamentals"; "future prospects" → "prospects"; "advance planning" → "planning".

### Rules while fixing
- Keep the original capitalisation of the matched words: a sentence-initial "We propose method" becomes "We propose a method", not "we propose a method"; acronyms elsewhere in the line stay untouched.
- A grammar fix must not turn a hedge into an assertion ("the results may indicate" → "the results indicate" is an over-claim) and must not add a hedge that was not there.
- Mechanical rule hits use `Meaning-Check: NEEDS-REVIEW` and flags only from `none`, `not-assessed`, `lexical-substitution`, `whitespace-normalized`; `PRESERVED` only after reading the whole sentence in context.

Example:
```typst
// GRAMMAR (Line 23) [Major] [P1] [Rule]: Article missing before singular count noun
// Original: We propose method for time series forecasting.
// Revised:  We propose a method for time series forecasting.
// Rationale: "method" is a singular countable noun and needs an article.
// Changed: 1 article inserted
// Protected: none
// Meaning-Check: PRESERVED
// Risk-Flags: none
```

---

## Sentences

### Trigger
A sentence longer than **50 words** or with more than **3 clauses** (count clause markers: which, that, who, whereas, while, because, although, if, when, and verb-bearing coordinated parts). Split sentences at `.`, `!`, `?`. Count by hand on the pasted text, or with a code tool if one is available, and show the counts.

### Strategy
1. Find the main clause (subject + main verb).
2. Pull out the modifiers (relative clauses, long prepositional phrases, parentheticals).
3. Split into short sentences, each with one main idea.
4. Keep the links: repeat the key noun or use a precise connector so the logic stays visible.

### Rules
- Splitting is a structural edit. At strength `minimal`, still give the suggestion but label it `Suggested:` and say that applying it needs `moderate` strength.
- Never invent a relationship. "We did X; Y improved" must not become "Y improved because of X" (that adds a causal claim; flag `overstatement` if it happens).
- `Risk-Flags: not-assessed` is the honest default for a split until the student confirms the meaning.

Example:
```typst
// LONG SENTENCE (Line 45, 67 words, 5 clauses) [Minor] [P2] [Rule]
// Original: ...
// Suggested: ...
// Rationale: Exceeds 50 words / 3 clauses; split for readability. Applying it needs strength moderate.
// Changed: none (proposal only)
// Protected: @lee2021, 12.4%
// Meaning-Check: NEEDS-REVIEW
// Risk-Flags: not-assessed
```

---

## Expression

Makes wording more academic without changing meaning.

| Type | Items | Action |
|---|---|---|
| Safe replacements | `get` → `obtain`; `a lot of` → `many` | Apply, keeping the original's capitalisation; `Risk-Flags: lexical-substitution` |
| Candidates only | `make` ("make sure", "make use of" break if replaced), `very` ("very few" → "highly few" is wrong), `kind of` (deleting it changes "a kind of transformer") | Report as a candidate with no `Revised:` line; the student decides |
| Do **not** substitute | `use` → `employ`, `show` → `demonstrate` | "We use…" is correct academic English, and "demonstrate the effectiveness" is itself an AI-sounding pattern (see deai) |
| Informal words | "a lot of", "big", "things", "good", "stuff" | Suggest a precise word: "numerous", "substantial", "factors/components", "effective/accurate" — chosen for the meaning, not by rule |
| Absolutes and intensifiers | "obviously", "clearly", "certainly", "undoubtedly", "always", "never", "prove" (outside mathematical proof) | Report; the fix depends on the evidence (see over-claim guard) |

Protected tokens are masked before any substitution and listed in `Protected:`.

### Chinese academic wording (for Chinese papers)

| Colloquial | Academic | Meaning |
|---|---|---|
| 很多研究表明 | 大量研究表明 | "many studies show" → "a large body of research shows" |
| 效果很好 | 具有显著优势 | "works very well" → "has a clear advantage" |
| 我们使用 | 本文采用 | "we use" → "this paper adopts" |
| 可以看出 | 由此可见 | "you can see" → "it follows that" |

### Output
Comparison table:

| Original | Revised | Issue type | Rationale |
|---|---|---|---|
| We get better results. | We obtain better results. | Weak verb | "obtain" is the standard academic verb here |

Or comment blocks in the source:
```typst
// EXPRESSION (Line 23) [Minor] [P2] [Rule]: Improve academic tone
// Original: We get 92.1% accuracy on CIFAR-100.
// Revised:  We obtain 92.1% accuracy on CIFAR-100.
// Changed: 1 lexical substitution: get -> obtain
// Protected: 92.1%, CIFAR-100
// Meaning-Check: PRESERVED
// Risk-Flags: lexical-substitution

// EXPRESSION (Line 31) [Minor] [P3] [Rule]: Weak-expression candidate
// Original: Make sure the model converges.
// Candidate: "make" is context-dependent ("make sure"); not changed
// Changed: none (candidate only)
// Meaning-Check: NEEDS-REVIEW
// Risk-Flags: not-assessed
```

A rewording that strengthens a claim (`suggests` → `demonstrates`; Chinese 可能 "may" → 能够 "can") is an over-claim, not better tone.

---

## Translation

Chinese → English academic translation (the reverse works the same way).

### Steps
1. **Identify the field** and its terms (e.g. deep learning: neural network, attention, loss function; time series: forecasting, ARIMA, temporal pattern; industrial control: PID, fault detection, SCADA).
2. **Confirm a glossary** with the student before translating:

| Source term | English | Field |
|---|---|---|
| 注意力机制 | attention mechanism | DL |
| 时间序列预测 | time series forecasting | TS |

3. **Translate with notes**:
```typst
// Source: 本文提出了一种基于Transformer的方法
// Translation: We propose a Transformer-based approach.
// Note: the opening "this paper proposes" is rendered as the standard "We propose".
```
4. **Chinglish check** with the table in [Grammar](#grammar); also "in order to" → "to", "due to the fact that" → "because", "a large number of" → "many", "in the field of X" → "in X", "make a contribution to" → "contribute to", "have a great influence on" → "significantly affect".
5. **Contract block** at the end:
```markdown
### Contract
- Changed: full translation; 2 glossary terms applied
- Protected: @wang2023, <fig:arch>, $alpha$ (check by hand that cite keys, labels and math are untouched)
- Meaning-Check: NEEDS-REVIEW
- Risk-Flags: not-assessed
```

### Common sentence patterns

| Chinese pattern (meaning) | English |
|---|---|
| 本文提出… ("this paper proposes") | We propose… / This paper presents… |
| 首先…然后…最后… ("first… then… finally") | First, … Subsequently, … Finally, … |
| 通过…实现了… ("achieved … through …") | … is achieved by/through … |
| 与…相比，…更好 ("compared with …, … is better") | Compared with …, … outperforms … |
| 实验结果表明… ("experimental results show") | Experimental results show that… |
| 综上所述 ("to sum up") | In summary / In conclusion |
| 值得注意的是 ("it is worth noting") | Notably (use sparingly; see deai) |

### Section conventions
- **Abstract**: background → problem → method → results → conclusion; 150–250 words; present tense for background and "we propose", past tense for results obtained.
- **Introduction**: context → problem → limitations of existing work → contributions → organisation; present perfect for field developments ("have been proposed"); a bullet list of contributions.
- **Related Work**: present perfect for field trends, past tense for specific studies; transitions "Similarly", "In contrast", "Unlike".
- **Method**: present tense for the method itself; "consists of", "is defined as", "is computed by"; after an equation, "where $x$ denotes …".
- **Experiments**: past tense for the set-up ("was conducted"); present tense for what tables show; comparison verbs "outperforms", "is comparable to", "slightly", "substantially".

### Rules
- Tone: no colloquial words (a lot of, kind of, stuff), no absolutes (always, never, perfect), no emotional words (amazing, terrible, exciting).
- Never change claim strength in translation: a definite claim stays definite; a hedged one stays hedged. An over-claim in the source is reported as a finding, not softened.
- The translation is a draft for the student to check, never a finished text: `Meaning-Check` stays `NEEDS-REVIEW`.

---

## Tense by section

| Section / part | Tense | Example |
|---|---|---|
| Abstract — background | present | "Long-context inference *is* expensive." |
| Abstract — methods and results | past | "We *trained*… The model *achieved* 92.3%." |
| Abstract — conclusion | present | "These results *provide* a basis for…" |
| Introduction — known background | present | "Quantization *reduces* memory use." |
| Introduction — a specific prior study | past | "Vaswani et al. *introduced* the Transformer." |
| Introduction — prior conclusion still true | present | "Attention *is* effective for long sequences." |
| Introduction — aims of this work | present (or past) | "Here we *propose* X." |
| **Methods** | **past** | "We *sampled*… Inputs *were normalized*…" |
| **Results** | **past** | "Accuracy *ranged* from… We *found*…" |
| Results — describing a figure/table | present | "Figure 2 *shows*… Table 1 *lists*…" |
| Discussion — restating a finding | past | "We *found* that…" |
| Discussion — interpreting | present | "These results *suggest* that…" |
| Discussion — speculation | present + modal | "*may* indicate", "*could* explain" |
| Discussion — limitations | present | "A limitation of this study *is*…" |
| Figure/table caption | present | "Architecture of…" / "Figure 1 *shows*…" |

**Signal words** to scan in Methods/Results: present-tense reporting verbs *shows, reveals, demonstrates, indicates, presents, confirms, achieves, outperforms* → usually past tense. Skip when the subject is a figure, table or equation ("Figure 3 shows"), a software capability ("The toolkit provides"), or a definition or standing truth.

**`is` / `are`** in Methods/Results: check by hand. Keep for definitions ("The loss is defined as"), standing truths ("Cross-entropy is convex in the logits"), descriptions of a figure/table, software capabilities. Otherwise past tense: "The threshold *was set* to 0.5", "Samples *were drawn*".

---

## Numbers and units

| Rule | Example |
|---|---|
| Space between number and unit | `5 kg`, `100 mL`, `25 °C`; no space for `5%`, `45°`, `$100` |
| Spell out 1–9 in prose; digits from 10 | "three experiments", "12 features" |
| Sentence start: spell out | "Twenty participants…" |
| Measurements always in digits | "3 mL", "7 days" |
| Large round numbers | "1.2 million" |
| Adjacent numbers | "two 3-layer networks" |
| Thousands separator | `1,024`, `10,000` (some European venues use a period; follow the venue) |
| Ranges with an en dash | `10--20` in Typst prints 10–20; "from 10 to 20", never "from 10-20" |
| Scientific notation | `$3.2 times 10^5$` |

Statistics:

| Measure | Format | Example |
|---|---|---|
| Percentage | 1 decimal place | 85.3% |
| Mean ± SD | 2 decimal places | 3.14 ± 0.05 |
| p-value | exact (3 significant figures) if p ≥ 0.001, otherwise "p < 0.001"; never "p = 0.000" | p = 0.003 |
| Correlation | 2–3 decimals | r = 0.87 |
| Confidence interval | same precision as the estimate | [2.10, 4.18] |
| Effect size (Cohen's d) | 2 decimals | d = 0.75 |
| F / t / chi-square | 2 decimals with degrees of freedom | F(2, 47) = 3.85; t(49) = 2.10 |

Keep the same precision for the same measure across the paper and within each table column. Formatting a number never changes its value; if rounding seems needed, ask.

---

## Clear-writing principles

Use these to explain *why* a sentence reads badly (clarity goal):

| Principle | Before → After |
|---|---|
| Keep subject and verb close | "The model, which was trained on…, achieves" → "The model achieves… after training on…" |
| Put the important new information at the end (stress position) | "Accuracy improves by 15% when using attention" → "With attention, accuracy improves by 15%" |
| Old information before new | Start with what the reader knows, then add the new point |
| One paragraph, one point | Split paragraphs that make several points |
| Action in the verb, not in a noun | "We performed an analysis" → "We analyzed" |
| Context before new material | Explain what an equation does before showing it |
| Be specific | "performance" → "accuracy" or "latency"; "significant" only with a test |
| Consistent terms | One name per concept throughout |
| No vague "this" | "This shows…" → "This result shows…" |
| Delete fillers | actually, a bit, very, really, basically, quite, essentially |
| Define before use | Every symbol and acronym at first use |
