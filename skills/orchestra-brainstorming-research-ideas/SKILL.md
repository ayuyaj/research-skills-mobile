---
name: orchestra-brainstorming-research-ideas
description: Guides a student through ten structured ideation frameworks (problem-first thinking, the abstraction ladder, tension hunting, cross-pollination, what changed, failure probing, the simplicity test, stakeholder rotation, composition and decomposition, and the two-sentence test) to move from vague curiosity to a ranked, concrete research idea. Use when starting a new research direction, feeling stuck on a project, checking whether a half-formed idea has potential, or looking for gaps in a field. Not for execution help on an already well-defined question or for a literature review.
license: MIT
---

# Research Idea Brainstorming

Helps a student find a research idea worth pursuing. It uses ten thinking "lenses", each looking at a topic from a different angle, then filters the ideas and sharpens the best one into a small plan.

## What to give me

- Where you are starting from: a broad area ("plastics in the ocean", "how AI chatbots answer maths questions"), a project you are stuck on, or an idea you want to test.
- Optionally: what the project is for (school science fair, extended essay, a club, a competition), how much time you have, and what equipment, data or software you can use. This decides what is feasible.
- Optionally: notes or articles you have read, pasted in, attached as a PDF or photographed.

I ask for missing details one at a time, only when I need them.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices. The student decides which ideas to pursue; Claude provides the structure, asks the questions and keeps the list.

1. **Find the starting point.** Ask whether the student is exploring a new area, stuck on a current project, or evaluating an idea they already have.
2. **Pick 2–3 frameworks** with the selection guide below. Say why each one fits.
3. **Walk through each framework step by step**, using its workflow in [references/frameworks.md](references/frameworks.md). Ask the student for the domain-specific inputs (what they know, have seen, care about). Do not fill every blank yourself.
4. **Generate candidates.** Aim for 10–20 raw ideas across the frameworks (Phase 1 below). Do not judge yet.
5. **Filter and rank** to the top 3–5 with the Converge filters (Phase 2).
6. **Refine the winner** into a two-sentence pitch and concrete next steps (Phase 3).

Key principles:
- Push for specificity. "Improve efficiency" or "study pollution" is not actionable; ask "of what, measured how, for whom?"
- Challenge assumptions. Ask "why?" at least three times.
- Keep a written list of every candidate, including rejected ones; they may recombine later. Show the running list at the end of each phase.
- Never invent facts about a field: if an idea depends on "nobody has done X" or "X was tried and failed", say this must be checked. If web search is available in this chat, use it to check quickly and cite what was found; otherwise mark it **(to check)** and suggest where the student could look (school library, Google Scholar, a teacher).

### Integrated workflow

**Phase 1: Diverge (generate candidates).** Goal: 10–20 ideas without filtering.
1. Scan for tensions (F3): list 5 trade-offs in the area.
2. Check what changed (F5): list 3 recent shifts (technology, data, cost, rules, behaviour).
3. Probe boundaries (F6): pick 2 popular methods or accepted claims and find where they might break.
4. Cross-pollinate (F4): pick 1 idea from a neighbouring field.
5. Compose or decompose (F9): combine 2 existing techniques, or split 1 apart.
6. Climb the abstraction ladder (F2): for each candidate, make an up, down and sideways variant.

**Phase 2: Converge (filter and rank).** Goal: the 3–5 strongest ideas.

| Filter | Question | Kill criterion |
|--------|----------|----------------|
| Explain-It Test (F10) | Can I state this in two sentences? | If no, the idea is not yet clear |
| Problem-First Check (F1) | Is the problem genuine and important? | If no one suffers from this, drop it |
| Simplicity Test (F7) | Is the complexity justified? | If a simpler approach works, simplify or drop |
| Stakeholder Check (F8) | Who benefits? Who might object? | If no clear beneficiary, drop it |
| Feasibility | Can I do this with the time, equipment and data I have? | If clearly infeasible, park it for later |

Show the result as a table: idea, which filters it passed, verdict (keep / simplify / park / drop) and a one-line reason.

**Phase 3: Refine (sharpen the winner).** Goal: turn the student's chosen idea into a concrete plan.
1. Write the two-sentence pitch (F10).
2. Name the core tension being resolved (F3).
3. Say which abstraction level the project sits at (F2).
4. List 3 concrete experiments, observations or analyses that would test the idea.
5. Anticipate the strongest objection and prepare a response.
6. Define a 2-week pilot (a small first try) that would show whether the idea is feasible.

Completion checklist:
- [ ] Two-sentence pitch is clear and compelling
- [ ] Problem is genuine (problem-first check passed)
- [ ] Approach is justified (simplicity test passed)
- [ ] At least one stakeholder clearly benefits
- [ ] Core experiments are specified
- [ ] Feasibility pilot is defined
- [ ] Strongest objection has a response

### Framework selection guide

| Your situation | Start with |
|----------------|------------|
| "I don't know what area to work in" | Tension Hunting (F3), then What Changed (F5) |
| "I have a vague area but no specific idea" | Abstraction Ladder (F2), then Failure Analysis (F6) |
| "I have an idea but I'm not sure it's good" | Explain-It Test (F10), then Simplicity Test (F7) |
| "I have a good idea but need a fresh angle" | Cross-Pollination (F4), then Stakeholder Rotation (F8) |
| "I want to combine existing work into something new" | Composition / Decomposition (F9) |
| "I found a cool technique and want to apply it" | Problem-First Check (F1), then Stakeholder Rotation (F8) |
| "I want to challenge conventional wisdom" | Failure Analysis (F6), then Simplicity Test (F7) |

### Common pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Novelty without impact | "No one has done X" but no one needs X | Problem-First Check (F1) |
| Incremental by default | The idea is "+2% on a benchmark" or "the same experiment with a different brand" | Climb the Abstraction Ladder (F2) |
| Complexity worship | The method has 8 parts, each helping a little | Simplicity Test (F7) |
| Echo chamber | All ideas come from the same few articles | Cross-Pollination (F4) |
| Stale assumptions | "This was tried and didn't work" (years ago) | What Changed (F5) |
| Single-perspective bias | Only one point of view considered | Stakeholder Rotation (F8) |
| Premature convergence | Committed to the first idea without exploring | Run the full Diverge phase |

When not to use this skill: if the student already has a well-defined research question and needs help with the experiment design, the method or a literature review, say so and help with that directly instead.

## Output

Work interactively. At the end of a session, give a summary in this shape:

```markdown
# Brainstorming summary: [area]

## Starting point
[exploring / stuck / evaluating] — [one line]

## Frameworks used
- F[n] [name]: [what it produced, one line]

## All candidates (Phase 1)
1. [idea] — from F[n]
...

## Shortlist (Phase 2)
| Idea | Explain-It | Problem-First | Simplicity | Stakeholder | Feasible | Verdict |
|------|-----------|---------------|------------|-------------|----------|---------|

## Chosen idea (Phase 3)
**Pitch:** [Sentence 1: problem and why it matters.] [Sentence 2: approach and why it works.]
**Core tension:** ...
**Abstraction level:** ...
**Three tests:** 1. ... 2. ... 3. ...
**Strongest objection and response:** ...
**2-week pilot:** ...
**To check:** [claims about the field that still need a source]
```
