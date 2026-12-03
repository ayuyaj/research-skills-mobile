# Colab templates

Open a new notebook at colab.research.google.com. For a GPU: Runtime, Change runtime type, choose a GPU (free availability varies). Run the cells in order. The original was reviewed against Lightning 2.6.6; names can differ in other versions, so print them.

## Cell 0: install and versions

```python
%pip -q install lightning
```

```python
import numpy as np, pandas as pd, torch, lightning as L
import torch.nn as nn, torch.nn.functional as F
from torch.utils.data import DataLoader, Dataset, Subset, TensorDataset
from lightning.pytorch.callbacks import ModelCheckpoint, EarlyStopping, LearningRateMonitor
from lightning.pytorch import loggers as pl_loggers
print("torch", torch.__version__, "| lightning", L.__version__, "| GPU:", torch.cuda.is_available())
```

## Cell 1: LightningModule template

```python
class TemplateLightningModule(L.LightningModule):
    """Small classifier. input_dim and num_classes must match the data (the original fixed 784 and 10)."""
    def __init__(self, input_dim=784, num_classes=10, learning_rate=1e-3, hidden_dim=256, dropout=0.1):
        super().__init__()
        self.save_hyperparameters()                       # available as self.hparams; stored in checkpoints
        self.model = nn.Sequential(
            nn.Linear(input_dim, hidden_dim), nn.ReLU(), nn.Dropout(dropout),
            nn.Linear(hidden_dim, num_classes))
        # For AUROC/F1, create one TorchMetrics object per stage here, e.g.
        # from torchmetrics.classification import MulticlassAccuracy
        # self.val_accuracy = MulticlassAccuracy(num_classes=num_classes, average="micro")

    def forward(self, x):
        return self.model(x)

    def _shared(self, batch):
        x, y = batch
        logits = self(x)
        loss = F.cross_entropy(logits, y)
        acc = (logits.argmax(dim=1) == y).float().mean()
        return loss, acc, y.size(0)

    def training_step(self, batch, batch_idx):
        loss, acc, n = self._shared(batch)
        self.log("train/loss", loss, on_step=True, on_epoch=True, prog_bar=True, batch_size=n, sync_dist=True)
        self.log("train/acc", acc, on_step=True, on_epoch=True, batch_size=n, sync_dist=True)
        self.log("learning_rate", self.optimizers().param_groups[0]["lr"])
        return loss                                       # must return the loss to train

    def validation_step(self, batch, batch_idx):
        loss, acc, n = self._shared(batch)
        self.log("val/loss", loss, on_epoch=True, prog_bar=True, batch_size=n, sync_dist=True)
        self.log("val/acc", acc, on_epoch=True, prog_bar=True, batch_size=n, sync_dist=True)

    def test_step(self, batch, batch_idx):
        loss, acc, n = self._shared(batch)
        self.log("test/loss", loss, on_epoch=True, batch_size=n, sync_dist=True)
        self.log("test/acc", acc, on_epoch=True, batch_size=n, sync_dist=True)

    def predict_step(self, batch, batch_idx, dataloader_idx=0):
        x, _ = batch
        return self(x).argmax(dim=1)

    def configure_optimizers(self):
        optimizer = torch.optim.Adam(self.parameters(), lr=self.hparams.learning_rate, weight_decay=1e-5)
        scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode="min", factor=0.5, patience=5)
        return {"optimizer": optimizer,
                "lr_scheduler": {"scheduler": scheduler, "monitor": "val/loss",   # must be logged every validation
                                 "interval": "epoch", "frequency": 1}}
```

Accuracy as a batch mean averages correctly when `batch_size` is given; non-linear metrics (AUROC, F1) need TorchMetrics objects.

## Cell 2: synthetic DataModule (mechanics test only)

Random labels: if the code runs, the plumbing works; the accuracy means nothing.

