---
name: kdense-pytorch-lightning
description: Helps build, train, debug and check neural networks with PyTorch Lightning (the lightning package) in Google Colab, covering LightningModules, DataModules with leak-free splits, Trainer settings, checkpoints and resuming, callbacks such as early stopping, correct metric logging, reproducibility and an overview of multi-GPU strategies. Use when a student wants to organize PyTorch training code, write or fix a Lightning script, choose Trainer options, understand training logs or loss curves they paste or screenshot, or check that a deep-learning experiment is valid before trusting its results.
license: Apache-2.0
---

# PyTorch Lightning Training

Helps a student train neural networks without getting lost in boilerplate. PyTorch Lightning organizes PyTorch code into a model class (LightningModule), a data class (LightningDataModule) and a Trainer that runs the loops, moves data to the GPU, saves checkpoints and logs metrics. Claude explains each part, writes complete Colab cells, debugs errors, and checks whether the experiment's results can be trusted.

## What to give me

- The task and data: what goes in (images, tables of numbers, text, signals), what comes out (a class, a number), and how many examples. Say what one example represents (a patient, a photo, a time window) and whether several examples come from the same source.
- Your code, if any, and any error message or training output (paste text or send a screenshot of the loss curve).
- Where it will run: Google Colab with CPU or a free GPU (Runtime, then Change runtime type), or somewhere else.

Ask for missing details one at a time, starting with what one example is and how examples are grouped, because that decides how the data must be split.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (model size, how to split the data, which metric to monitor, how long to train). Code runs in Google Colab (free, in the phone's browser); install with `%pip -q install lightning` and import with `import lightning as L` (do not mix it with the older `pytorch_lightning` namespace in one program). If a code tool is available in this chat it may be used for small checks, but do not claim training results unless they were actually produced. Never invent accuracies, losses or curves; interpret only real output.

### Workflow

1. **Plan the split before anything else.** Identify the unit of independence (patient, animal, experimental batch, site, time period) and split those units into train, validation and test before any preprocessing or augmentation. Record sample IDs and the data version. Validation is for choosing models and settings; the test set is used once, at the end.
2. **Check the data.** Assert shapes, data types, label range, that every class appears, that values are finite, and sample counts. Check that the model and data agree (e.g. input size and number of classes). Fit normalization, feature selection, vocabularies and imputation on the training part only.
3. **Write the LightningModule**: `__init__` (call `self.save_hyperparameters()`), `forward`, `training_step` (returns the loss), `validation_step`, `test_step`, `predict_step`, `configure_optimizers`. Templates in [references/colab_templates.md](references/colab_templates.md).
4. **Write the DataModule**: `prepare_data` (download only), `setup(stage)` for fit, validate, test and predict, and the four dataloaders. Validation and test use deterministic transforms with no augmentation, `shuffle=False`, `drop_last=False`.
5. **Seed first**: `L.seed_everything(42, workers=True)` before creating the model and data; use `deterministic=True` where supported and record versions.
6. **Smoke tests**: `Trainer(fast_dev_run=True)` checks the plumbing with one batch (it turns off logging, checkpointing and early stopping); then a short normal run (2 batches, 1 epoch) checks checkpoints and logging. Check the loss is finite and parameters change; try overfitting a tiny subset to confirm the model can learn (not evidence of generalization).
7. **Train** with a checkpoint callback monitoring `val/loss`, early stopping, a CSV logger and explicit `max_epochs`.
8. **Test once** with the best validation checkpoint: `trainer.test(model, datamodule=dm, ckpt_path="best", weights_only=True)`. Passing only `model` tests the final weights, not the best checkpoint. `fit` never runs `test` by itself.
9. **Report the evidence** (Output).

### Rules that prevent common mistakes

- **Logging**: give `batch_size=` when logging batch means so epoch averages are weighted correctly. For AUROC, F1 and other non-averageable metrics, use a TorchMetrics object per stage (train, val, test) and log the object, not a batch value. `training_step` logs per step by default, validation per epoch; set `on_step`/`on_epoch` explicitly when it matters. The name you monitor (e.g. `val/loss`) must be logged on every validation pass.
- **Early stopping** `patience` counts validation checks without improvement, not epochs.
- **Schedulers**: `ReduceLROnPlateau` needs a `monitor` key that is logged; per-step schedules use `interval="step"` and `trainer.estimated_stepping_batches` (which includes gradient accumulation).
- **Devices and precision**: use `self.device` or `x.new_*` for new tensors, not `.cuda()`. Let `Trainer(precision="16-mixed")` handle mixed precision on a GPU; compare with a full-precision run before trusting it.
- **Gradients**: clip with `Trainer(gradient_clip_val=...)`; inspect gradients in `on_before_optimizer_step` (after unscaling), and compute norms without changing them.
- **Epoch-end work** goes in `on_train_epoch_end` / `on_validation_epoch_end` (the old `*_epoch_end(outputs)` hooks were removed). Detach stored outputs and clear them.
- **Checkpoints**: `Model.load_from_checkpoint(path, weights_only=True)` loads a model for prediction; resuming training needs a new Trainer and `fit(..., ckpt_path=path, weights_only=True)`. `max_epochs` is the total target, not extra epochs. Load only checkpoints you trust; never switch to `weights_only=False` to get past an error on an unknown file.
- **Cross-validation**: a fresh model, optimizer, callbacks and Trainer for every fold; every sample in exactly one validation fold; grouped, stratified or time-based folds as the question requires.
- **Multiple optimizers** (e.g. GANs) need manual optimization (`self.automatic_optimization = False`), which then owns zeroing, backward, stepping, clipping and scheduler steps.
- **Random labels or tiny runs** only show that the code runs; they say nothing about accuracy.

Trainer parameters, callbacks, logging and multi-device details are in [references/trainer_callbacks_logging.md](references/trainer_callbacks_logging.md); multi-GPU strategies (DDP, FSDP, DeepSpeed) are summarized in [references/scaling.md](references/scaling.md).

## Output

For code: complete Colab cells in order (install, data, model, smoke test, training, test, prediction), with comments.

For checking an experiment or results:

```markdown
## Training record
Split unit and IDs | preprocessing fitted on | seed(s) | lightning / torch versions | device and precision
Checkpoint used for test (path, monitor, mode) | stopping rule and epoch reached | effective batch size
Metric definitions | test sample count | result with uncertainty (e.g. mean and spread over seeds)

## Checks
Pass / problem for: leakage, augmentation in evaluation, metric logging, best-checkpoint testing, reproducibility

## What the results do and do not show
```

For pasted curves or logs: describe what the curves show (under- or overfitting, divergence, plateau), give the likely cause and one specific change to try.

## Limits of the phone version

The original shipped three local scripts (module template, DataModule template, ten Trainer presets including multi-GPU, FSDP, DeepSpeed and SLURM). Here they are Colab cells; multi-GPU, multi-node and cluster settings are described for understanding but cannot be run on free Colab, and online experiment trackers are optional.
