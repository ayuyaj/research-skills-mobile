---
name: phd-skills-launch
description: Runs a pre-flight checklist before a long machine-learning training job - config diff against a reference run, descriptive run naming, path checks, monitoring, time estimate and code version - plus a cleanup order for restarts and kills, and a standard layout for experiment tracker issues. Works on configs, commands and outputs the student pastes. Use when the student is about to launch, start, restart or kill a multi-hour training run, wants a launch command reviewed, or wants to format or update a research tracker issue.
license: MIT
---

# Pre-Flight Checklist for Long Training Runs

Long training jobs are expensive to lose. A 12-hour run that crashes at epoch 3 because of a wrong dataset path, or a forgotten default setting, wastes a whole day of computer time (and, on Colab or Kaggle, a whole day of free GPU quota). This skill walks six quick checks before the run starts.

For writing or updating an experiment tracker issue (a GitHub issue that records experiments), follow [references/tracker-issues.md](references/tracker-issues.md).

## What to give me

- The **launch command** or notebook cell that starts training.
- The **config** (the settings file, often YAML or JSON) for the new run, and the config of a previous **reference run** to compare against.
- Where it will run (Colab, Kaggle, lab computer, cluster) and roughly how long one epoch takes.
- For a restart or kill: the run's name and where its files and tracker entry live.

Ask for these one at a time, starting with the command and config.

## How to work

Explain the reasoning behind each check so the student learns why launches fail, and let the student decide whether to fix or knowingly waive each failed check.

### 1. Config diff against a reference run

The most expensive failure is launching with the wrong settings. Ask for the most recent config that resembles the intended run (same model family, same task). Compare the two line by line. If the student can run commands, they can produce the diff themselves:

```bash
diff -u configs/baseline_v1.yaml configs/intended.yaml
```

Otherwise compare the two pasted configs in the chat and list every difference in a table. For each difference ask: *is this intentional and motivated, or a stale default that was never set?* Common silent problems:

- `num_workers` (data-loading workers): many repos default to 8, which can be wrong on network drives or small Colab machines.
- `batch_size`: per-device vs total batch size mismatch when using several GPUs.
- `learning_rate`: often scaled with batch size; if batch size changed, the learning rate usually should too.
- optimizer betas or weight decay: the paper's values vs the framework's defaults.
- `mixed_precision`: `fp16` vs `bf16` matters for some models.
- `gradient_accumulation_steps`.
- `seed`: still set, if reproducibility matters.

If there is no reference config, ask the student to point to one. Do not approve a launch that relies on framework defaults alone.

### 2. Run name discipline

The run name will appear in the tracker, checkpoint folders and reports for the life of the run. It must describe the experiment in plain words, without internal codes:

- bad: `run-1`, `exp-b`, `final-v2`, `phase2-internal`
- good: `imagenet-resnet50-bs256-lr0.1-cosine`, `coco-baseline-bs256-lr3e-4`, `swin-t-imagenet-distill-from-vit-l`

Pattern: `<dataset/task>-<model>-<key setting>-<distinctive recipe piece>`. If you cannot describe the experiment from the name in one sentence, suggest a better name.

### 3. Path verification

Every path the run depends on must be confirmed to exist **now**, not recalled from memory. A run with a wrong dataset path may crash 30 minutes in instead of at once. Ask the student to run and paste:

```bash
ls -la /path/to/dataset | head          # dataset
ls -la /path/to/checkpoint.pt           # pretrained weights, if loading
ls -la /path/to/runs/                   # parent of the output folder
head -n 40 configs/intended.yaml        # the config file itself
```

In Colab, add `!` before each line, and check that Google Drive is mounted if paths start with `/content/drive`.

### 4. Monitoring setup

Ask which experiment tracker the run uses: Weights & Biases (wandb), Neptune, MLflow, TensorBoard, or none. "No monitoring" is rarely right for a multi-hour run; suggest at least TensorBoard or a log file that is saved somewhere persistent. Confirm the run will appear under the right project and experiment name, and that any tags or groups needed for later comparison are set.

### 5. Time estimate in local time

Estimate the wall-clock duration: `epochs × seconds per epoch ÷ 3600 = hours`. Show the working. State the expected finish time in the student's local time zone (ask for it if unknown). If the run will cross a session limit (Colab and Kaggle sessions end after a set time), school hours or sleep, decide whether to shorten it, split it with checkpoint resuming, or start later.

### 6. Code matches a saved version

On the machine that runs the job, in the folder it runs from, the code should match a committed and pushed version, so anyone can later tell which code produced the run:

```bash
git status --porcelain                     # must print nothing
git fetch -q && git rev-parse HEAD @{u}    # both hashes must match
```

If either check fails: commit, push, and pull on the training machine before launching. Record the commit hash with the run. If the student does not use Git, ask them to at least save a dated copy of the notebook or script with the run name.

### Restart and kill cleanup

For a restart of a failed run, or a kill before launching a replacement, remove stale leftovers in this exact order:

1. **Local checkpoint folder** on the launching machine (check the path before deleting).
2. **Remote artifact folder** (cluster, network drive, Google Drive or cloud storage).
3. **Tracker run**: delete or clearly mark it in the tracker's web interface. Stale tracker runs corrupt later comparisons.
4. **Scheduler reservation**: cancel the job (for example `scancel <jobid>` on a Slurm cluster), the cloud reservation, or the scheduled task. "Killed but the GPUs are still booked" is a common waste.

Skipping any of these leaves ghost state that confuses the next launch or comparison. Deleting is permanent, so ask the student to confirm each deletion.

## Output

A checklist report:

| Check | Result | Evidence / note |
|---|---|---|
| 1. Config diff | pass / fail | differences found and whether each is intended |
| 2. Run name | pass / fail | suggested name |
| 3. Paths | pass / fail / not yet checked | pasted output |
| 4. Monitoring | pass / fail | tracker, project, tags |
| 5. Time estimate | hours, finish time | session-limit risk |
| 6. Code version | pass / fail | commit hash |

(For a kill: checks plus the four cleanup steps.)

Recommend **not launching** while any check fails, unless the student explicitly waives it. A check counts as passed only with pasted evidence, never by assumption. For a clean launch, end with the full launch command in a fenced code block, ready to copy.

## Limits of the phone version

The original skill ran the config search, diff, path, Git and tracker checks itself on the training machine, could delete files and tracker runs, and edited GitHub issues with the `gh` tool. Here the student runs the commands where training happens and pastes the results; Claude compares, judges and writes the launch command and the issue text, which the student pastes into GitHub's web editor.
