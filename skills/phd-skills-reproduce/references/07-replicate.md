# Stage 7: Replication runs and comparison

The implementation works in the smoke tests. Now run at full scale (or at the largest scale the student's compute allows) and compare honestly with the paper.

## Plan the runs

- Minimum: one full run reproducing the paper's main result.
- Ideal: 3 seeds (different random starting numbers) for the main result, plus 1 run per important ablation.
- On a budget (free Colab or Kaggle GPUs): pick the ablations the paper itself treats as most important, or reproduce a smaller setting the paper also reports, and say so.

Write `run_plan.md`, one row per planned run:

| Run name | Goal | Config | Expected duration | Expected metric |
|---|---|---|---|---|
| `repro-main-seed0` | reproduce paper Table 1 row 1 | `configs/repro-default.yaml` | 24 GPU-hours | ~76.0% top-1 |
| `repro-main-seed1` | seed variation | `configs/repro-default.yaml seed=1` | 24 GPU-hours | ~76.0% top-1 |
| `repro-no-ema` | ablation: EMA off | `configs/repro-default-noema.yaml` | 24 GPU-hours | ~74.5% top-1 |

The expected metric comes from the paper; cite the table.

## Pre-launch checklist

Before every full run: compare the config against the previous reference run, check dataset and checkpoint paths exist, confirm monitoring is set up, give the run a descriptive name (`repro-main-seed0`, not `final-try`), and estimate the finish time in local time (and whether it fits in a Colab or Kaggle session, or needs checkpoint resuming). Do not skip this for "small" runs.

## Track progress at the paper's reported epochs

Do not only check the final number. Papers often report a learning curve or mid-training numbers. Compare at the same epochs (typically 25, 50, 75, 100), never the run's current value against the paper's final value. If the paper reaches 60% by epoch 50 and the run is at 45%, that is a useful warning before the run ends.

## Record results honestly

`results.md` is the final artifact. Fill it only with the student's pasted results. Example of the format:

```markdown
# Reproduction results

**Paper claim**: 76.0 ± 0.2 top-1 on ImageNet val (Table 1)

## Our runs

| Run | Final top-1 | Final top-5 | Wall-clock | Notes |
|---|---|---|---|---|
| repro-main-seed0 | 75.7 | 92.4 | 23.4 GPU-hr | clean run |
| repro-main-seed1 | 75.9 | 92.5 | 23.5 GPU-hr | clean run |
| repro-main-seed2 | 75.8 | 92.4 | 23.5 GPU-hr | clean run |

**Mean (3 seeds)**: 75.8 ± 0.1
**Paper claim**: 76.0 ± 0.2
**Difference**: -0.2 ± 0.2

## Verdict

**[matched within 0.3 pp]**, within the paper's reported variation.

## Ablations

| Ablation | Our difference | Paper difference | Notes |
|---|---|---|---|
| no EMA | -1.2 | -1.4 | same direction, slightly smaller |
| no mixup | -0.8 | -1.1 | same direction |
```

If a code tool is available, use it for means and standard deviations; otherwise compute them step by step and show the working. If a dataset substitute was used, link `dataset_substitution.md` and state that absolute numbers are not directly comparable.

## Three verdict labels

Use exactly one per metric:

- **`[matched within X pp]`**: within the paper's reported variation; if the paper reports none, within ±0.5 pp on top-1 accuracy or ±1 pp on noisier metrics.
- **`[gap, hypothesis: ...]`**: measurably below the paper, with a stated cause hypothesis (for example "smaller batch size without rescaling the learning rate; expect about 1 pp gap").
- **`[fundamental disagreement, see X]`**: contradicts the paper in a way config differences cannot explain; either a real reproduction failure or a claim that does not hold up.

Be honest. A reproduction that finds a gap is more valuable than one that fudges numbers to match.

## Record the process

In `results.md`, note how each stage was checked: gaps tracked in `gaps_filled.md` and round-trip checked (with date), smoke tests passed per `smoke_status.md`, runs launched after the pre-launch checklist, comparisons made at the paper's reported epochs.

## Success criteria

- At least one full replication run finished.
- `results.md` has a verdict label for each metric the paper reports (that was attempted).
- Gaps and disagreements have stated hypotheses, not just "we didn't match".
- The workspace is portable: someone with the same data could rerun `repro-main-seed0` from `configs/repro-default.yaml` and get the same number.