```python
class CustomDataset(Dataset):
    def __init__(self, transform=None, *, seed=42, num_samples=1000, input_dim=784):
        g = torch.Generator().manual_seed(seed)
        self.transform = transform
        self.data = torch.randn(num_samples, input_dim, generator=g)
        self.labels = torch.randint(0, 10, (num_samples,), generator=g)
    def __len__(self): return len(self.data)
    def __getitem__(self, i):
        x = self.data[i]
        return (self.transform(x) if self.transform else x), self.labels[i]

class TemplateDataModule(L.LightningDataModule):
    def __init__(self, batch_size=32, num_workers=0, train_val_split=0.8, seed=42, num_samples=1000):
        super().__init__()
        if not 0 < train_val_split < 1:
            raise ValueError("train_val_split must be between 0 and 1")
        if num_samples < 2 or not 0 < int(train_val_split * num_samples) < num_samples:
            raise ValueError("Both train and validation splits must be nonempty")
        if batch_size < 1 or num_workers < 0:
            raise ValueError("batch_size must be positive and num_workers nonnegative")
        self.save_hyperparameters()
        self.train_dataset = self.val_dataset = self.test_dataset = self.predict_dataset = None

    def prepare_data(self):
        pass                          # download here only; never assign state

    def _dataset(self, transform, seed_offset=0):
        return CustomDataset(transform, seed=self.hparams.seed + seed_offset, num_samples=self.hparams.num_samples)

    def setup(self, stage=None):      # handle every stage so trainer.validate/test/predict work alone
        if stage in (None, "fit", "validate"):
            idx = torch.randperm(self.hparams.num_samples,
                                 generator=torch.Generator().manual_seed(self.hparams.seed)).tolist()
            b = int(self.hparams.train_val_split * len(idx))
            # two separate dataset views: changing one transform cannot leak augmentation into validation
            self.train_dataset = Subset(self._dataset(self.train_transform()), idx[:b])
            self.val_dataset = Subset(self._dataset(self.eval_transform()), idx[b:])
        if stage in (None, "test"):
            self.test_dataset = self._dataset(self.eval_transform(), seed_offset=1)
        if stage in (None, "predict"):
            self.predict_dataset = self._dataset(self.eval_transform(), seed_offset=2)

    def train_transform(self): return None   # training-only augmentation goes here
    def eval_transform(self): return None    # deterministic, using training-fitted parameters

    def _loader(self, ds, training=False):
        if ds is None:
            raise RuntimeError("Call setup() for this stage first")
        return DataLoader(ds, batch_size=self.hparams.batch_size, shuffle=training,
                          num_workers=self.hparams.num_workers,
                          persistent_workers=self.hparams.num_workers > 0, drop_last=False)
    def train_dataloader(self): return self._loader(self.train_dataset, training=True)
    def val_dataloader(self): return self._loader(self.val_dataset)
    def test_dataloader(self): return self._loader(self.test_dataset)
    def predict_dataloader(self): return self._loader(self.predict_dataset)

    def state_dict(self):             # saved in checkpoints: enough to rebuild the same split
        return {k: self.hparams[k] for k in ("train_val_split", "seed", "num_samples")}
    def load_state_dict(self, state):  # Lightning calls this AFTER setup, so rebuild existing splits
        stages = [s for s, ds in (("fit", self.train_dataset), ("test", self.test_dataset),
                                  ("predict", self.predict_dataset)) if ds is not None]
        for k in ("train_val_split", "seed", "num_samples"):
            if k in state:
                self.hparams[k] = state[k]
        for s in stages:
            self.setup(s)
```

## Cell 3: Trainer presets (from the original's setup script)

