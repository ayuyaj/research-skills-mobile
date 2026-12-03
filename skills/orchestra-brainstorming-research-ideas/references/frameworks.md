# The ten ideation frameworks

Each framework targets a different way of thinking. Use them one at a time or combine them. The examples come from AI research (where the frameworks were first written) with a school-level example added where it helps.

---

## F1. Problem-first vs. solution-first thinking

Ideas start in one of two modes. Knowing which one you are in prevents a common failure: building solutions without real problems, or chasing problems with no feasible approach.

**Problem-first** (pain point → method)
- Start with a concrete failure, bottleneck or unmet need.
- Naturally gives impactful work, because the motivation is built in.
- Risk: may settle on small fixes rather than big changes.

**Solution-first** (new capability → application)
- Start with a new tool, insight or technique looking for a use.
- Often drives breakthroughs by making impossible things possible.
- Risk: a "hammer looking for a nail": the solution may have no real demand.

**Workflow**
1. Write the idea in one sentence.
2. Classify it: problem-first or solution-first?
3. If problem-first: check the problem matters (who suffers? how much?).
4. If solution-first: find at least two genuine problems it addresses.
5. Either way, state the gap: what cannot be done today that this enables?

**Self-check**
- [ ] Can I name a specific person or community who needs this?
- [ ] Is the problem actually unsolved (not just under-advertised)?
- [ ] If solution-first, does it create a new capability or only copy existing ones?

---

## F2. The abstraction ladder

Every problem sits at some level of abstraction (how general or specific it is). Moving up, down or sideways reveals ideas you cannot see from where you are.

| Direction | Action | Outcome |
|-----------|--------|---------|
| Move up (generalise) | Turn a specific result into a broader principle | Framework or theory contributions |
| Move down (instantiate) | Test a general idea under concrete constraints | Empirical studies, surprising failure cases |
| Move sideways (analogise) | Apply the same level of idea to a neighbouring field | Cross-pollination, transfer studies |

**Workflow**
1. State the current focus in one sentence.
2. Up: what general principle is behind this? What class of problems does it belong to?
3. Down: what is the most specific, constrained version? What happens at the extreme?
4. Sideways: where else does this pattern appear in a different field?
5. For each new level ask: is this a worthwhile project on its own?

**AI example**
- Current: "Improving retrieval accuracy for RAG systems" (chatbots that look up documents before answering)
- Up: "What makes context selection effective for any system that adds looked-up information to its answers?"
- Down: "How does retrieval accuracy drop when documents are deliberately altered?"
- Sideways: "Database query optimisation uses similar relevance ranking. What can we borrow?"

**School example**
- Current: "Does music help me revise?"
- Up: "How does background sound affect memory tasks in general?"
- Down: "Does lyrics-free music at 60 dB change recall of 20 vocabulary words in 15-year-olds?"
- Sideways: "Shops use music to change how long people stay. What does that research measure?"

---

## F3. Tension and contradiction hunting

Breakthroughs often come from resolving tensions between goals that everyone wants but that seem to conflict. The contradiction is the research opportunity.

| Tension pair | Research opportunity (AI examples) |
|--------------|------------------------------------|
| Performance ↔ efficiency | Can we match the best results with 10x less computing power? |
| Privacy ↔ usefulness | Can privacy-preserving methods close the accuracy gap? |
| Generality ↔ specialisation | When does retraining beat clever prompting, and why? |
| Safety ↔ capability | Can making a system safer also make it better? |
| Interpretability ↔ performance | Do insights into how models work lead to better designs? |
| Scale ↔ accessibility | Can small models copy behaviours of huge ones? |

School-level tensions are just as good: cost ↔ accuracy of a home-made measuring device, convenience ↔ waste in packaging, speed ↔ accuracy when people do mental arithmetic.

**Workflow**
1. Pick the area.
2. List the top 3–5 things everyone wants in it.
3. Find pairs usually treated as trade-offs.
4. For each pair ask: is the trade-off fundamental, or a side effect of current methods?
5. If a side effect: reconciling the two IS the contribution.
6. If fundamental: mapping exactly where the trade-off lies is itself valuable (the "Pareto frontier": the set of best possible compromises).

**Self-check**
- [ ] Have I confirmed this tension is real, not assumed?
- [ ] Can I point to sources that optimise each side separately?
- [ ] Is my proposed reconciliation technically plausible, not just wishful?

---

## F4. Cross-pollination (analogy transfer)

Borrowing structural ideas from other fields is one of the most productive heuristics. Attention mechanisms in AI draw on cognitive science, genetic algorithms on biology, adversarial training on game theory.

**Requirements for a valid analogy**
- Structural fidelity: the mapping holds at the level of mechanisms, not surface looks.
- Non-obvious: if the link is well known, the novelty is gone.
- Testable: the analogy produces concrete predictions.

| Source field | Transferable concepts |
|--------------|-----------------------|
| Neuroscience | Attention, memory consolidation, layered processing |
| Physics | Energy-based models, phase transitions, renormalisation |
| Economics | Mechanism design, auctions, incentives |
| Ecology | Population dynamics, competition for niches, co-evolution |
| Linguistics | Compositionality, pragmatics, grammar learning |
| Control theory | Feedback loops, stability, self-adjusting regulation |

**Workflow**
1. Describe the problem in field-neutral language (remove the jargon).
2. Ask: what other field solves a structurally similar problem?
3. Study that field's solution at the level of how it works.
4. Map it back, keeping the structural relationships.
5. Write testable predictions from the analogy.
6. Validate: does the borrowed idea actually improve results?

