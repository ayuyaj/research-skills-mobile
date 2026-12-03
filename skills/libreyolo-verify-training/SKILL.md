---
name: libreyolo-verify-training
description: Checks whether a LibreYOLO object-detection model really trains correctly, not just that training runs without crashing, using a ladder of increasingly strong evidence and a hunt for known silent training bugs. Use when the student changes a trainer, loss, augmentation, learning-rate schedule or multi-GPU setup, asks whether a model family is trainable, gets bad fine-tuning results, or wants to make a claim about training quality. Claude plans the checks, writes code to run elsewhere, and interprets the results the student pastes back.
license: MIT
---

# Verify LibreYOLO Training

Training bugs usually don't crash anything. A dead augmentation setting, lost labels, a wrongly scaled learning rate, or a backbone that never loaded its pretrained weights all still give a falling loss curve. Real examples that reached users: an augmentation stage silently skipping its affine transform (so its rotation, shift, shear and scale settings did nothing), mixup dropping the second image's labels, a pretrained-weights loader that silently did nothing for weeks, and an evaluation interval that deleted `best.pt` on short runs. "Loss goes down" proves nothing; climb the ladder below.

LibreYOLO is an open-source library of YOLO-style object detectors (models that draw labelled boxes around objects in images). The method also works for other detection libraries.

## What to give me

- What changed or what you want to show: a new model family, a change to the trainer, loss, augmentation, scheduler or multi-GPU code, or a "my fine-tune results are bad" report.
- The claim you want to make (e.g. "family X is trainable" or "training reproduces the published accuracy").
- Any evidence you already have, pasted as text: the training command, the console log, the run's `status.json` or `metrics.jsonl`, validation output, or the relevant code.
- Where you can run code: a free browser notebook such as Google Colab (works from a phone browser), a school computer, or a rented GPU.

Ask for missing items one at a time, starting with the claim.

## How to work

