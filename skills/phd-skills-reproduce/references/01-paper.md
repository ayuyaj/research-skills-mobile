# Stage 1: Paper extract

Turn the paper into a structured extract before doing anything else. Working from a clean extract is much faster than re-scrolling the PDF for every hyperparameter question.

## Inputs

- The paper PDF attached to the chat (best), an arXiv ID or link (keep the version suffix such as `v3`, so the text matches the student's copy), an OpenReview or proceedings link, or a DOI.
- If web search or fetching is available in this chat, it can be used to open the arXiv page or its HTML version (`https://arxiv.org/html/<id>`, useful for equations and tables). Otherwise ask the student to attach the PDF.
- If only the abstract can be obtained, report that and ask for the full paper. Do not substitute the abstract for the paper.

## Steps

### 1. Check the paper

Look at the rendered pages (or ask for photos or screenshots) for equations, figures and table values that copied text may scramble. Check author names, venue and year against the paper itself. If the paper links to code, note the link; if web search is available, check that a candidate repository links back to the paper before calling it "official".

### 2. Write `paper.md`

A structured extract with these sections. Copy the paper's wording; do not paraphrase yet.

```markdown
# <Paper Title>

**arxiv**: <id>
**venue**: <conference/journal/year>
**authors**: <full author list>
**code**: <official repo url, or "none">
**abstract**: <verbatim>

## Method (verbatim from the method sections)
<relevant passages>

## Hyperparameter tables (verbatim)
<every table listing training settings, dataset statistics, evaluation setup>

## Algorithm boxes (verbatim)
<every numbered algorithm or pseudocode block>

## Loss formulation (with equation numbers)
<every equation the method refers to, with its number>

## Results tables (verbatim)
<the main result table and the ablations>

## Caveats / negative results / mentioned-but-not-shown
<sentences like "we found", "in our experiments", "with X we observed" - these often hide
critical implementation details>
```

For long papers, copy the key passages and point to page and section for the rest.

### 3. Note what is missing

End `paper.md` with an `# Open questions` section listing every gap noticed while reading, for example:

- "Optimizer betas not given; only 'AdamW with default settings'."
- "Augmentation order unclear: is cutout before or after normalisation?"
- "Evaluation protocol refers to appendix B, which is not in the arXiv version."

These are the inputs to stage 3.

## Success criteria

- `paper.md` has all six sections filled in.
- `# Open questions` has at least 3–5 items. Most papers have many; zero means the reading was not careful enough.
- You can say "what this paper actually does" in one paragraph from `paper.md` alone.

If the paper has official code, note its link but do not inventory it yet: that is stage 2.