```python
def debug_trainer():
    """One batch through the loops; anomaly detection for NaN/Inf. Turns OFF logging, checkpoints, early stopping."""
    return L.Trainer(fast_dev_run=True, accelerator="cpu", detect_anomaly=True,
                     log_every_n_steps=1, enable_progress_bar=True)

def basic_trainer(max_epochs=10):
    return L.Trainer(max_epochs=max_epochs, accelerator="auto", devices=1,
                     logger=pl_loggers.CSVLogger("logs", name="basic"))

def production_trainer(max_epochs=100, log_dir="logs", checkpoint_dir="checkpoints",
                       accelerator="auto", precision=None, patience=10):
    if precision is None:
        precision = "16-mixed" if torch.cuda.is_available() else "32-true"
    checkpoint = ModelCheckpoint(dirpath=checkpoint_dir, filename="epoch-{epoch:02d}-step-{step:06d}",
                                 auto_insert_metric_name=False,   # avoids folders from the "/" in val/loss
                                 monitor="val/loss", mode="min", save_top_k=3, save_last=True)
    return L.Trainer(max_epochs=max_epochs, accelerator=accelerator, devices=1, precision=precision,
                     callbacks=[checkpoint,
                                EarlyStopping(monitor="val/loss", patience=patience, mode="min"),  # patience = checks
                                LearningRateMonitor(logging_interval="step")],
                     logger=pl_loggers.CSVLogger(log_dir, name="my_model"),
                     log_every_n_steps=50, gradient_clip_val=1.0)

def tuning_trainer(max_epochs=50):
    """Quick hyperparameter trials on half the data; no checkpoints or logs. Not for final results."""
    return L.Trainer(max_epochs=max_epochs, accelerator="auto", devices=1, enable_checkpointing=False,
                     logger=False, enable_progress_bar=False, limit_train_batches=0.5, limit_val_batches=0.5)

def overfit_trainer(num_batches=10):
    """Can the model memorize a few batches? Tests capacity, not generalization."""
    return L.Trainer(max_epochs=100, accelerator="auto", devices=1, overfit_batches=num_batches, log_every_n_steps=1)
```

Other presets in the original (multi-GPU DDP, FSDP, DeepSpeed, a time-limited cluster job, a reproducible GPU preset) are described in scaling.md. `limit_*_batches`: an integer is a count, a float a fraction (`1` and `1.0` differ). In short runs set `log_every_n_steps` small or step logs will be empty.

## Cell 4: quick workflow (the original's CPU smoke run)

```python
L.seed_everything(42, workers=True)                       # before creating model and data
model = TemplateLightningModule(hidden_dim=16)
dm = TemplateDataModule(num_samples=64, batch_size=8, num_workers=0)
debug_trainer().fit(model, datamodule=dm)                  # plumbing only

L.seed_everything(42, workers=True)
model = TemplateLightningModule(hidden_dim=16)
dm = TemplateDataModule(num_samples=64, batch_size=8, num_workers=0)
trainer = production_trainer(max_epochs=1, accelerator="cpu", precision="32-true")
trainer.fit(model, datamodule=dm)
print("best checkpoint:", trainer.checkpoint_callback.best_model_path)
trainer.test(model, datamodule=dm, ckpt_path="best", weights_only=True)
```

## Cell 5: resume and load

```python
path = trainer.checkpoint_callback.last_model_path
resumed = production_trainer(max_epochs=2, accelerator="cpu", precision="32-true")   # 2 = total epochs, not extra
resumed.fit(TemplateLightningModule(hidden_dim=16), datamodule=TemplateDataModule(num_samples=64, batch_size=8),
            ckpt_path=path, weights_only=True)   # restores weights, optimizer, scheduler, loop, callback and DataModule state

loaded = TemplateLightningModule.load_from_checkpoint(path, map_location="cpu", weights_only=True)  # prediction only
loaded.eval()
with torch.inference_mode():
    print(loaded(torch.randn(3, 784)).argmax(dim=1))
```

Keep the same callback settings and checkpoint folder when resuming. Exact continuation also depends on random states, workers, data order, hardware and versions.

## Cell 6: a real small dataset (handwritten digits, 8x8 pixels)