Explain the reasoning behind each step so the student learns how to test machine-learning code, and let the student decide which rung to aim for and which bugs to hunt first. Explain terms the first time: **mAP** (mean average precision, the standard detection accuracy score from 0 to 1), **epoch** (one pass over the training data), **learning rate (LR)** (how big each update step is), **augmentation** (random changes to training images such as flips or crops), **checkpoint** (a saved copy of the model's weights), **DDP** (distributed data parallel: training on several GPUs at once).

1. **Pin down the claim.** Decide which rung of the ladder the claim needs. Don't ask for more than the claim needs; don't accept less.
2. **Climb the ladder** (below), cheapest rung first. For each rung, write the exact commands or notebook cells the student should run, say what result to expect, and what a failure would mean.
3. **Hunt silent bugs** whenever training code was touched (list below). For each relevant class, give a concrete test the student can run and the pass condition.
4. **Read the evidence** the student pastes back. Quote the numbers you are using. If a code or analysis tool is available, use it to parse logs or `metrics.jsonl`; otherwise read the numbers directly and show your reasoning.
5. **Report** the rung reached per family in the format under Output. Never invent metrics, logs or test results; if something wasn't run, say "not run".

### The confidence ladder

Each rung is cheap compared with the one above it. Climb until the claim is covered.

**Rung 0: overfit a tiny dataset (minutes, GPU or CPU).** Train on the 8-image `coco8.yaml` (or `coco8-pose.yaml` for pose) for about 50–100 epochs and validate **on the training set**. A correct pipeline memorises 8 images: mAP should climb toward about 0.9 or higher. Loss falling while training-set mAP stays near zero is the signature of a broken label path, target assigner or box decoding. This is the highest-value check per minute; do it first for any new trainer.

```text
libreyolo train model=Libre<X>.pt data=coco8.yaml epochs=100 imgsz=640 batch=8
libreyolo val model=runs/train/<name>/weights/best.pt data=coco8.yaml split=train
```

(In a Colab notebook, prefix each line with `!` after installing the library as its documentation describes. Use the save folder that `train` prints.)

**Rung 1: the RF1 floor (the project's objective bar).** The repository's RF1 end-to-end test fine-tunes every trainable family on a small "marbles" dataset and requires mAP of at least 0.05 plus a save-and-reload check. The test keeps two lists: families with no training implementation ("not applicable") and trainable families that haven't yet cleared RF1 ("validation gaps"), each describing completed checks and known limits. Removing a validation-gap entry means making the family pass, not hiding the gap. The student runs it from a checkout of the repository with pytest, filtered to the family (`-m "e2e and not rf5" -k "<family>"`).

**Rung 2: regression and behaviour tests.** The training regression test plus unit tests for trainers, losses and DDP. Run these whenever shared training code changes, not just for the family touched.

**Rung 3: RF5 benchmark.** Trains across an RF100-style suite of datasets (needs a Roboflow API key the student sets up on their own machine). This is the "does it fine-tune well, not just at all" tier; expensive, use it when claiming training quality.

**Rung 4: a real run at scale.** Full-dataset training on a rented GPU, then compare validation mAP with the published number for that family and size (on COCO val). Only this rung supports claims like "training reproduces the paper's recipe".

### Silent-bug classes and how to hunt each

None of these crash. Check them deliberately whenever training code changes.

1. **Dead augmentation settings.** A config key no code reads, or a pipeline stage that never runs. Hunt: set the setting to an extreme value, fix the random seed, and compare output pixels and labels with and without it; every documented setting must visibly change the sample. For refactors, compare outputs across many seeds between the old and new code and require byte-identical results; golden fixtures pin single-seed behaviour.
2. **Labels lost in multi-image augmentations.** Mosaic and mixup must carry all source images' labels into the combined image. Hunt: make synthetic images with one box each and assert the merged box count.
3. **Learning-rate and loss scaling under DDP.** Losses already averaged per sample need no extra world-size scaling (gradient averaging handles it); scaling again multiplies the effective learning rate by the number of GPUs. Hunt: single-GPU versus 2-process DDP with the same seed; compare loss size and update norms.
4. **Checkpoint lifecycle.** `best.pt` must exist after short runs (check how evaluation interval and epoch count interact), `last.pt` must resume, and save-then-reload must give identical validation metrics.
5. **Warm start that isn't.** Loading pretrained weights must actually copy tensors; a silently empty load trains from scratch and looks like "slow convergence". Hunt: compare checksums of a few backbone tensors before and after loading, and expect epoch-1 validation mAP well above random.
6. **Validation bugs that look like training bugs.** A preprocessing mismatch in the validator (letterbox scaling, class maps) makes a healthy model look broken. Before blaming training, validate the *pretrained* checkpoint: if that number is already wrong, the bug is in validation.

For any hunt, Claude can write a short Python test (for Colab or pytest) with the seed fixed and a clear assertion. Show the expected pass condition next to it.

### Family caveats

- RF-DETR ignores the generic YOLO augmentation settings and takes an absolute `lr` (not `lr0`); its trainer has its own recipe. Don't "fix" that.
- Trainers orchestrate and families own their recipes (a shared base trainer with per-family subclasses). A shared-trainer change needs rung 1 across several families, at minimum the flagships (YOLO9 and RF-DETR).
- Inference-only families (`l2cs`, `pidnet`, `depth_anything`, the legacy Darknet line, the open-vocabulary tier) have no training to verify; check the supported tasks and docs before promising trainability.

### Watching a run

Each run writes live monitoring files into its save folder: `status.json` (state, epoch, time remaining, latest and best metrics, error on failure), `metrics.jsonl` (one line of metrics per epoch) and `train.log` (console copy). Ask the student to paste `status.json` and `metrics.jsonl` rather than long logs. When reading them, check: is training-set or validation mAP rising, not just loss falling; does `best.pt` get written; does epoch 1 look like a warm start; any error field; any sudden jumps suggesting a learning-rate problem. The library also has a `monitor` command that serves a browser dashboard over many runs.

## Output

1. **Plan**: a table `Rung | What to run | Expected result | What failure would mean`, with the commands or notebook cells in code blocks.
2. **Bug-hunt checklist**: the relevant silent-bug classes with the test for each and its pass condition.
3. **Verdict** once results are pasted back, per family, in this form:

```text
Family: YOLO9-t
Rung reached: rung 0 passed (train-set mAP 0.93 on coco8 after 100 epochs); RF1 passed
Regression suite: green / not run
Silent-bug hunts: augmentation knobs checked; DDP parity not run
Claims supported: trains correctly on small data
Claims NOT supported: reproduces the published recipe (no rung-4 run)
```

(The numbers above illustrate the format; always use the student's actual results.)

Never say "training works" from a completed `train()` alone, and never present a family on the RF1 skip list as having validated convergence without saying so.

## Limits of the phone version

The original ran LibreYOLO's command-line tools, its pytest end-to-end and unit suites, a Makefile benchmark target, helper scripts for augmentation parity and mAP spot checks, and rented-GPU jobs through sibling skills. None of that can run on the phone: Claude plans the checks, writes the commands and test code, and interprets output the student pastes back after running it in Colab, on a computer or on a GPU service.
