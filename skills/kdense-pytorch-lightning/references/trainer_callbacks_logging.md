# Trainer, module hooks, data, callbacks and logging: the details

Reviewed against Lightning 2.6.6.

## LightningModule hooks

- Required: `__init__`, `forward`, `training_step`, `configure_optimizers`. Validation, test and prediction are separate hooks; `fit()` does not run `test()`.
- `training_step` returns a scalar loss (or a dict with `loss`). Returning `None` deliberately skips the batch; it is not a way to "return nothing".
- `validation_step` and `test_step` run in evaluation mode with gradients off (inference mode). For calculations that need gradients at evaluation time (e.g. derivatives of outputs), use `Trainer(inference_mode=False)` and `torch.enable_grad()` in the step. Lightning restores training mode afterwards. Evaluation loaders must not carry training augmentation just because dropout is off.
- `setup(stage)` runs for fit, validate, test and predict. `configure_model()` builds very large layers inside the strategy context and must be safe to call twice (`configure_sharded_model` is deprecated).
- `current_epoch` starts at 0; `global_step` counts optimizer steps, not batches.
- `save_hyperparameters(ignore=[...])` to leave out modules, data or secrets; pass those again when loading.
- Manual optimization (several optimizers): `self.automatic_optimization = False`; in the step, `opt_g, opt_d = self.optimizers()`, `self.toggle_optimizer(opt_g)`, `opt_g.zero_grad()`, compute loss, `self.manual_backward(loss)`, `self.clip_gradients(opt_g, gradient_clip_val=1.0, gradient_clip_algorithm="norm")`, `opt_g.step()`, `self.untoggle_optimizer(opt_g)`, then a fresh loss for the second optimizer. You own zeroing, backward, stepping, accumulation, clipping and scheduler steps.
- Schedulers: a monitored scheduler (e.g. ReduceLROnPlateau, which no longer accepts `verbose`) returns `{"optimizer": opt, "lr_scheduler": {"scheduler": s, "monitor": "val/loss", "interval": "epoch", "frequency": 1, "strict": True}}`; match the frequency to `check_val_every_n_epoch`. Per-step schedulers use `interval="step"`; for `OneCycleLR(total_steps=...)` use `self.trainer.estimated_stepping_batches`.
- FP16 gradients seen in `on_after_backward` are still scaled; inspect unscaled gradients in `on_before_optimizer_step(self, optimizer)`. Calling `clip_grad_norm_` just to look at the norm changes training.

## Trainer entry points

`fit(model, train_dataloaders=None, val_dataloaders=None, datamodule=None, ckpt_path=None, weights_only=None)`; `validate`, `test` and `predict` take `model`, `dataloaders` or `datamodule`, `ckpt_path`, `weights_only` (`predict` also `return_predictions`). Give loaders or a DataModule, not both. `ckpt_path="best"` needs a checkpoint callback on this Trainer; an explicit path is clearer across sessions.

## Trainer parameters that commonly cause mistakes

| Parameter | What to know |
|---|---|
| `max_epochs` | Default None becomes 1000 if no epoch, step or time limit is set; set it explicitly |
| `max_steps` | Optimizer-step limit (default -1); training stops at whichever limit comes first |
| `max_time` | e.g. "00:12:00:00" (DD:HH:MM:SS) or a timedelta; requests a stop, cannot survive a sudden kill |
| `accelerator`, `devices` | `"cpu", 1` for smoke tests; CPU `devices=4` means four processes |
| `precision` | `"32-true"` default; `"16-mixed"` and `"bf16-mixed"` need suitable hardware |
| `accumulate_grad_batches` | Integer; changing accumulation uses the GradientAccumulationScheduler callback |
| `check_val_every_n_epoch` | Default 1; changes checkpoint, early-stopping and plateau-scheduler timing |
| `val_check_interval` | Fraction of an epoch, batch count, or time; across-epoch integer checks need `check_val_every_n_epoch=None` |
| `limit_*_batches` | Integer = count, float = fraction |
| `num_sanity_val_steps` | Default 2 validation batches before training; exclude them from results |
| `logger` | Default TensorBoard if installed, otherwise CSV; `False` disables |
| `log_every_n_steps` | Default 50; short runs need a smaller value |
| `enable_checkpointing` | `False` conflicts with a supplied ModelCheckpoint |
| `gradient_clip_val` | Automatic optimization only, after unscaling |
| `inference_mode` | True by default for evaluation; False plus `torch.enable_grad()` for derivatives |
| `deterministic`, `benchmark` | Use `deterministic=True, benchmark=False` for repeatability on the same stack |

Seeds: `L.seed_everything(seed, workers=True)` before building model and data; seed separate NumPy generators yourself. PyTorch does not promise identical results across versions, devices or CPU versus GPU; quantify variation across seeds for scientific comparisons.

## DataModule lifecycle and leakage

