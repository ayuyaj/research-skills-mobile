---
name: archora-hypothesis
description: Generates 4–6 falsifiable, testable research hypotheses from the student's own notes, documents or research content, each rated by how well the material supports it. Use when the student asks to brainstorm hypotheses, turn notes into research questions, find testable predictions, or spot patterns across their notes. Not for general questions where no structured hypothesis output is needed.
license: MIT
---

# Hypothesis Generation

Turns a student's notes and sources into a short set of clear, testable hypotheses, each traced back to the material it came from.

## What to give me

- Notes, an article, a summary or a project idea, pasted into the chat, attached as a PDF or document, or photographed (handwritten notes work).
- Optionally, the subject and what the project is for (e.g. a biology class investigation or a science fair), so the hypotheses are testable with the resources the student has.

If the material is too thin to support hypotheses (one or two sentences), ask for more before generating. Ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose which hypothesis to pursue.

1. **Read the content.** Go through everything the student provided.
2. **Find themes.** List the recurring concepts, claims, relationships between things, and open questions.
3. **Generate 4–6 hypotheses.** Each one predicts a specific relationship between things that can be measured (variables: anything that can change or be measured, like temperature or test score).
4. **Rate confidence** HIGH / MEDIUM / LOW by how well the student's material supports each one (see below).
5. **Present** in the format under Output.

### Confidence levels

- 🔴 **HIGH**: directly supported by several parts of the material.
- 🟡 **MEDIUM**: partly supported, or needs an inference across sources.
- 🟢 **LOW**: speculative but worth investigating; little direct support.

### Quality criteria

- **Falsifiable**: an experiment or observation could prove it wrong. Avoid "X may affect Y", which nothing can disprove.
- **Specific**: names measurable variables, not vague ideas.
- **Grounded**: traceable to the content the student gave, not general knowledge. Point to where in the material it comes from.
- **Novel**: connects ideas across sources rather than restating the obvious.

Never invent sources, findings or numbers. If a hypothesis relies on background knowledge that isn't in the student's material, say so in its rationale.

## Output

```markdown
# 🧪 Hypothesis Analysis

## Summary
[2–3 sentences on the main themes and what the hypotheses cover]

## Generated Hypotheses

### 🔴 [Hypothesis title] — HIGH confidence

**Hypothesis:** [Specific, falsifiable statement with a measurable prediction]

**Rationale:** [Which parts of the notes or sources support this]

**How to test it:** [One sentence: what to measure or compare]

**Testable:** Yes | **Confidence:** HIGH

---

### 🟡 [Hypothesis title] — MEDIUM confidence
...
```

### Example

**Input:** notes on how light affects plant growth.

**Good hypothesis:**
> "Bean seedlings grown under 12 hours of light per day will be at least 20% taller after 14 days than seedlings grown under 6 hours per day."

**Poor hypothesis:**
> "Light is important for plants." ← not falsifiable, too vague
