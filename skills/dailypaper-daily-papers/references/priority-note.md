# Priority note for a must-read paper

Write one note per must-read paper. Read and check the evidence first; present the verdict first.

## Rules

- **Full text first.** Read the arXiv HTML or PDF (web access) or the PDF the student attaches. If only the abstract is available, label the note "partial reading (abstract only)" and list what is missing.
- **Nothing left out.** Count the paper's figures, equations and tables; the note contains all of them. Tables keep every row and column with exact numbers. Mark anything inaccessible.
- **Equations**: name, exact LaTeX in a `$$` block with blank lines around it, meaning, every symbol defined. Check for: variable clashes (a summation index reused as a free variable), equation not matching the text (e.g. stop-gradient described but missing), inconsistent notation, wrong limits, missing operators ($\mathbb{E}$, $\nabla$).
- **Figures**: `### Figure N: <original caption>`, a verified image link if available (arXiv URL rule), and an explanation. Otherwise describe it and write "image not embedded".
- **Concepts**: link technical terms at first mention as `[[Concept]]`.
- **No invented content**: no made-up modules, numbers, affiliations or links; write "not reported".

## Critical verdict (first section after the title)

- **Actual novelty**: what is new compared with specific earlier work (mechanism, combination, data, scale, engineering trade-off). Bound the claim if earlier work could not be checked.
- **Strongest evidence**: the most convincing result, its comparison conditions, and the exact claim it supports.
- **Key gap or boundary**: the confound, missing ablation, unfair baseline, cost or generalization limit that matters most. Unread material is "unverified", not missing. If no real flaw is found, state the validated scope instead of inventing one.
- **Verdict**: worth close reading / useful idea needing more evidence / limited added value / not recommended for now, with what to learn and whether to reproduce. 🔥 / 👀 / ⚠️ / 🫠 labels are optional and never replace reasons.

Keep the authors' claims, the evidence and your inference separate, and anchor judgments to sections, figures, tables or equations.

## Template outline

```markdown
---
title: "<original title>"
method_name: "<MethodName>"
authors: [<authors>]
year: <year>
venue: "<verified venue or preprint>"
tags: [<3-8 lowercase-hyphenated tags>]
source_url: "<URL and version actually read>"
reading_coverage: "<full | partial: …>"
created: <date>
language: en
---

# Paper notes: <Title>

## Critical verdict
> **Verdict**: <decision, what to learn, reproduce or not, with reasons>
### Actual novelty
### Strongest evidence
### Key gap and scope
### Potential improvements
### Reproducibility
- [ ] Code available  - [ ] Pretrained models  - [ ] Training details sufficient  - [ ] Datasets accessible  (tick only verified items)

## Metadata
| Field | Details |
|---|---|
| Affiliations | … |
| Date | … |
| Baselines | [[…]] |
| Links | Paper / Code (verified only) |

## One-sentence summary
## Core contributions
## Background and motivation (problem · limits of prior work · motivation)
## Method (architecture: inputs, backbone, core modules, outputs, parameters; then each real module)
## Key equations (every equation)
## Figures and tables (every figure, every table with interpretation)
## Experiments (datasets and tasks table · implementation details · results)
## Related notes (built on · compared against · related methods · hardware and datasets)
## Quick reference (core idea · method · result · verdict · code)
```

Name the note after the method or model (e.g. `Pi05.md`), from the title or the "we propose …" sentence.
