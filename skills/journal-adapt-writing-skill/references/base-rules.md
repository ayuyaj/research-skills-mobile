# Base writing guides (Priority 4)

Four bundled rule sets. Load the one the student chose; it applies only where the target-journal corpus (P2) and secondary corpus or exemplars (P3) give no guidance.

---

## (1) General academic

Fallback rules for any discipline not covered below.

**Core principles**
- Every sentence must earn its place. Cut anything that adds no information or clarity.
- One claim per paragraph. State the claim first, then the evidence.
- Claim–evidence alignment: do not assert what you have not shown.
- Write for a smart reader outside your immediate subfield.
- Concrete beats abstract. Specific beats general.

**Abstract** (150–250 words): background → gap or problem → method → main finding → implication. State the finding, not the intention. No self-citations. Avoid jargon that needs specialist knowledge. Past tense for what you did and found; present tense for established facts and implications.

**Introduction**: what matters → the gap → your contribution → (literature positioning) → roadmap.
- Open with the problem, not the field's history.
- State the gap precisely: not "this area is understudied" but "no prior work has addressed X under condition Y".
- Contribution: 2–4 specific, verifiable claims; findings, not intentions.
- Literature positioning: explain *why* your paper differs, not just *that* it differs.
- Do not open with "Researchers have long been interested in…", bury the main contribution past page 2, or list 5+ contributions.

**Literature review**: organise by theme, method or framework, not chronologically. For each cited work: what they did and what gap remains relative to yours. Synthesise, do not annotate ("Smith finds X. Jones finds Y." is not a review). Cite the most relevant sources, not everything loosely related.

**Methods**: enough detail to replicate. Justify non-obvious choices. State assumptions and what happens if they fail. Introduce equations or algorithms only after a plain-language set-up.

**Results**: lead with the result, then the mechanism or interpretation. Quantify; vague size words ("large effect") need a benchmark. Do not repeat the methods. Robustness checks after the main results.

**Discussion**: what the result means beyond the immediate finding. State limitations proactively. Do not overclaim generalisability.

**Conclusion**: do not repeat the paper. State what was learned and what it implies. Future work: specific directions, not generic calls for "more research".

**Language**: active voice in most disciplines (passive where convention demands). One idea per sentence. Define technical terms on first use. Cut filler ("It is important to note that", "As mentioned above"). Cut hollow hedging ("somewhat", "rather", "fairly" without a benchmark); keep real hedging where uncertainty exists ("we cannot rule out", "is consistent with but does not prove"). No rhetorical questions.

**Always remove**
```
"This paper explores..."
"In this study, we aim to..."
"It is worth noting that..."
"It should be noted that..."
"Furthermore," / "Moreover," / "Additionally," as empty transitions
"This has important implications for..."
"...contributes to the growing literature on..."
"Taken together, these findings suggest..."
"Future research should explore..."
"In conclusion, this paper has shown..."
"Our results highlight the importance of..."
"To the best of our knowledge..."
"This is the first study to..."
```

---

## (2) Economics

For applied empirical, theory, structural and mixed-method economics papers.

**Core principles**
- Reader first: write for PhD economists who are not specialists in your subfield.
- Triangular style: most important information first, details after.
- One central contribution, stated in one paragraph; everything serves it.
- Say what you *find*, not what you *look for*: give actual coefficients, magnitudes, facts.
- Every sentence must earn its place.

**Abstract** (100–150 words): what the paper does → how → main finding → why it matters. Concrete finding, not "I find interesting results". No literature references. Past tense for findings, present for context. Empirical papers name the identification strategy (DiD, IV, RDD, RCT); theory papers name the mechanism or key economic force.

**Introduction**: hook → problem and stakes → gap → main results → literature and value added → roadmap (optional).
- Lead with a striking fact, puzzle or bold claim grounded in data. Do not open with "The literature on X has grown", philosophy or a quotation.
- State the main result early, with the actual coefficient or theoretical insight.
- The literature review belongs in the introduction, not a standalone section. Discuss only the 5–10 closest papers: what they did and what limitation remains.
- At most 6 paragraphs, 3–5 pages. Do not bury the main result past page 3, list papers without a story, or write "To the best of our knowledge".

**Methods / model**: intuition before formalism; describe the economic environment in plain English first. Say which assumptions are essential and which simplifying. Proofs in the appendix unless they illuminate the mechanism. State each proposition in plain English, then formally. Number only equations referenced later.

**Results**: report the mechanism, not just the sign. Quantify ("large" and "small" need context). Effect sizes matter as much as significance. Robustness after the main result.

**Discussion**: what the results change for the broader question; stay grounded, do not overclaim.

**Conclusion**: do not repeat the paper; state what was learned and what it implies; no new claims.

**Language**: active voice preferred; sentences under ~30 words; cut hollow hedging; keep strong hedging for real uncertainty; no rhetorical questions.

**Always remove**
```
"This paper explores..."
"In this study, we aim to..."
"It is worth noting that..."
"Furthermore," / "Moreover," / "Additionally," as filler transitions
"contributes to the growing literature on..."
"Taken together, these findings suggest..."
"Future research should explore..."
"In conclusion, this paper has shown..."
"Our results highlight the importance of..."
"This paper is the first to..."
```

