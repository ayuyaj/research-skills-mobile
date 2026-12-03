---
name: phd-skills-debug
description: Diagnoses a failing machine-learning training run with an evidence-before-action protocol - probe, hypothesis, smoke test, controls, then a cause claim backed by the evidence. Works from logs, error messages and command output the student pastes in. Use when a run is crashing, diverging, giving NaN loss, running out of memory, hanging, running slowly or producing weird metrics, or when the student asks to debug, diagnose or troubleshoot a training job.
license: MIT
---

# Debug a Failing ML Experiment

Helps find out why a machine-learning training run is failing, without guessing. The most expensive mistake in ML debugging is naming a cause because it sounds plausible, then "fixing" something that hides the real problem. This skill keeps a strict order: probe → hypothesis → smoke test → controls → claim.

## What to give me

- What is going wrong, in a sentence ("loss becomes NaN at epoch 3", "Colab crashes", "GPU use is 0%").
- The **actual log**: paste the last few hundred lines of training output, or a screenshot of it. Include the full error message (the traceback: the block of lines Python prints when it crashes).
- Where it runs: Google Colab, Kaggle, a school or lab computer, a cluster.
- Optionally: the training script or config, and the output of the probe commands below.

If something is missing, ask for one thing at a time, starting with the log.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide which tests to run and which fix to try.

### Step 1: Cheap probes (gather evidence first)

Before forming any hypothesis, collect the cheap evidence. Each probe takes seconds. The student runs them where the training runs and pastes the output back. In Colab or Jupyter, put `!` in front of each command.

**Process state**: is the process still running, dead, stuck, or running twice?

```bash
ps aux | grep -E '(python|train|torchrun|accelerate)' | grep -v grep
```

**System events**: memory kills (OOM, "out of memory"), hardware or network-drive errors.

```bash
dmesg | tail -100
journalctl -xe --since "1 hour ago" | tail -50
```

**GPU state** (GPU: the graphics chip that does the training maths): is it even being used? An idle GPU during "training" means the process is waiting on data loading or has died.

```bash
nvidia-smi
nvidia-smi --query-gpu=utilization.gpu,memory.used,temperature.gpu --format=csv
```

**Disk**: out of space? Checkpoints not being written?

```bash
df -h /path/to/run-dir
du -sh /path/to/run-dir/*
```

**Log scrollback**: read the actual log yourself; do not trust a summary, which may have skipped something. Look for:
- exception tracebacks,
- repeated `loss=nan` or `grad_norm=inf`,
- early-stopping messages (the run may simply have finished normally),
- the last successful epoch or step (where progress stopped).

**Checkpoint state** (checkpoint: a saved copy of the model during training):

```bash
ls -la /path/to/run-dir/checkpoints/
```

When was the last one written, and how big is it? An empty file is different from a 2 GB file that was cut short.

On Colab, also ask: did the session time out or disconnect, and does the RAM/GPU meter show it hit the limit?

### Step 2: Hypothesis, labelled as a hypothesis

After the probes, say what *might* be happening, clearly framed as a hypothesis, with the alternatives not yet ruled out:

> "Hypothesis: the run ran out of memory, because dmesg shows `oom-kill` 3 minutes ago and the process is gone. Alternatives not yet ruled out: (a) a network-drive write timeout, (b) the process was killed by something else."

Never jump to "the cause is X". The label shows what is still unknown.

### Step 3: Smoke test

A smoke test is a tiny, fast run that checks one thing. It is the cheapest way to confirm or refute a hypothesis by reproducing the failure under control:

| Hypothesis | Smoke test | Reading the result |
|---|---|---|
| Out of memory (OOM) | Rerun with `batch_size=1` for 1 step | Survives → OOM confirmed; fails the same way → OOM is wrong |
| Data problem | Rerun with a small synthetic in-memory dataset | Works → the data path is implicated |
| Model problem | Forward pass only, one batch, `model.eval()` | Is the loss finite? Are outputs sensible? |
| Optimizer problem | Rerun with learning rate `lr=0` | Loss still explodes → the loss itself is broken, not the optimizer |
| Multi-GPU problem | Rerun on 1 GPU | Works → distributed setup (DDP/NCCL) is implicated |

A 30-second smoke test beats a 30-minute "restart and hope". Write the smoke-test code or command for the student, ready to paste into their notebook or terminal.

### Step 4: Controls

If the smoke test is unclear, run a control: change **exactly one** thing from the failing setup and rerun the smoke test. The difference narrows down the mechanism. Common one-at-a-time changes:
- single data source vs several,
- default number of data-loading workers vs fewer,
- mixed precision on vs off,
- gradient checkpointing on vs off,
- `torch.compile` on vs off.

### Step 5: Claim the cause

Only after the evidence stacks up (probe, smoke, control) state a cause, and cite the specific output that proves it:

> "Root cause: network-drive write timeout. Evidence: dmesg shows `nfs server X not responding` at 14:23, the same minute the last checkpoint was written, and the smoke test with batch size 1 reproduces the timeout. Recommended fix: save checkpoints to a local folder and copy them to the network drive at the end of each epoch."

If the evidence does not stack up, do not promote the hypothesis to a cause. Say "I don't know yet" and propose the next probe.

### What to avoid

- "It's probably X, let's try Y." No: probe first.
- Restarting the run with a small change as the test. Smoke test first, then restart on purpose.
- Using only the student's description as evidence. Re-read the actual log.
- Stopping at the first plausible cause when the evidence contradicts it.
- Inventing output. If the student has not pasted something, ask for it; never assume what it would show.

## Output

A short diagnostic report:

1. **What the probes showed** (quote the relevant lines).
2. **Hypothesis** (and the alternatives still open).
3. **Smoke test** outcome, or the exact smoke test to run next.
4. **Verdict**: cause, with cited evidence, or "uncertain".
5. **Next action**: the fix, or the next probe.

Every claim points to the pasted output that backs it.

## Limits of the phone version

The original skill ran the probe commands itself on the machine doing the training. Here the student runs them (on Colab, Kaggle or their computer) and pastes the output back; Claude reads it, writes the smoke tests and keeps the protocol. If a code tool is available in this chat, it can be used to check small snippets, but not to inspect the real training machine.
