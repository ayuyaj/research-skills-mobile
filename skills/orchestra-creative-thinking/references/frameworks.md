# The eight creative thinking frameworks

Each framework targets a different mental operation: combining, reformulating, analogising, constraining, inverting, abstracting, exploring boundaries and holding contradictions. Examples come from computer science and AI, where the frameworks were first applied; ask the student for examples from their own field.

---

## F1. Combinatorial creativity (bisociation)

New ideas come from combining existing concepts in unexpected ways. Arthur Koestler called this **bisociation**: connecting two previously unrelated frames of reference, as opposed to ordinary association inside one frame.

**Why it works:** breadth of knowledge comes before creative output. People who read across subjects produce more novel work. The combination itself is the creative act.

**Examples from computer science**
- Biological evolution → optimisation (genetic algorithms)
- Game theory → networking (mechanism design for routing)
- Statistical physics → machine learning (Boltzmann machines, energy-based models)
- Linguistics → programming (type theory, formal grammars)

**Workflow**
1. Pick two domains you know at least a little.
2. List 5–10 core concepts ("primitives") in each.
3. Build a cross-product matrix: rows = concepts from domain A, columns = concepts from domain B.
4. For each cell ask: "What would it mean to apply A's concept to B's problem?"
5. Filter: which combinations give a non-trivial, testable research question?
6. Check depth: is the link mechanistic, or only a metaphor?

**Cross-product example**

| | Caching | Load balancing | Fault tolerance |
|---|---|---|---|
| Natural selection | Evict least-fit entries | Adaptive allocation by fitness | Population-level redundancy |
| Immune memory | Learned threat signatures | Distributed detection | Self / non-self discrimination |
| Symbiosis | Cooperative prefetching | Mutual resource sharing | Co-dependent resilience |

**Quality test:** a strong bisociation is not a surface metaphor ("the network is like a brain") but a structural mapping where the mechanism transfers ("attention mechanisms implement a form of selective gating similar to how human attention filters input").

**Self-check**
- [ ] Is the link structural (mechanisms map) or only verbal (labels map)?
- [ ] Does the combination produce testable predictions?
- [ ] Would an expert in both fields find it non-obvious but sound?

---

## F2. Problem reformulation (representational change)

Gestalt psychologists found that breakthroughs often come not from solving the problem as stated but from **re-representing the problem**. Kaplan and Simon's work on insight shows that changing the problem space (the constraints, the level of detail, the formalism) is often where creativity happens.

**The key shift:** from "How do I solve this problem?" to "Am I even thinking about this problem correctly?"

| Strategy | Example |
|----------|---------|
| Change the objective | "Make the algorithm faster" → "Remove the need for this computation" |
| Change the formalism (the mathematical language) | Graph problem → linear algebra problem (spectral methods) |
| Change the granularity | Predict one word at a time → predict whole phrases |
| Change the agent | "How should the model learn?" → "How should the data teach?" (curriculum learning) |
| Change the timescale | Optimise in real time → learn a shortcut in advance (amortised inference) |
| Invert the direction | Simulate forward → work backwards from observations (inverse problem) |

**Workflow**
1. State the problem in one sentence.
2. Find the hidden assumptions in that sentence:
   - Which formalism? Could another work?
   - Which objective? Is it the right one?
   - Which level of detail? Coarser or finer?
   - Who is the agent? Could the perspective shift?
3. For each assumption, write the alternative: "What if [the opposite]?"
4. For each alternative ask: does it make the problem easier, harder, or different in a useful way?
5. A reformulation that makes a hard problem easy is often a contribution in its own right.

**Classic examples**
- PageRank: "find important web pages" changed from analysing content to an eigenvalue problem on the link graph.
- Dropout: "prevent overfitting" reframed from regularisation to approximate ensembling.
- Attention: "handle long sequences" changed from remembering everything to selectively looking things up.

---

## F3. Analogical reasoning (structure-mapping)

Dedre Gentner's **structure-mapping theory** and Kevin Dunbar's studies of working scientists show that analogy is a core engine of scientific creativity. Surface analogies are common but weak; **structural analogies**, where the deep causal relationships map across domains, produce the strongest insights.

**Dunbar's finding:** in the most successful labs, analogies from distant domains drove the most important discoveries. Nearby analogies refined ideas; distant ones generated them.

