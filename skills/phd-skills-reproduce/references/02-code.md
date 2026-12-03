# Stage 2: Existing code discovery and inventory

Most papers publish some code. Almost none publish a complete training pipeline. The goal of this stage is to know exactly what exists and exactly what must be built.

## Find the code

1. **The paper's own link**, if `paper.md` lists one. Ask the student to open it and confirm it works.
2. **Search** if there is no link. If web search is available, search GitHub for the paper title and the arXiv ID; authors sometimes publish under a different name. Check that a high-star match's README refers back to this paper. Otherwise ask the student to search GitHub in their browser and share candidate links.
3. **Community reimplementations** are sometimes more complete than the official code. Treat them with care and note who wrote them.

Never invent a repository name or link.

## Inventory what is there

The student can browse the repository on GitHub in a phone browser and paste file lists or key files, or (if they have a computer or Colab) clone it with `git clone --depth 1 <repo-url>` and paste the folder tree. Then fill this table together:

| Component | Present? | Path | Notes |
|---|---|---|---|
| Model definition | y/n | `<path>` | Complete, or imports a private module? |
| Data loaders | y/n | `<path>` | Matches the dataset format the paper used? |
| Augmentation pipeline | y/n | `<path>` | Often missing or simpler than the paper |
| Loss function(s) | y/n | `<path>` | Compare with the equations in `paper.md` |
| Training loop | y/n | `<path>` | The piece most often missing |
| Optimizer + schedule | y/n | `<path>` | Often present but with different defaults |
| Evaluation scripts | y/n | `<path>` | Rarely matches the paper's evaluation protocol |
| Pretrained checkpoints | y/n | `<url>` | Often released even when training code is not |
| Configs | y/n | `<path>` | YAML / JSON / Python; note the structure |
| Reproduction instructions | y/n | `<README>` | Trust but verify; READMEs often lag the code |

Save this as `inventory.md`.

## Cross-check with the open questions

Go through `# Open questions` from stage 1:
- Some are answered by the code (the paper said "default settings", the code shows the values). Mark them "resolved by code at `<path>`".
- Some remain (no code, or code and paper disagree). Carry them to stage 3.

## Sanity-check the model definition

Even when model code exists, read it (the student pastes the relevant file):
- Does the architecture match the paper's figures?
- Are the layer sizes consistent with the paper's tables?
- Are there flags or features in the code that the paper never mentions?

Note mismatches in `inventory.md`. The code is usually the source of truth, but if the paper's claim depends on a feature missing from the code, that matters.

## Success criteria

- `inventory.md` has the full table.
- Every missing component has a planned location for stage 4.
- Every open question is either "resolved by code at `<path>`" or carried to stage 3.

If the inventory shows a complete training repository, the student may skip to stage 5, but only after one smoke test confirms it really is complete.
