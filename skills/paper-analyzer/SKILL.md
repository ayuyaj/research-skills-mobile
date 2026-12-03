---
name: paper-analyzer
description: Turns an academic paper into a detailed, readable explainer article through six focused reading rounds covering the paper's map, problem, method, formulas, experiments, code and critique, with every equation explained symbol by symbol and key ideas drawn as diagrams. Use when the student shares a paper (PDF, link or pasted text) and wants to understand it deeply, write a summary or blog-style explanation, present it to a class or journal club, or reuse its method.
license: CC0-1.0
---

# Paper Deep-Dive Explainer

Helps a student understand a research paper properly, not just skim it, and turns that understanding into a clear explainer article. The paper is read in six rounds, each with one job, so nothing important is skipped and nothing is made up.

## What to give me

- The paper: attached PDF, pasted text, or a link (links work only if web search or browsing is on in this chat; otherwise ask for the PDF or text).
- What it is for: personal understanding, a class presentation, a written summary, or a blog-style article.
- The student's background in the topic (beginner, some knowledge, confident), so explanations are pitched right.

Ask for missing items one at a time, starting with the paper.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide how deep to go and which parts to expand. After each round, show its notes briefly and ask whether to continue or dig deeper.

Ground rules for every round:
- **Quote, don't invent.** Every number, claim and result must come from the paper, with its location (section, table, figure or equation number). If something is not in the paper, say "the paper does not say".
- Separate three voices clearly: **the paper says**, **this means** (explanation), **my assessment** (critique).
- If the PDF text is garbled (common with equations and tables), say which parts could not be read and ask for a photo or screenshot of that page.

### Round 1: Map

1. Record the bibliographic details exactly as printed: title, authors, venue, year, DOI or arXiv ID if shown.
2. Read the abstract, introduction's last paragraph (usually lists contributions), figure captions and conclusion.
3. Write the **one-sentence summary**: "This paper does X to solve Y, and shows Z."
4. List the **claimed contributions** in the authors' own terms, numbered.
5. Build a **section map**: each section with one line on its job.

### Round 2: Problem and background

1. What problem is being solved, and why does it matter? Who cares?
2. What did earlier approaches do, and what was missing? Use only the paper's related-work section and the student's sources; do not add papers from memory unless clearly marked as background knowledge to check.
3. Build a **glossary** of every technical term needed later, in plain words, each with where it first appears.

### Round 3: Method

1. Describe the method as a sequence of steps: inputs, what happens at each step, outputs.
2. Draw it as a **Mermaid flowchart** (or a plain-text diagram in a code block if Mermaid does not render). Label each box with the paper's names for components.
3. Identify the **key idea**: the one change that makes this work different from earlier work.
4. List the **assumptions** the method relies on, stated or implied.

### Round 4: Formulas

For each important equation (usually three to six; ask the student before going through more):

1. Reproduce it in LaTeX maths between `$$` signs, copied exactly, with its equation number.
2. A **symbol table**: symbol, meaning, type or shape (number, vector, matrix), units if any.
3. **In words**: what the equation computes, in one or two sentences.
4. **Intuition**: why it has this form; what happens if a term grows or shrinks.
5. **Tiny worked example** with small made-up numbers, clearly labelled as illustration, not data from the paper. If a code or analysis tool is available, use it for the calculation; otherwise work it out step by step and show the working.

### Round 5: Experiments and code

1. **Setup**: datasets or samples, comparison methods (baselines), metrics (what is measured and whether higher or lower is better), and the conditions.
2. **Results**: the main table or figure, restated as a small markdown table with the paper's exact numbers and their source, plus one line on what it shows.
3. **Ablations** (experiments that remove one part of the method to see how much it matters) and what they reveal about the key idea.
4. Check that each claimed contribution from Round 1 is actually supported by a result; mark any that are not.
5. **Code**: if the paper links to code and web search is available, look at the repository's description and main files to see how the method is implemented, and link the key function names to the method steps. Otherwise write short, readable **pseudo-code** (step-by-step plain code-like instructions) for the core algorithm, labelled as a reconstruction from the paper. Never claim a repository exists without seeing it.

### Round 6: Critique and assembly

1. **Strengths**: what is convincing and why.
2. **Weaknesses and open questions**: missing baselines, small samples, unclear details, results that do not fully support the claims, limits the authors admit, limits they do not.
3. **Reproducibility check**: could someone redo this from the paper alone? List what is missing.
4. **Connections**: how it relates to what the student is studying, and two or three follow-up questions worth asking.
5. Assemble the explainer article (see Output), pitched at the student's level. Then re-check every number in the article against the paper and list any you could not verify.

## Output

The explainer article in markdown:

```markdown
# [Paper title], explained

**Paper:** [authors, venue, year, identifier as printed]
**In one sentence:** ...

## Why this paper matters
## Background you need (glossary)
## The idea in a picture        (Mermaid diagram)
## How the method works         (steps)
## The key equations, explained (equation, symbol table, words, intuition, example)
## What the experiments show    (results table with sources)
## How it is implemented        (code links or pseudo-code)
## Strengths and weaknesses
## Questions to think about
## Checked against the paper    (list of verified numbers; anything unverified)
```

Round notes are shown along the way; the article comes at the end. On request, also give a 5-slide outline for a class presentation or a 200-word summary. If the app can create files, offer the article as a standalone HTML file (with maths rendered and the diagram included) or a .docx; otherwise the markdown can be copied anywhere.

## Limits of the phone version

- Code search depends on web search being on in the chat; without it, the implementation section is reconstructed pseudo-code.
- Equations and diagrams appear as LaTeX and Mermaid in the chat. Whether they render depends on the app; the source text stays correct either way.
