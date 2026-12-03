# Prose checklist

These checks improve precision and readability. They are not tricks to dodge AI detectors, and a phrase match alone is never an error: check what the phrase does in context, then change it only if it adds empty defence, overstates evidence or hides the argument.

## Voice

- Prefer direct scientific prose: "We propose…", "The results show…", "The bottleneck arises because…".
- Commentary about imagined reviewers ("to address potential reviewer concerns…") does not belong in the paper.
- Conventional phrases like "This paper studies…" are fine; keep the author's chosen voice.

## Signals to inspect (scan list)

**Throat-clearing openers** (delete if the clause after them stands alone): "in the realm of", "it is important to note that", "it should be noted/emphasized that", "it is worth noting/mentioning that", "we would like to note/emphasize/highlight that", "in today's rapidly evolving", "this serves as a testament to", "it goes without saying that", "in order to" (usually "to"), "as a matter of fact", "when it comes to", "at the end of the day", "with that being said", "this section will discuss", "the following paragraph examines", "we now turn our attention to".

**Vague or promotional words** (keep only if earned by evidence and scope): delve, tapestry, landscape, pivotal, crucial, foster, showcase, testament, navigate, leverage, realm, embark, underscore, multifaceted, nuanced, comprehensive, robust (unless a defined robustness property), intricate, cornerstone, paradigm, synergy, holistic, streamline, cutting-edge, groundbreaking; also "significant", "substantial", "powerful", "novel", "first", "dramatically", "obviously", "clearly" without support.

**Defensive patterns:**
- Imagined reviewer: "to address/avoid/pre-empt reviewer concerns".
- Apologetic framing: "we merely/only propose", "just a simple/incremental extension".
- Denial-led scope: "we do not claim to…", "our goal is not to…" (state what the work does instead).
- Generic disclaimer: "not without its limitations", "as with any method", "cannot guarantee universal…".
- Empty assurance: "to ensure fairness and rigor", "to avoid any misunderstanding".
- Stacked hedging: "may potentially", "might possibly", "seems to possibly".
- Engineering status in the paper: "confirmed full version", "approved configuration".

**Formulaic patterns:** "not only … but also" used by reflex; "first … second … third" chains where the order isn't real (keep numbering for real procedures); forced three-item lists.

**Punctuation doing the logic:** three or more semicolons in one paragraph; more than about two semicolons per 1,000 words; chains of colons, em dashes, slashes, arrows or bracketed labels instead of sentences; three or more "rather than" / "not X but Y" contrasts in one paragraph.

**Ability labels:** two or more of "verifiable", "testable", "implementable", "actionable", "interpretable" in one sentence with no described operation. Say what is computed or compared instead, unless the word names a defined technical property.

**Other:** labels like `Q1`, `C1`, `RQ1` the reader must decode; abstracts that are mostly numbers; equation or theorem dumps with no narration; overloaded sentences with unclear modifier scope; synonyms rotated for the same concept.

If a code tool is available, it may help count semicolons, em dashes or listed phrases in a long paste; otherwise scan by reading. Either way, judge each hit in context.

## Positive rules

- **Argument and cohesion.** Give each paragraph one retained message and develop its reason, mechanism, evidence or comparison. For a full section, reverse-outline: name each paragraph's main point and check how it advances the section. Merge repetition; remove sentences with no function.
- **Adjacent sentences.** Name the real relation (reason, evidence, consequence, qualification, example, comparison). If unclear, reorder or split; never invent causality to make prose flow.
- **New information.** Introduce new terms, variables and comparators before using them; give pronouns clear antecedents. Start from what the reader knows and end on the new point.
- **Terminology.** One canonical term per concept, module, dataset, metric and claim, used the same way in abstract, introduction, method, experiments and conclusion. Words like "causal", "optimal", "invariant", "consistent" carry their technical meaning only.
- **Explanation over interface lists.** Explain what is modelled, what information it uses and why it addresses the question; a sequence of module names is not an explanation.
- **Sentence rhythm.** Let length follow the thought. Don't manufacture variety; parallel grammar is fine for parallel procedures.
- **Evidence-bounded claims.** Strong verbs only for strong evidence; scoped claims over universal ones. Before adding a qualifier, name the condition or gap it expresses.
- **Translating from Chinese (or another language).** Recover the propositions and their relations first, then compose the English argument. Keep actors, operations, conditions, negation, comparison direction, quantities, units, citations and uncertainty. Don't copy clause order mechanically or add an unstated causal link.

## Section-specific

- **Abstract**: question, contribution and supported finding are clear; numbers have their meaning explained.
- **Introduction**: describe the relationship to baselines honestly; no invented insight.
- **Method**: introduce each equation's role; explain non-obvious steps; name symbols once; move long derivations to the appendix.
- **Experiments**: each paragraph answers a question.
- **Conclusion**: connect insight and findings to their significance; keep the author's emphasis; no new results.

## Final self-audit (before calling writing ready)

- Any paragraph whose point or link to its neighbours is unclear?
- Any sentence repeating an established concept without adding logic?
- Any concept with two names?
- Any strong adjective not grounded in evidence?
- Any abstract dominated by numbers?
- Any unnecessary `Q1`/`C1` labels?
- Any formula or theorem with no narrative purpose?
- Commentary about the paper or reviewers replacing explanation?
- Punctuation doing the work of logic?
- Repeated sentence templates hiding the emphasis?
- Any denial-led positioning, empty assurance, stacked hedge or repeated cautionary ending?
- Any real assumption, negative result, comparison condition or uncertainty lost in revision?

For a submission-readiness request, also check: target format clear; global story consistent; central claims visibly supported (appendix-only evidence signposted in the main text); closest prior work and strongest baselines handled; venue-specific evidence in the main paper; honest, bounded limitations; reproducibility and ethics details where relevant.

## Claim-evidence check

For each major claim in the abstract, introduction and conclusion:

```text
Claim:
Location:
Evidence:
Evidence type:
Support level: strong / adequate / weak / absent
Required action:
```

Supported claims may be sharpened. Weak ones are narrowed or tied to stronger evidence. Unsupported ones are removed, weakened or marked as needing new evidence.