---

## F5. The "what changed?" principle

Strong ideas often revisit old problems under new conditions. Changes in technology, scale, data, rules or behaviour can overturn old assumptions and make abandoned approaches workable.

| Change type | Example | Research implication |
|-------------|---------|----------------------|
| Compute | Processors 10x faster | Methods dismissed as too expensive become feasible |
| Scale | Huge datasets | Arguments that failed with small data may now hold |
| Regulation | EU AI Act, GDPR (EU data protection law) | Demand for compliant alternatives |
| Tooling | New free software, cheap sensors, phone apps | Lower barrier to complex methods |
| Failure | A well-known system failure | Exposes gaps in current approaches |
| Cultural | New habits (e.g. short videos) | Changes which problems matter most |

**Workflow**
1. Pick a well-known negative result or abandoned approach (3–10 years old).
2. List the assumptions that led to its rejection.
3. For each one ask: is this still true today?
4. If any assumption no longer holds, re-run the idea under the new conditions.
5. Frame it: "X was impractical because Y, but Z has changed."

Claims about what was tried before must be checked against a real source (see the main skill's rule on not inventing facts).

---

## F6. Failure analysis and boundary probing

Knowing where a method breaks is often as valuable as showing where it works.

**Boundaries to probe**
- Distributional: what happens with unusual inputs, unlike the ones it was tested on?
- Scale: does it hold at 10x or 0.1x the usual size?
- Adversarial: can it be broken on purpose?
- Compositional: does it still work when several abilities are combined?
- Temporal: does it get worse over time (drift)?

**Workflow**
1. Pick a widely used method or claim with strong reported results.
2. List the hidden assumptions in how it was tested (data, scale, setting).
3. Break each assumption systematically.
4. Record where and how it fails.
5. Diagnose the root cause of each failure.
6. Propose a fix, or explain why the failure is fundamental.

**Self-check**
- [ ] Am I probing real boundaries, not just repeating known limitations?
- [ ] Can I explain WHY it fails, not just THAT it fails?
- [ ] Does my analysis point to a constructive way forward?

---

## F7. The simplicity test

Before accepting complexity, ask whether something simpler is enough. Fields sometimes favour elaborate solutions when a simple, well-made baseline (the plain comparison method) does nearly as well.

**Warning signs of unnecessary complexity**
- Many settings that only work in a narrow range.
- Removing parts one at a time (ablation) shows most parts help only a little.
- A simple baseline was never properly tuned or tested.
- The improvement is within the noise on most tests.

**Workflow**
1. Identify the current best method for the problem.
2. Strip it to its core: what is the one key idea?
3. Build that minimal version carefully.
4. Compare fairly: same budget, same tuning effort.
5. If the gap is small, the simplicity itself is the contribution.
6. If the gap is large, you now know what the complexity buys.

**Contribution framing**
- "We show that [simple method] with [one change] matches [complex method]."
- "We identify [component] as the critical driver, not [other components]."

---

## F8. Stakeholder rotation

Looking at a system from several people's points of view reveals different research questions.

| Stakeholder | Key questions |
|-------------|---------------|
| End user | Is it usable? Which errors are unacceptable? How long can they wait? |
| Developer / maker | Can it be debugged? How hard is it to maintain? Does it fit with other parts? |
| Theorist | Why does it work? What is guaranteed? Where are the gaps? |
| Adversary | How could it be exploited? Where are the weak points? |
| Ethicist | Who is harmed? What biases are built in? Who is left out? |
| Regulator | Can it be audited? Can decisions be explained? Who is accountable? |
| Operator | What does it cost? How does it scale? How does it fail? |

**Workflow**
1. Describe the system or method in one paragraph.
2. Take each stakeholder's view in turn (about 5 minutes each).
3. List each one's top 3 concerns.
4. Find which concerns existing work does not address.
5. The unaddressed concern with the broadest impact is the research question.

---

## F9. Composition and decomposition

Novelty often comes from recombining parts or separating them.

**Composition** (combining existing techniques)
- Find two methods that solve complementary sub-problems.
- Ask what new capability appears when they are combined.
- AI example: retrieval (looking things up) + step-by-step reasoning → reasoning that looks things up as it goes.

**Decomposition** (breaking apart a tangled system)
- Find a complex system with entangled parts.
- Ask which part is the real bottleneck.
- AI example: splitting "fine-tuning" into data selection, optimisation and regularisation shows data selection often matters most.

**Workflow**
1. List the 5–10 key components or techniques in the area.
2. Compose: pick pairs and ask what happens when they are combined.
3. Decompose: pick a complex method and isolate each part's contribution.
4. For compositions: does the combination create something new?
5. For decompositions: does isolating parts reveal a dominant or useless one?

---

## F10. The "explain it to someone" test

A strong idea can be defended in two sentences to a smart non-expert. This forces clarity.

**Two-sentence template**
> **Sentence 1 (problem):** "[Area] currently struggles with [specific problem], which matters because [concrete consequence]."
> **Sentence 2 (insight):** "We [approach] by [key mechanism], which works because [reason]."

**If you cannot fill the template**
- The problem may not be well defined yet → back to F1.
- The insight may not be clear yet → back to F7 (simplify).
- The significance may not be established → back to F3 (find the tension).

**Calibration questions**
- Would a smart friend outside the subject understand why it matters?
- Does it stand without jargon?
- Can you predict a sceptic's first objection?