- `prepare_data()` downloads or processes files and assigns no state; by default it runs once per machine (node), so it must be safe to repeat.
- `setup(stage)` runs in every process and creates datasets, splits and transforms; handle all four stages.
- `teardown(stage)` releases resources.
- `random_split` subsets share one underlying dataset: setting a transform on the validation subset's `.dataset` also changes training. Use separate dataset views with separate transforms over the same sample IDs.
- Split independent units (patients, sites, time periods) before windowing or augmentation; fit preprocessing on training data only.
- Loaders: start with `num_workers=0`; `persistent_workers=True` needs workers above 0; pinned memory is an optimization to measure; evaluation uses `shuffle=False, drop_last=False`; dropping the last training batch is a deliberate choice (e.g. for batch normalization).
- Several validation loaders: return a list and accept `dataloader_idx=0` in `validation_step`; logged names get `/dataloader_idx_0` suffixes, and monitors must use those names.
- Batch hooks: `transfer_batch_to_device` for custom batch objects; `on_before_batch_transfer` and `on_after_batch_transfer`; guard training-only augmentation with `self.trainer.training`.
- On resume, Lightning calls `load_state_dict` after `setup`; a changed seed or fold must rebuild the datasets. Save stable split IDs and the data and preprocessing version; reject incompatible data.

## Callbacks

- **ModelCheckpoint**: `save_top_k` above 1 needs `monitor`; `-1` keeps all. `save_last=True` saves at the callback's save events, not at a crash. Use `best_model_path`, `last_model_path`, `best_k_models` rather than guessing file names. A "/" in a metric name inserted into a filename creates folders; use epoch and step in the filename with `auto_insert_metric_name=False`. `every_n_train_steps`, `train_time_interval` and `every_n_epochs` are alternative triggers. `save_on_exception=True` exists but cannot catch a hard kill. `save_weights_only=True` (omits training state) is different from loading with `weights_only=True` (safe loading).
- **EarlyStopping**: `patience` counts validation checks without improvement; `strict=True` and finite-value checks are on by default. Metrics logged only during the sanity check cannot drive it.
- **LearningRateMonitor** needs a logger. **DeviceStatsMonitor** metric names depend on the device (CPU needs `psutil`). **Timer** takes a duration and `interval="step"` or `"epoch"`.
- **GradientAccumulationScheduler(scheduling={0: 4, 5: 2})**: accumulate 4 batches from epoch 0, 2 from epoch 5.
- **BatchSizeFinder / Tuner.scale_batch_size** finds what fits in memory, not a statistically good batch size. Prefer `Tuner.lr_find` for learning-rate ranges. **StochasticWeightAveraging** changes averaging and the schedule; validate it, including batch-norm statistics.
- **Custom callbacks**: keep persistent state in `state_dict`/`load_state_dict` with a unique `state_key`; pass the callback again when resuming. Useful hooks: `setup`, `teardown`, `on_train_batch_end(trainer, pl_module, outputs, batch, batch_idx)`, evaluation hooks with `dataloader_idx=0`, `on_before_optimizer_step`, `on_exception`. Skip sanity-check values (`trainer.sanity_checking`). Do not rely on callback order (ModelCheckpoint runs last).

Example custom callback:

```python
from lightning.pytorch.callbacks import Callback
class BatchCounter(Callback):
    def __init__(self): self.count = 0
    @property
    def state_key(self): return "batch-counter"
    def on_train_batch_end(self, trainer, pl_module, outputs, batch, batch_idx): self.count += 1
    def state_dict(self): return {"count": self.count}
    def load_state_dict(self, state_dict): self.count = state_dict["count"]
```

## Logging

- Local first: `CSVLogger("logs", name="experiment", version="run-001")` writes `metrics.csv` and `hparams.yaml`. TensorBoard needs its package (`TensorBoardLogger`; in Colab view with the `%load_ext tensorboard` and `%tensorboard --logdir logs` magics). Its `.experiment` methods (`add_image`, `add_histogram`, `add_figure`...) are TensorBoard-only; call them on rank zero, detach tensors, close figures, avoid private samples.
- `self.log(name, value, on_step=..., on_epoch=..., batch_size=n, sync_dist=..., prog_bar=...)`. With masks or tokens decide whether the mean is per example or per valid token and pass that count. Both `on_step` and `on_epoch` create `_step` and `_epoch` names; monitor the right one. `reduce_fx` (mean, sum, min, max) does not make a non-linear metric correct.
- `sync_dist=False` is the default; on several devices all processes must make the same synchronized calls in the same order. `rank_zero_only=True` means "only rank zero calls this" and such metrics cannot drive monitors.
- TorchMetrics pattern: create `self.val_accuracy = MulticlassAccuracy(num_classes=10, average="micro")` in `__init__`, call `self.val_accuracy.update(logits, y)` in the step, and `self.log("val/accuracy", self.val_accuracy, on_step=False, on_epoch=True)`. One instance per stage; never share between train and validation.
- Online trackers (optional, need accounts): `WandbLogger` (requires `wandb`; use `offline=True, log_model=False` unless uploading is intended), `MLFlowLogger` (falls back to a local `./mlruns` folder without a tracking URI), `CometLogger` (arguments `project`, `online`, `name`). Credentials go in the provider's own login, never in code or saved hyperparameters. NeptuneLogger was removed in 2.6.4 after the service shut down. Several loggers: `logger=[...]`; media calls must loop over `self.loggers` by type.

## Prediction across devices

Write predictions with stable sample IDs; with several processes use a prediction-writer callback writing one file per rank, then merge and check for duplicates and missing samples.
