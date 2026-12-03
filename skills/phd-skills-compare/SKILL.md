---
name: phd-skills-compare
description: Compares machine-learning training runs fairly by aligning them at the same epoch or step (never the current step of one run against the final value of another) and by keeping proxy metrics separate from the downstream target. Also ranks many runs, analyses ablations and writes experiment reports from metrics the student pastes or exports. Use when the student asks to compare runs, check whether a run is on track against a baseline, rank experiments, analyse ablations, summarise training results or write an experiment report.
license: MIT
---

# Compare Training Runs Fairly

Helps compare machine-learning training runs without the most common mistake: saying "run A is 4 points behind the baseline" when run A is at epoch 11 of 100 and the baseline number comes from epoch 100. A run that is still training cannot be judged against a finished one. This skill enforces same-epoch comparison.

If the question is really "why did this run fail or diverge?", switch to debugging first (the phd-skills-debug skill, if installed).

## What to give me

- The **full names** of the runs to compare, and which one is the baseline (the reference run).
- The **metric history**, not just the final number: paste a table (epoch or step, metric values), upload a CSV export, or share a screenshot of the curves. Exports from Weights & Biases (wandb), TensorBoard, MLflow, Neptune or a results file all work.
- Which metric is the cheap **proxy** tracked during training and which is the **downstream target** the project really cares about (explained below), if known.

If the student does not know where their metrics live, ask which tool they used, then explain how to export the history from it. Ask for one thing at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide which runs and metrics matter.

### 1. Identify the runs

Get full, descriptive run names, not shortcodes. If the student says "run-b vs the baseline", clarify which run exactly (project and run id) and which baseline (baselines often have several variants).

### 2. Get the metric history, not just the final value

You need the full curve. Final-value-only comparisons hide how fast each run is learning. If only final values are available, say so and limit the conclusions.

If the student can run code (Colab is free in a phone browser), offer a short export snippet for their tracker, for example for wandb:

```python
import wandb
api = wandb.Api()
run = api.run("entity/project/run-id")
history = run.history(samples=10000)   # full history, not the summary
history.to_csv("run_history.csv")
```

For TensorBoard, the event files can be read with `EventAccumulator` from `tensorboard.backend.event_processing.event_accumulator`. For a custom results file, ask for one sample and work from its actual format.

### 3. Find the current step of the run being judged

The run still training (or being evaluated) is the "student run". Take its current epoch or step from the last row of its history.

### 4. Slice the baseline at the same step

This is the critical step. If the baseline went to epoch 100 and the student run is at epoch 11, read the baseline's metrics **at epoch 11**, not at epoch 100. If the baseline has no exactly matching step, interpolate or take the nearest step, and say which you did.

If a code tool is available in this chat, use it on the pasted or uploaded data; otherwise read the values from the table and show which rows were used.

### 5. Keep proxy and downstream metrics separate

- A **proxy metric** is cheap and computed during training (loss, perplexity, kNN accuracy on features). It tracks progress.
- A **downstream target** is what the project actually optimises (fine-tuned accuracy, task F1 score), usually computed rarely or only at the end.

A run that lags on the proxy may still catch up on the target. Report both, separately:

```
                        | student (ep 11) | baseline (ep 11) | delta |
| proxy (kNN top-1)     | 36.4%           | 38.9%            | -2.5  |
| downstream (linear)   | not yet         | 42.1%            | n/a   |
```

If only proxy data exists, say so explicitly. Never declare a winner from the proxy alone.

### 6. Use full run names everywhere

In every line of the report write full names, e.g. `imagenet-resnet50-baseline-bs256 vs imagenet-resnet50-distill-from-vit-l`, never `run-a vs run-b`. Nobody remembers shortcodes later.

### Anti-patterns to flag

- "X is behind the baseline by 4 points" without saying at which step. Almost always wrong.
- "X has converged" without showing the last five epochs of the curve.
- "Best run is Y" based on a metric logged differently across runs (different averaging, different evaluation set).
- One run per setting (single seed) treated as definitive. Note the variation between seeds if known; otherwise label it "single seed". (A seed is the random starting number; different seeds give slightly different results.)
- Any number not in the student's data. Never fill gaps with guessed values.

## Output

A compact comparison table per metric pair (proxy and downstream), each row aligned at the student run's current step, each cell traceable to a run and step. End with one or two sentences of interpretation. "The student run is on track to catch up by step N, projected from its current slope" is a useful framing; "winning" or "losing" is rarely justified before training finishes.

### Beyond two runs

**Ranking many runs.** Compare on more than the main metric: main metrics (accuracy, F1, loss), training behaviour (how fast and how smoothly it learned), resource use (GPU hours, memory, cost) and hyperparameter differences (settings chosen before training, like learning rate). Identify the best run overall, the best per metric, the most efficient (best metric per GPU hour) and runs that crashed or behaved oddly.

**Ablation analysis** (an ablation removes or changes one part to see how much it matters):
1. Identify the baseline run.
2. For each ablation, compute the change from the baseline (at the same step).
3. Rank by size of effect.
4. Check for interaction effects: changing A and B together may not equal the effect of A plus the effect of B.

**Experiment report**, when asked for a summary:

```markdown
## Experiment Report

### Overview
- Total runs: N
- Date range: start to end
- Best result: [metric] = [value] (run [full name])

### Results Table
| Run | Step | Config difference | Proxy | Downstream | GPU hours | Status |
|-----|------|-------------------|-------|------------|-----------|--------|

### Key Findings
1. [Finding with evidence]
2. [Finding with evidence]

### Recommendations
1. [Next experiment to try, with justification]
```

Align every Results Table row at the same step and keep proxy and downstream apart.

**Monitoring.** If the student wants to keep an eye on a running job, suggest what to check each time (is it still running, is the log still updating, has the metric moved, any loss spike, NaN or out-of-memory error) and offer to compare a fresh export whenever they paste one.

## Limits of the phone version

The original skill detected the tracker from the project's files and environment, pulled histories through tracker APIs, set up a recurring monitoring job with notifications, and could post tables to a GitHub tracker issue. Here the student exports or pastes the metric history, Claude does the aligned comparison in the chat (with a code tool if available), and monitoring becomes a checklist the student repeats.
