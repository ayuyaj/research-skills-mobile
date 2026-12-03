---
name: orchestra-creative-thinking
description: Applies eight creativity frameworks from cognitive science (bisociation, problem reformulation, structure-mapping analogy, constraint manipulation, negation and inversion, abstraction laddering, the adjacent possible, and Janusian thinking) to help a student generate genuinely novel research directions rather than small extensions of existing work. Use when the student feels stuck in one way of thinking, wants to bridge fields with deep rather than surface connections, or wants a systematic creative session. For filtering and ranking ideas, pair it with a structured brainstorming workflow.
license: MIT
---

# Creative Thinking for Research

Helps a student come up with original research ideas using eight techniques that creativity researchers have studied for decades: combining distant ideas, re-framing the problem, deep analogies, bending the rules, flipping assumptions, moving between general and specific, spotting what just became possible, and holding two opposite ideas at once.

## What to give me

- The area or problem you are thinking about, in a sentence or two.
- Where you feel stuck, if you know ("all my ideas are the same", "I can't choose between two approaches", "everything seems already done").
- Optionally: notes, articles or a project description, pasted, attached as a PDF or photographed.

I ask for missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices. The student supplies the subject knowledge; Claude supplies the thinking structure and pushes for depth.

1. **Assess the block.** Ask what kind of thinking the student is stuck in, then match it with the table below.
2. **Select 2–3 frameworks** for that block and say why.
3. **Walk through each framework interactively** using its workflow in [references/frameworks.md](references/frameworks.md). Ask the student to fill in the subject-specific content (domains they know, constraints, assumptions in their field).
4. **Push for structural depth.** If an analogy or combination is only surface-level ("X is like Y because both are complicated"), probe deeper: which mechanism carries over? What would it predict?
5. **Keep a running list** of every idea, including odd ones. Show it after each framework.
6. **Apply the two-sentence test** to the ideas that survive:
   > "**[Area] currently struggles with [problem] because [reason].** We [approach] by [mechanism], which works because [insight]."
7. **Hand off to evaluation.** Suggest the student filters the survivors with a diverge → converge → refine brainstorming process (feasibility, real problem, simplicity, who benefits).

Key principles:
- Generate first, judge second. Do not filter too early.
- Distant analogies are more valuable than nearby ones, but need more checking.
- Encourage the student to sit with contradictions instead of resolving them quickly.
- Never invent facts about a field. Statements such as "nobody has tried this" or "this was solved in 2019" must come from a source. If web search is available in this chat, use it and cite what you find; otherwise mark the statement **(to check)**.
- The historical examples in the reference file are well-known cases used to illustrate each technique; do not add new "examples" you are not sure about.

### Common creative blocks

| Block | Symptom | Framework to apply |
|-------|---------|--------------------|
| Fixation | Can't stop seeing the problem one way | Problem Reformulation (F2): force a different representation |
| Tunnel vision | All ideas come from the same subfield | Bisociation (F1) or Analogical Reasoning (F3): import from elsewhere |
| Self-censoring | Dismissing ideas as "too weird" before exploring | Negation (F5): weird is the point; judge later |
| Incrementalism | Every idea is "a bit better than X" | Constraint Manipulation (F4): change the rules, not the settings |
| Analysis paralysis | Too many options, can't commit | Adjacent Possible (F7): what is feasible right now? |
| False dichotomy | Stuck choosing between two approaches | Janusian Thinking (F8): seek a synthesis, not a choice |

### Full creative session protocol

For a deep session (about 90 minutes, can be split across several chats):

**Phase 1: Map the space (15 min)**
1. Constraint Manipulation (F4): list all constraints of the current approach; mark each hard, soft or hidden.
2. Adjacent Possible (F7): list recent enablers that change what is feasible.

**Phase 2: Generate disruptions (30 min)**
3. Negation (F5): negate 3 soft or hidden constraints. What systems appear?
4. Bisociation (F1): pick a distant field and build a cross-product matrix with the student's field.
5. Problem Reformulation (F2): restate the problem 3 ways (change the objective, the formalism, the agent).

**Phase 3: Deepen promising leads (30 min)**
6. Analogical Reasoning (F3): for each promising idea, find a structural analogy and extract predictions.
7. Abstraction Laddering (F6): move each idea up (generalise) and down (specialise).
8. Janusian Thinking (F8): find any tensions. Can they be synthesised rather than chosen between?

**Phase 4: Evaluate (15 min)**
Apply the two-sentence test. Any idea that survives all four phases and passes the test is worth pursuing.

## Output

Interactive work in the chat, ending with a summary:

```markdown
# Creative session: [area]

## Block diagnosed
[block] → frameworks used: F[n], F[n], F[n]

## Idea log
| # | Idea | Framework | Depth (surface / relational / structural) | Note |
|---|------|-----------|-------------------------------------------|------|

## Survivors (passed the two-sentence test)
### [Idea name]
**Pitch:** [two sentences]
**Mechanism it borrows or changes:** ...
**Prediction it makes:** ...
**To check:** [claims that need a source]

## Next step
[Filter the survivors for feasibility; the first small test to try]
```

Use tables for cross-product matrices and constraint lists, as shown in the reference file.