| Level | Description | Value | Example |
|-------|-------------|-------|---------|
| Surface | Things look similar | Low | "A neural network is like a brain" |
| Relational | Relationships between things match | Medium | "Attention allocation in models parallels resource allocation in economics" |
| Structural | Deep causal mechanisms map | High | "Diffusion models reverse a thermodynamic process, so the maths of non-equilibrium physics applies directly" |

**Workflow**
1. Describe the problem in relational or causal language only (remove field-specific nouns).
   - Weak: "We need to make transformer attention more efficient."
   - Strong: "A system must selectively combine information from a large set, where relevance depends on context and cost grows with the square of the set size."
2. Search for structural matches: what other systems selectively combine from large sets? (Database query optimisation, visual attention in the brain, information retrieval, resource allocation.)
3. Pick the most distant match that still has genuine structural fidelity.
4. Map the mechanism: how does the source domain solve it?
5. Transfer and adapt: what changes in the new domain?
6. Generate predictions: the analogy should tell you something you didn't know.

**Validation checklist**
- [ ] Does the mapping keep causal or relational structure, not just labels?
- [ ] Can I name at least one prediction it makes in my domain?
- [ ] Would an expert in the source domain agree I understood the mechanism?
- [ ] Is the analogy non-obvious to my audience?

---

## F4. Constraint manipulation (Boden's framework)

Margaret Boden distinguishes three kinds of creativity by how they treat constraints:

| Type | Operation | Computer science example |
|------|-----------|--------------------------|
| Exploratory | Search inside the existing space of ideas | Tuning settings, searching designs within one paradigm |
| Combinational | Combine elements from different spaces | Multi-task learning, neuro-symbolic methods |
| Transformational | Change the rules of the space itself | Dropping the assumption that training needs labels (self-supervised learning) |

Transformational creativity is the rarest and has the highest impact: it changes what even counts as a valid solution.

**Workflow**
1. List 5–10 constraints of the current approach, for example:
   - Computational: "must fit in GPU memory"
   - Methodological: "needs labelled data"
   - Architectural: "uses a fixed-length context"
   - Evaluative: "measured by accuracy on test set X"
2. Classify each:
   - **Hard:** physically or logically necessary (cannot break).
   - **Soft:** convention or historical accident (can question).
   - **Hidden:** never stated but assumed (most fertile).
3. For each soft or hidden constraint ask:
   - What if we relaxed it? (Relaxing "fits in memory" → streaming algorithms.)
   - What if we tightened it? (Tightening the compute budget → efficiency research.)
   - What if we replaced it with a different constraint?
4. The most productive move is often exposing and dropping a hidden constraint.

**Classic constraint transformations**
- "Data must fit in memory" → dropped → streaming and external-memory algorithms
- "Training needs human labels" → dropped → self-supervised learning
- "Models must be deterministic" → dropped → variational methods, diffusion models
- "Inference happens in one pass" → dropped → iterative refinement, chain-of-thought

---

## F5. Negation and inversion

Take a core assumption of the field and negate it. This is formalised in Edward de Bono's lateral thinking and in **TRIZ**, a problem-solving method from engineering.

**The pattern:** "What if [widely held assumption] is wrong, unnecessary or reversible?"

**Workflow**
1. List 5–10 core assumptions in the field (the things "everyone knows").
2. Negate each one and ask: what system would you build?
3. Evaluate each negation:
   - Incoherent → discard.
   - Already explored → check whether conditions have changed since (see F7).
   - Unexplored and coherent → possible research direction.

| Assumption | Negation | Result |
|------------|----------|--------|
| "We need strong consistency" | What if we don't? | Eventual consistency, CRDTs |
| "We need exact answers" | What if approximate is fine? | Sketches, locality-sensitive hashing, approximate nearest neighbours |
| "Labels are necessary" | What if we learn without them? | Self-supervised and contrastive learning |
| "More parameters = more compute" | What if we don't use all of them each time? | Mixture of experts, sparse models |
| "Training and use are separate" | What if the model keeps learning? | Online learning, test-time training |
| "Errors must be prevented" | What if we accept and correct them? | Speculative decoding, self-correction |

**TRIZ-inspired principles**

| TRIZ principle | Computer science application |
|----------------|------------------------------|
| Inversion | Reverse the process (generative vs. discriminative) |
| Segmentation | Split the monolith into modules (microservices, mixture of experts) |
| Merging | Combine separate steps (end-to-end learning) |
| Universality | One part serves several functions (multi-task models) |
| Nesting | Put one system inside another (meta-learning) |
| Dynamisation | Make static things adaptive (adaptive computation) |

---

