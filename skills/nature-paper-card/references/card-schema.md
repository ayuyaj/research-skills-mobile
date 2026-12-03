# Paper Card Schema, Provenance Labels and Idea Gates

## Part A: the 16 sections

Use all headings in this order (translate them if the student writes in another language). Keep a section short when the paper doesn't need more. Write `Not applicable` with a reason, or `Not assessable from supplied material`, rather than inventing content.

### 01 Basic Information
Title, authors and affiliations, venue (journal or conference), year, paper type, field, keywords, DOI or arXiv ID, code, dataset, reading date, and how the paper relates to the student's project. Mark unavailable fields.

### 02 One-Sentence Summary
One sentence: what problem, what approach, through what mechanism, with what bounded result. No promotional adjectives.

### 03 Research Question
The concrete problem; why it matters; why existing approaches fall short; one precise "Can ... ?" research question when appropriate.

### 04 Research Background and Development Path
Stages, representative approaches, their advantages and limits, and where the paper places itself. Label whether this path was externally verified or only framed by the paper.

### 05 Core Pain Points Identified by the Paper

| Pain point | Manifestation | Cause or author explanation | Evidence from the paper |
|---|---|---|---|

Do not turn an author's explanation into an established root cause without evidence.

### 06 Core Idea
Separate: (1) the surface method; (2) the core insight; (3) a possible general lesson, labelled `[Analysis]`.

### 07 Method Overview
Input, output, modules, training, tools, feedback loop and assumptions, plus a text flow from input to output.

### 08 Core Module Breakdown

| Module | Function | Why it is needed | Input and output | Supporting evidence | Known or expected effect of removal |
|---|---|---|---|---|---|

Distinguish measured ablation effects from expected effects.

### 09 Essential Formulas and Symbols
Only formulas essential to understanding. For each: the formula, what each symbol means, its purpose, the intuition, and a source pointer. `Not applicable` when there are none.

### 10 Experimental Design and Evidence Chain
First record datasets or population, scale, metrics, baselines, budget, backbone or instrument, oracle inputs (information given to the method that it would not have in real use) and evaluation protocol. Then:

| Experiment | Claim tested | Comparison and conditions | Result | Supported conclusion | Unsupported stronger conclusion | Source |
|---|---|---|---|---|---|---|

### 11 Correct Interpretation of the Conclusions
Check task scope, oracle or ground-truth inputs, whether it works end to end, compute cost, dependence on historical data, dependence on a particular model, hardest cases, population or domain boundary, and uncertainty. End with a bounded restatement of the main result.

### 12 Limitations Explicitly Acknowledged by the Authors
Only limitations the authors state:

| Limitation | Specific manifestation | Future direction proposed by the authors | Source |
|---|---|---|---|

If none are explicit, write `No explicit author-acknowledged limitation was found in the supplied source.` and leave the table out. Optionally add a separate subsection `Related constraints noted by the authors`, saying these are not presented as formal limitations.

### 13 Critical Analysis

| `[Analysis]` Observation | Potential issue or alternative explanation | Why it matters | How to test it | Basis |
|---|---|---|---|---|

Only specific, falsifiable concerns. Not a formal reviewer report.

### 14 Knowledge Learned
Transferable concepts, methods, formulas and experimental designs. If not supplied by the student, title the subsection `Agent-derived knowledge candidates`.

### 15 Connections to Existing Knowledge
Links to verified external literature, the student's own knowledge (`[User]`), or clearly marked candidate directions: similarities, combinations, conflicts, transferable domains, only when supported.

### 16 Research Ideas
Title Claude's ideas `Agent-derived research candidates`. For each: name; originating limitation or observation (with source pointer); core hypothesis; delta from the paper; initial method; validation; possible failure modes; innovation status (`unverified`, `partially checked` or `prior-art checked`).

## Part B: provenance labels

| Label | Meaning | Required support |
|---|---|---|
| `[Paper]` | The paper explicitly reports or claims this | Page, section, figure, table or equation pointer |
| `[External]` | A source outside the paper supports this | Direct citation or URL actually found |
| `[Analysis]` | Claude infers this from identified evidence | Reasoning plus source pointers |
| `[Hypothesis]` | A testable but unverified explanation or idea | Proposed test and what would falsify it |
| `[User]` | The student supplied this judgement or connection | The student's statement |

Do not write Claude's analysis in the student's voice. Where a section asks for the student's knowledge or ideas and none were given, use `Agent-derived candidate`.

### Pointer formats

```text
[Paper: PDF p. 3 (printed p. 24959), Fig. 2]    page-grounded; printed page optional
[Paper: PDF p. 6, Table 2]
[Paper: Eq. 6]
[Paper: Methodology, Symbolic Parsing]           structure-grounded
[Paper: Figure 2]
[Paper: Abstract]                                source-limited
[Paper: User-provided excerpt]
```

`PDF p. N` always means the Nth page of the file. Printed page labels may be declared once in the header instead of in every pointer. Never invent line numbers. A location that is unknown is cited structurally, never as page 1.

### Claim-strength verbs

Match the verb to the evidence:

- `reports`, `observes`, `is associated with`;
- `supports`, `is consistent with`;
- `suggests`, `does not distinguish`;
- `demonstrates necessity` only with a valid intervention or ablation;
- `demonstrates sufficiency` only with evidence that establishes sufficiency;
- `causes` only when the study design supports causal inference.

### Paper framing versus verification

Prefix unverified field history with `[Paper-framed; external verification not performed]`. Do not call a method first, novel, state of the art or unprecedented just because the authors do.

### Contradictions

When text, tables, figures or supplements disagree: record both values and their locations; do not silently choose one; mark the affected conclusion uncertain; say what would resolve it.

## Part C: research idea gates

Every idea in section 16 must pass all six.

1. **Traceability:** tied to a specific limitation, failure case, assumption, contradiction or unexplained result, with its source pointer.
2. **Hypothesis:** a proposition that could be false. Reject vague ideas like "improve efficiency" or "use a larger model".
3. **Delta:** exactly what changes relative to the paper: representation, mechanism, data, objective, feedback, evaluation, or a deployment constraint.
4. **Validation:** comparison, controlled variables, metric, dataset or population, expected observation, falsifying result, and budget when relevant.
5. **Failure:** at least two plausible reasons it may fail (attribution error, confounding, instability, cost, data scarcity, invalid assumptions).
6. **Novelty language:** use `candidate idea`, `hypothesis`, `possible extension`, `prior-art search required`. Never `novel`, `first`, `unexplored` or a numeric innovation score unless a prior-art search was done and cited.