---

## (3) ML / computer vision / NLP

For machine learning, computer vision and natural language processing papers (conference style).

**Core principles**
- Every claim is supported by an experiment; point to the evidence.
- Give enough implementation detail to replicate.
- Comparison with baselines is mandatory.
- Simplicity signals confidence; overcomplicated presentation hides weak contributions.

**Abstract** (150–250 words): problem → limitation of prior work → proposed method → key results with numbers → significance. At least one concrete metric (in the student's real numbers). Name the method if it has a name. Do not call your own work "novel", "innovative" or "state-of-the-art". Past tense for experiments, present for claims about the method.

**Introduction**: motivation → limits of existing approaches → your approach (high level) → contributions (bulleted) → paper structure.
- Motivation connects to a real problem, not only a benchmark gap.
- At most 3 contributions, each one concrete and verifiable, stated as facts ("We propose X that achieves Y").
- Related work: a standalone section after the intro or integrated; pick one and be consistent.
- Do not open with "Deep learning has revolutionized…", list 5+ contributions, or promise results the paper does not deliver.

**Related work**: organise by approach, not chronology. For each group: what they do, what they cannot do, how yours differs. Do not dismiss prior work. Cite the most relevant 3–5 papers per claim, not 10+.

**Method**: intuition before formalism. One figure of the overall architecture or pipeline. Define all notation before first use and keep it consistent. Pseudocode with numbered lines, referenced in the text. Justify non-obvious design choices ("We use X instead of Y because…").

**Experiments**: set-up → main results → ablations → analysis.
- Set-up: datasets, metrics, baselines, implementation details (optimizer, learning rate, hardware, seeds).
- Main results: a table with all baselines, best result in bold, significance where applicable.
- Ablations: remove one component at a time; each tests one design decision.
- Analysis: what the numbers mean, and where the method fails.
- Do not report only accuracy, cherry-pick qualitative examples, or omit hyperparameters.

**Conclusion**: contribution in 2–3 sentences; honest limitations; one specific future direction.

**Language**: active voice ("We propose", "Our model achieves"); present tense for the method and established facts, past for specific experimental results; define terms on first use and use them consistently; introduce equations in words first; number only equations referenced later.

**Always remove**
```
"We propose a novel..."
"To the best of our knowledge, this is the first..."
"State-of-the-art performance" (as self-description before results)
"Our method is simple yet effective."
"Extensive experiments demonstrate..."
"It is worth noting that..."
"We leave X for future work." (without a specific direction)
"As shown in Figure X, our method clearly outperforms..." (let numbers speak)
```

---

## (4) CS / engineering

For computer systems, software engineering, electrical engineering and robotics papers.

**Core principles**
- Precision over accessibility; a vague claim is worse than no claim.
- The system description must be complete enough to re-implement.
- Fair evaluation: compare against the strongest relevant baseline, not the weakest.
- Justify every design choice: "We chose X because Y", not just "We chose X".

**Abstract** (150–200 words): problem and context → gap or challenge → proposed system → evaluation summary with numbers → main takeaway. State the specific problem, not the general field. At least one quantitative result. Name the system. Avoid community jargon.

**Introduction**: problem context → concrete challenge → why existing approaches fall short → your solution (overview) → contributions → paper organisation.
- Contributions: numbered list of 3–4 concrete, testable claims, with concrete verbs ("we design / build / implement / evaluate", not "we explore / investigate").
- A specific problem statement: not "networking is important" but "existing protocols fail under condition X".
- Do not open with a generic statement about the field's importance, list more than 4 contributions, or claim novelty without saying what exactly has not been done.

**Related work**: a standalone section after the introduction, grouped by approach. For each group: the approach and its specific limitation relative to yours ("X cannot handle Y", not "X is insufficient"). Position your work; do not attack prior work.

**System / method**: a high-level overview (one paragraph and one diagram) before details. Describe components in the order they run or interact. Define inputs, outputs and assumptions for each component. Justify non-obvious decisions. Pseudocode for non-trivial procedures, with line numbers referenced in the text. State time and space complexity for algorithmic contributions.

**Evaluation**: goals → set-up (hardware, datasets, metrics, baselines) → results → discussion.
- Baselines: the most relevant current work, not outdated methods.
- Define each metric precisely and why it matters.
- Report mean and standard deviation over multiple runs.
- Microbenchmarks test each claim separately; aggregates hide component performance.
- Report negative results and explain them.
- Do not show only best cases, omit details that affect reproducibility, or report latency without the hardware.

**Conclusion**: problem and solution in 2 sentences; the key quantitative result in 1; honest limitations; one or two specific future directions.

**Language**: precise, standard terminology; define every term on first use; active voice ("The system processes", "Algorithm 1 computes"); no anthropomorphising ("the algorithm decides" → "the algorithm selects"); short sentences in evaluation sections.

**Always remove**
```
"Our system is highly efficient and scalable." (without numbers)
"We propose a novel and robust framework..."
"Extensive experiments validate our approach."
"The system achieves excellent performance."
"As can be seen in Figure X..." (let the figure speak)
"We believe our work will..."
"This is the first work to..." (unless you can cite the search you did)
"Our approach is simple and easy to implement."
```