## F6. Abstraction and generalisation laddering

Moving up and down levels of abstraction is a basic creative act. George Pólya's heuristics put it as: *"Can you solve a more general problem? A more specific one? An analogous one?"*

| Move | Question | Outcome |
|------|----------|---------|
| Generalise | "Is my solution a special case of something broader?" | Frameworks, unifying theories |
| Specialise | "What happens when I add extreme constraints?" | Niche uses, surprising edge cases |
| Analogise | "Where else does this abstract pattern appear?" | Cross-domain transfer (see F3) |

**Generalisation workflow**
1. State the specific result.
2. Replace each specific element with a variable: "ResNet works for ImageNet" → "Architecture X works for data distribution Y".
3. Ask: under what conditions does this hold? What is the general principle?
4. If the general principle is new, that is the contribution.

**Specialisation workflow**
1. Take a general method.
2. Add extreme constraints: tiny data, huge dimensionality, adversarial inputs, real-time limits.
3. Does it still work? If not, why not?
4. The failure often reveals the method's true assumptions.

**When to use which**
- Generalise when you have results but no explanation.
- Specialise when you have theory but no grounding.
- Analogise when stuck in either direction.

---

## F7. The adjacent possible (Kauffman, Johnson)

Stuart Kauffman's idea, popularised by Steven Johnson: innovation happens at the edge of what is currently reachable, the **adjacent possible**. New ideas become thinkable once their prerequisites exist. This explains why independent simultaneous discovery is so common: several people reach the same edge.

**Practical use:** map what has recently become possible and explore the space it opens.

**Workflow**
1. List recent enablers (last 1–3 years):
   - new hardware or devices (cheaper sensors, phones, faster chips)
   - new datasets or benchmarks
   - new free tools or software
   - new theoretical results
   - new rules or social conditions
2. For each enabler: what was impossible or impractical before that it now allows?
3. Combine enablers: the strongest adjacent possibles sit where several new enablers meet.
4. Check for competition: if many people can see the same opening, speed or a unique angle matters.

**AI adjacent possibles as listed in 2025–2026** (check whether they are still current; if web search is available, look for newer ones):

| Enabler | Newly possible |
|---------|----------------|
| Context windows of a million or more tokens | Reasoning over a whole codebase, book-length analysis |
| Large drops in inference cost | Real-time agent loops, always-on assistants |
| Open-weight models close to frontier quality | Reproducible research on advanced capabilities |
| Multimodal models (vision + language + audio) | Unified perception and reasoning systems |
| Synthetic data at scale | Training data for areas with no natural data |
| Tool-using models | Research automation, self-improving systems |

**Timing signal:** if the idea needs technology that does not exist yet, it is beyond the adjacent possible: park it. If it could have been done 5 years ago, someone probably did: check the literature. The sweet spot is ideas that became feasible in the last 6–18 months.

---

## F8. Janusian and dialectical thinking

Albert Rothenberg's studies of eminent creators found that **holding two contradictory ideas at once** is a hallmark of creative thinking. Named after Janus, the two-faced Roman god, this mode does not resolve the contradiction by picking a side; it builds a new framework that goes beyond the opposition.

| Contradiction | Resolution | Impact |
|---------------|------------|--------|
| Consistency AND availability (distributed systems) | The CAP theorem formalised the trade-off; Raft and CRDTs found practical middle grounds | Foundation of distributed systems theory |
| Security AND usability | Zero-knowledge proofs: prove you know something without revealing it | Private computation |
| Expressiveness AND tractability | Probabilistic programming: write complex models, automate the inference | A new programming paradigm |
| Memorisation AND generalisation | Grokking: models first memorise, then generalise with more training | New understanding of learning dynamics |
| Compression AND quality | Neural codecs that use learned priors to beat classic codecs at the same bit rate | Redefined compression research |

**Workflow**
1. Find a binary in the field: A vs. B (two approaches, goals or paradigms treated as opposites).
2. Resist choosing a side. Ask:
   - "What would a system look like that achieves both A and B?"
   - "Under what conditions is the A–B trade-off not fundamental?"
   - "Is the opposition a side effect of how we set up the problem?"
3. Seek a synthesis: it often needs a new abstraction that reframes the relationship.
4. Test it: can you show that both goals are achievable?

**Self-check**
- [ ] Am I really holding the contradiction, not resolving it too early?
- [ ] Is the synthesis a new idea, not just a compromise (splitting the difference)?
- [ ] Does it change how people think about the problem, not just the solution?
