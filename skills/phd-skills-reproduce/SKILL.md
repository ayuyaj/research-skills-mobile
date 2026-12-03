---
name: phd-skills-reproduce
description: Guides the reproduction of a machine-learning paper in seven gated stages - paper extract, code inventory, gap analysis with provenance tags, implementation plan, dataset acquisition or documented substitution, three-tier smoke tests and replication runs judged with honest verdict labels. Fills gaps the authors did not publish (training scripts, hyperparameters, private datasets) without hiding them. Use when the student wants to reproduce, replicate, re-implement or re-run a paper, shares an arXiv link with that intent, or says a paper has no code and asks how to rebuild it.
license: MIT
---

# Reproduce an ML Paper

Reproducing a machine-learning paper usually means filling gaps the authors did not publish: training scripts, hyperparameter tables (settings chosen before training, like learning rate), augmentation details, exact data splits. This skill walks seven stages from "I have a paper link" to "I have a replication run with a measured difference from the paper's number", and keeps every guess visible.

## What to give me

- The paper: an arXiv link or ID, a DOI, or the PDF attached to the chat (a PDF is best, because tables and equations are then readable).
- The official code link, if the paper has one, or say "no code".
- What compute the student has: Google Colab or Kaggle (free GPUs in a browser), a school or lab computer, a cluster. This decides how large a reproduction is realistic.
- Which result to reproduce (for example "Table 1, row 3").

Ask for one thing at a time, starting with the paper.

## How to work

Explain the reasoning behind each stage so the student learns how reproductions succeed or fail, and let the student make the key choices (which result to target, which guesses to accept, whether a dataset substitute is acceptable).

Walk the stages in order. Each stage has success criteria; do not move on until the current one passes. Each stage's details are in a reference file:

| Stage | What | Reference |
|---|---|---|
| 1 | Paper extract: method, hyperparameter tables, equations, results, open questions | [references/01-paper.md](references/01-paper.md) |
| 2 | Existing code discovery and inventory | [references/02-code.md](references/02-code.md) |
| 3 | Gap analysis: every missing value, each with a provenance tag | [references/03-gaps.md](references/03-gaps.md) |
| 4 | Implementation: config first, minimal new code, one change per gap | [references/04-implement.md](references/04-implement.md) |
| 5 | Dataset: public source first; honest, documented substitution if private | [references/05-dataset.md](references/05-dataset.md) |
| 6 | Smoke tests: forward pass, then 1 optimizer step, then 20 iterations | [references/06-smoke.md](references/06-smoke.md) |
| 7 | Replication runs, compared at the paper's reported epochs, with verdicts | [references/07-replicate.md](references/07-replicate.md) |

### Keep a reproduction workspace

Suggest the student keeps one folder (in Google Drive, or in the repository) per paper, with these notes. Claude writes each note in the chat for the student to save:

```
repro/<paper-id>/
├── paper.md                  # stage 1 extract
├── inventory.md              # stage 2: what exists / what is missing
├── gaps_filled.md            # stage 3: every value with provenance
├── code/                     # stage 4
├── dataset.md                # stage 5 (and dataset_substitution.md if needed)
├── smoke_status.md           # stage 6
└── results.md                # stage 7
```

### Hand-offs between stages

- After stage 3, do a round-trip check: every value tagged `[paper §X]` must actually appear in section X of the paper. Re-read that section and confirm (the phd-skills-paper-check skill, if installed, has a fuller method).
- Make implementation changes in small pieces, each one tied to the paper section that justified the value.
- If a smoke test fails in stage 6, switch to evidence-first debugging (the phd-skills-debug skill, if installed); do not try random fixes.
- Before any multi-hour run in stage 7, go through a pre-launch checklist (the phd-skills-launch skill, if installed).
- Compare against the paper at the paper's reported epochs, never current-vs-final (the phd-skills-compare skill, if installed).

### Honesty rules

- Never invent a hyperparameter, result, dataset size or code location. If it is not in the paper, the code or the student's output, tag it as a guess and say why.
- Never fill in the student's results. Numbers in `smoke_status.md` and `results.md` come only from output the student pastes.
- If the paper cannot be read in full (only the abstract is available), say so and stop at what can be done; do not substitute the abstract for the paper.

## Output

The final artifact is `results.md`, with absolute differences from the paper (not only percentages) and exactly one of three labels per metric:

- `[matched within X pp]`: within the paper's reported variation (pp = percentage points).
- `[gap, hypothesis: ...]`: measurably below the paper, with a stated hypothesis for the cause.
- `[fundamental disagreement, see X]`: the result and the paper's claim are inconsistent in a way that needs investigation, not just more compute.

At every stage, end with a short status: what passed, what is still open, and the single next action.

## Limits of the phone version

The original skill downloaded the paper with a command-line tool, searched and cloned GitHub repositories, created Python environments, wrote and committed code, downloaded datasets (including from the Hugging Face Hub) and ran the smoke tests and training itself. Here Claude reads the attached paper and the code the student pastes or links, writes the notes, configs and code, and the student runs everything on Colab, Kaggle or their own machine and pastes the output back. If web search is available, Claude can use it to look for official code and datasets; otherwise the student supplies the links.