```python
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

class DigitsDataModule(L.LightningDataModule):
    def __init__(self, batch_size=32, seed=42, val_size=0.15, test_size=0.15):
        super().__init__()
        self.save_hyperparameters()
        self._built = False
    def setup(self, stage=None):
        if self._built:
            return
        X, y = load_digits(return_X_y=True)                      # 1797 images, 64 features, 10 classes
        idx = np.arange(len(y))
        trval, test = train_test_split(idx, test_size=self.hparams.test_size, stratify=y,
                                       random_state=self.hparams.seed)
        train, val = train_test_split(trval, test_size=self.hparams.val_size / (1 - self.hparams.test_size),
                                      stratify=y[trval], random_state=self.hparams.seed)
        mean, std = X[train].mean(0), X[train].std(0)            # fitted on TRAINING rows only
        std[std == 0] = 1.0
        make = lambda i: TensorDataset(torch.tensor((X[i] - mean) / std, dtype=torch.float32),
                                       torch.tensor(y[i], dtype=torch.long))
        self.train_ds, self.val_ds, self.test_ds = make(train), make(val), make(test)
        self.split_ids = {"train": train.tolist(), "val": val.tolist(), "test": test.tolist()}
        print("sizes:", len(train), len(val), len(test), "| classes in train:", np.bincount(y[train]))
        self._built = True
    def train_dataloader(self): return DataLoader(self.train_ds, batch_size=self.hparams.batch_size, shuffle=True)
    def val_dataloader(self): return DataLoader(self.val_ds, batch_size=self.hparams.batch_size)
    def test_dataloader(self): return DataLoader(self.test_ds, batch_size=self.hparams.batch_size)
    def predict_dataloader(self): return DataLoader(self.test_ds, batch_size=self.hparams.batch_size)

L.seed_everything(42, workers=True)
dm = DigitsDataModule()
model = TemplateLightningModule(input_dim=64, num_classes=10, hidden_dim=64)
trainer = production_trainer(max_epochs=50, patience=5)
trainer.fit(model, datamodule=dm)
trainer.test(model, datamodule=dm, ckpt_path="best", weights_only=True)
```

Teaching caveat: the digits come from a few dozen writers and writer IDs are not provided, so the same person's handwriting can appear in train and test; real projects must split by the independent unit. For a fairer estimate, repeat with several seeds and report the mean and spread.

## Cell 7: plot the logged curves

```python
import matplotlib.pyplot as plt
m = pd.read_csv(f"{trainer.logger.log_dir}/metrics.csv")
per_epoch = m.groupby("epoch").mean(numeric_only=True)
cols = [c for c in ["train/loss_epoch", "val/loss"] if c in per_epoch]
per_epoch[cols].plot(marker="o"); plt.xlabel("epoch"); plt.ylabel("loss"); plt.show()
```

Reading curves: both falling = still learning; training falls while validation rises = overfitting (more data, regularization, earlier stopping); both flat and high = underfitting or a bug (check labels, learning rate, that the loss is returned); jumps to NaN = learning rate too high or bad inputs (`detect_anomaly=True`).

## Cell 8: cross-validation skeleton

```python
from sklearn.model_selection import StratifiedKFold      # GroupKFold when examples share a source
X, y = load_digits(return_X_y=True)
scores = []
for fold, (tr, va) in enumerate(StratifiedKFold(n_splits=5, shuffle=True, random_state=0).split(X, y)):
    L.seed_everything(fold, workers=True)
    mean, std = X[tr].mean(0), X[tr].std(0); std[std == 0] = 1.0
    to_ds = lambda i: TensorDataset(torch.tensor((X[i] - mean) / std, dtype=torch.float32), torch.tensor(y[i]))
    model = TemplateLightningModule(input_dim=64, hidden_dim=64)              # fresh model per fold
    trainer = production_trainer(max_epochs=30, patience=5, checkpoint_dir=f"ckpt_fold{fold}",
                                 log_dir=f"logs_fold{fold}")                  # fresh Trainer and callbacks
    trainer.fit(model, DataLoader(to_ds(tr), batch_size=32, shuffle=True), DataLoader(to_ds(va), batch_size=32))
    res = trainer.validate(model, DataLoader(to_ds(va), batch_size=32), ckpt_path="best", weights_only=True)
    scores.append(res[0]["val/acc"])
print("fold accuracies:", np.round(scores, 3), "| mean", np.mean(scores).round(3), "| sd", np.std(scores, ddof=1).round(3))
```

These validation scores were also used for checkpoint selection, so they are slightly optimistic; keep a separate test set for the final number.
