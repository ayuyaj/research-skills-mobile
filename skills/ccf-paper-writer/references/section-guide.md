# Section guide

The moves below are functions, not fixed sentence counts. Choose sections by the actual contribution: a new task, benchmark and method are not needed in every paper.

## Storyline first (for full papers and big introductions)

A storyline explains the research question, what makes it hard, the idea that changes the approach, and what the work establishes. Recover these from the material before drafting:

- What phenomenon, task or question is studied, and why does it matter?
- What does the closest work already explain or enable?
- Which assumption, constraint or unresolved relationship motivates this work?
- What does the method compute, represent, optimise or construct?
- How does that change address the question?
- What do the supplied observations, proof or construction establish?

Do not invent a failure of existing models to create motivation, or infer a root cause from a lower benchmark score alone. Keep a hypothesis as a hypothesis.

Useful progressions (choose, or combine):
- **Mechanism**: introduce the object, explain a dependency or failure, show how the change addresses it.
- **Theory**: define the question and assumptions, develop the statement, explain its consequences.
- **Measurement**: establish the phenomenon and comparison, report observations, explain implications.
- **Resource or task**: what earlier resources don't measure, the construction, what the resource reveals.

A common chain for method papers (not compulsory): task → gap → root challenge → insight → mechanism → evidence → supported implication.

| Section | What the reader should understand |
| --- | --- |
| Abstract | The question, contribution, essential idea and supported finding |
| Introduction | Why the question matters, what remains unresolved, how the contribution addresses it |
| Related Work | Relevant approaches, assumptions and closest relationships |
| Method / Theory / Resource | Definitions, operations, assumptions and reasoning needed to understand the contribution |
| Experiments / Analysis | What was compared or derived, what was found, how it changes the interpretation |
| Figures and tables | The quantities and relationships behind the accompanying point |
| Limitations (when applicable) | Material conditions, observed failures or required disclosures and their consequences |
| Conclusion | The established result and its scientific consequence |

If the student asks to compare storylines, give each candidate's main question, starting point, how contributions relate, section order, and what becomes easier or harder to understand. Judge them on: does it express the whole contribution; does it connect problem and operation; can a reader follow it; does it keep the results' real strength; does it add unsupported novelty or a different goal?

## Per-section routine

1. Decide the section's role in the whole story and the content that serves it.
2. Decide paragraph roles before writing.
3. Write connected paragraphs: one developed point each.
4. Check local flow: the real reason, evidence or consequence links the sentences.
5. Check global flow: the section supports the story and connects to its neighbours.
6. Check prose quality and claim-evidence links.

Show steps 1–2 only if the student asked for a plan.

## Abstract

Moves: task and importance → specific gap or challenge → core insight or contribution → mechanism at a high level → decisive evidence and what it supports.

Checks: every major abstract claim appears later with evidence; the method name makes sense without hidden context; built around the contribution, not a list of numbers; if results are pending, no claimed improvement.

## Introduction

Paragraph roles: task/application/value → existing methods and their progress → remaining gap and its technical reason → insight and proposed method → contributions and evidence preview.

- Every claim about prior work has a citation; "existing methods do X" without citations is incomplete.
- The core challenge appears early and its technical reason is explicit.
- No defensive or apologetic framing; no exaggerated prior failure; don't hide that an idea came from a baseline.
- Contribution bullets map to the method, proof, construction, analysis or study, and keep planned evidence separate from findings.

## Related Work

Goal: make novelty easy to verify. Group sources by the ideas, assumptions or capabilities relevant to the question.

- Every factual claim about a research thread cites specific papers, not "prior work".
- Don't cite a famous paper unless it is relevant to the point.
- The closest competitor gets its own sentence or paragraph, not a spot in a citation list.
- Distinctions are technical, not marketing. Not every group must end by criticising earlier methods.
- If the closest work is unknown, search (if web search is available) or ask the student; never invent citations.

## Task and benchmark

Define the scientific object, inputs, outputs and conditions before construction. Explain sample unit, category meanings, sources, annotation, quality checks, splits. Report verified statistics with units; target sizes are not completed counts. Give primary metrics their meaning, denominator, units and aggregation.

## Method

Pre-writing questions: What relationship does the method model? What computations realise it? What information does each key mechanism use and produce? Why does that operation address the problem? Which definitions, assumptions, training signals and inference steps are needed?

- Set up the setting, central representation and overall computation; then key mechanisms in dependency order.
- Cite the original source of any borrowed component; for a new module, cite the closest module it builds on and explain what changed.
- No bold inline labels (`\textbf{Input:}`) in every paragraph; write flowing prose.
- Introduce each equation's purpose before it and explain its role after. Avoid `Q1`/`C1` labels unless required.
- Define notation before use. Keep design rationale separate from effects shown by ablation, theorem or study.

## Experiments

Roles (choose by the actual claims): setup (datasets, metrics, baselines, protocol, implementation) → main comparison → mechanism analysis (an ablation shows a measured effect, not the full causal story) → further analysis for a specific scope or failure question → qualitative cases → observed limitations.

- Cite external datasets, borrowed metrics and baselines. When comparing to published numbers, cite both the method and the source of the numbers.
- Each paragraph answers a question (effectiveness, cause, generalisation, efficiency, robustness, scope), not a list of numbers.
- Negative or boundary results are reported honestly.
- In a results-pending draft, cite the planned baselines and leave results blank.

## Figures and tables

Each supports a concrete question. Captions state the object, setting and supported takeaway; pending-result captions state scope only. Bold only real best results under one convention. Qualitative figures follow a stated selection rule and include observed failures; never select only favourable examples to support a general claim.

## Conclusion

Restate problem and core method → key insight → strongest evidence → a specific boundary only if it changes the takeaway → future work only if concrete. No new technical material; match the actual evidence.

## Limitations, ethics, broader impact

When required or expected: limitations specific and bounded; datasets, human subjects, privacy, security, misuse, bias, environmental cost addressed when relevant; claims narrowed where a limitation narrows validity.

## Learning style from a supplied paper

If the student gives a paper whose writing they like: pick a passage that does the same job (e.g. explaining a bottleneck, defining what a model predicts, interpreting a comparison). Note how it chooses subjects, introduces terms, and links sentences (e.g. "define a computation, carry its dependency into the next sentence, derive the consequence"). Transfer that relationship to the student's own content. Reuse ordinary academic phrases, but never copy distinctive sentences by swapping nouns, and never borrow the source's mechanism or confidence.
