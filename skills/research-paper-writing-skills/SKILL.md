---
name: research-paper-writing-skills
description: Improves the writing of research papers (especially machine learning, computer vision and NLP papers) with clear section structure, one-message paragraphs, reverse outlining, topic-sentence checks, claim-evidence alignment and a reviewer-style self-review. Use when drafting or revising an Abstract, Introduction, Related Work, Method, Experiments or Conclusion, polishing figures and tables, checking whether a paragraph flows, or self-reviewing a paper before submission.
license: MIT
---

# Research Paper Writing

Helps turn a research paper into a clear, reviewer-friendly draft: a strong story first, then one clear message per paragraph, then sentences that connect, with every big claim backed by evidence. Works for any paper; the examples come from machine learning and computer vision.

## What to give me

- The section or paper you are working on (pasted, attached as a PDF or document, or photos of pages), or notes if you are starting from scratch.
- What you want: draft a section, revise it, check whether a paragraph flows, polish a table or caption, or a full self-review before submission.
- For claim checks: your results (tables pasted as text are fine).

Ask for missing material one item at a time. If the paper's main idea isn't clear from what's given, ask for it first.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the template, the story and which claims to keep.

### Core workflow

1. **Clarify the paper's story before editing sentences.** In a few lines: the task, the technical challenge, the key insight or contribution, why it works, and the main evidence.
2. **Load only the section guide you need** from [references/section-guides.md](references/section-guides.md) (Abstract, Introduction, Related Work, Method, Experiments or Conclusion). Sentence patterns and annotated examples are in [references/examples.md](references/examples.md).
3. **Build a mini-outline** (3–7 bullets) before drafting prose.
4. **Rewrite paragraph by paragraph**, one message per paragraph.
5. **Reverse-outline each finished section** (see the clarity check below).
6. **Check every major claim** in the Abstract and Introduction against the experimental evidence.
7. **Run the adversarial self-review** in [references/paper-review.md](references/paper-review.md) on the full draft.

### Global principles

1. One paragraph, one message.
2. State the paragraph's message in its first sentence.
3. Make nouns self-contained: define a new term before reusing it.
4. Connect each sentence to the previous one by a clear relation: cause, contrast, consequence, refinement or example.
5. Review adversarially: read as a sceptical reviewer.
6. Treat visual quality as content, not decoration: a clean teaser figure (the first figure, showing the basic idea) and a clean pipeline figure.
7. Readable, minimal-ink tables (no vertical lines, few horizontal rules).
8. Consistent, tidy formatting and stable terminology across the whole paper.

### Paragraph clarity check (use whenever asked "does this flow?")

1. **Read as an outsider.**
   - Does the paragraph have one explicit message?
   - Does the first sentence say what the paragraph will do?
   - Are key nouns and terms understandable without hidden context? Would a classmate, or someone outside the field, follow the vocabulary?
   - Does each sentence connect to the one before?
2. **Reverse-outline the section.**
   - Write the section's thesis or main claim.
   - Write each paragraph's topic sentence.
   - Under each, list the evidence or explanation points.
   - Check that every topic sentence maps to the thesis and every point maps to its topic sentence.
   - Revise or remove any paragraph that doesn't map cleanly. If the outline is hard to write, the thesis or topic sentences are probably unclear.
3. **If flow is still weak**, add temporary headings and explicit transition words while revising, then remove the headings that aren't needed. Transition words by relation:
   - cause/effect: as a result, because, consequently, hence, therefore, thus
   - comparison: likewise, similarly, in the same way
   - contrast: although, however, in contrast, instead, nevertheless, yet
   - example: for example, for instance, such as, in fact
   - time/order: first, then, next, meanwhile, finally
   - summary: in short, overall, to summarise
   A transition word can show a relation that exists; it cannot create a missing one.

### Execution rules

1. Make a mini-outline before drafting prose.
2. In each method subsection, include motivation, design and technical advantage where they apply.
3. Don't write the work as an incremental patch of a naive baseline (first presenting a simple solution, then "improving" it). Lead with the technical challenge and the insight.
4. Keep terminology stable across the paper.
5. If a claim can't be supported by results, weaken or remove it. Never invent results, numbers or citations; if evidence is missing, mark the claim "needs evidence".
6. Before finalising, answer the five-dimension self-review list and revise for unresolved items.
7. Load only the section guide needed for the current edit, not all of them.

## Output

When drafting or rewriting a section, return:

1. **Section outline** (3–7 bullets).
2. **Revised paragraphs**, each labelled with its role (opening / challenge / method / advantage / evidence / limitation). Keep the student's format (LaTeX in a code block, or plain prose).
3. **Self-review checklist**: clarity, flow, terminology consistency, unsupported claims, missing evidence (each marked ok / fix).
4. **Claim-evidence map** for each major claim in the revised text:

```text
Claim: ... | Evidence: Table 2, row 3 (or "none yet") | Status: supported / needs evidence
```

For a flow check: the reverse outline as a nested list, then the paragraphs that don't map, with fixes.

For a full self-review: the table from the paper-review reference, each question marked pass / needs revision / needs new experiment with the evidence location.

## Limits of the phone version

The original pointed Claude to local reference and example files on disk; here they are bundled as condensed references. Long verbatim excerpts from published papers in the original example bank, and a copied writing-centre handout on flow, were replaced by short annotated patterns and a summary of the same strategies.
