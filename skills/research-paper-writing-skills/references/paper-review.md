# Paper self-review (adversarial)

Goal: find rejection risks early and fix them before submission. Assume reviewers will probe every weak point.

## Critical rule

Every major claim, especially in the Abstract and Introduction, must be (1) technically correct and (2) explicitly supported by experimental evidence. If not, add evidence or weaken or remove the claim.

## What usually gets a paper accepted

1. Sufficient contribution: a new task, pipeline, module, design choice, experimental finding or insight.
2. Better performance than prior methods under fair comparisons.
3. Enough comparison experiments and ablation studies.

## Common rejection dimensions

| Dimension | Typical failure signals |
| --- | --- |
| 1. Insufficient contribution | 1.1 The targeted failure cases are too common. 1.2 The technique is already well explored; the gain is predictable. |
| 2. Unclear writing | 2.1 Missing technical details; not reproducible. 2.2 A module lacks clear motivation. |
| 3. Weak empirical effect | 3.1 Only marginal improvement over prior methods. 3.2 Better than before, but absolute performance still not strong. |
| 4. Incomplete evaluation | 4.1 Missing ablations. 4.2 Missing important baselines or metrics. 4.3 Datasets too simple to prove it works. |
| 5. Problematic method design | 5.1 Unrealistic experimental setting. 5.2 Technical flaws; the method seems unreasonable. 5.3 Not robust; needs per-scenario hyperparameter tuning. 5.4 New design adds bigger limitations than benefits (negative net value). |

## End-of-paper self-review questions

### 1. Contribution
1. What new knowledge does the paper give readers?
2. Is it solving a meaningful failure case, not a trivial or common one?
3. Is the technical idea genuinely non-obvious beyond well-explored practice?
4. Is the gain surprising or insightful rather than predictable?
5. Is there at least one clear novelty type (task, pipeline, module, design finding, insight)?

### 2. Writing clarity
1. Could a knowledgeable reader reproduce the method from the paper?
2. Is there enough technical detail for each key module?
3. Is every module's motivation explicit and linked to a challenge?
4. Are terms and notation consistent across sections?
5. Does each paragraph carry one clear message with smooth transitions?

### 3. Experimental strength
1. Are improvements over strong baselines meaningful, not just tiny?
2. Is absolute performance competitive for the target venue?
3. Are gains consistent across datasets, settings and metrics?
4. Are strengths and failure cases both reported honestly?

### 4. Evaluation completeness
1. Are there ablations for all key design choices?
2. Are all strong, recent baselines included under fair settings?
3. Are metrics standard and sufficient?
4. Are datasets and scenarios challenging enough?
5. Are comparison and ablation protocols clearly documented?

### 5. Method design soundness
1. Is the experimental setting realistic?
2. Any hidden technical defects or unreasonable assumptions?
3. Robust without heavy per-case retuning?
4. Do benefits outweigh added complexity and new limitations?
5. Could a reviewer reasonably argue the net benefit is negative?

## Adversarial workflow

1. Read the paper as a sceptical reviewer.
2. Answer every question above with explicit evidence from the paper (section, figure or table).
3. Mark each `pass`, `needs revision` or `needs new experiment`.
4. Revise claims, writing, experiments or scope accordingly.
5. Repeat until no major rejection risk remains.

Output table:

| # | Question | Evidence in paper | Status | Action |
| --- | --- | --- | --- | --- |
| 1.1 | What new knowledge… | Intro para 4; Table 2 | pass | — |

Base every "pass" on something actually in the paper; never assume results that aren't shown.
