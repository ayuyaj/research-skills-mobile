# Templates and file skeletons

Replace every `{{...}}` placeholder. Lines with `§X.Y` cite the paper; `[UNSPECIFIED]` marks choices the paper does not state; `[FROM_OFFICIAL_CODE]` marks values taken from the authors' code.

## REPRODUCTION_NOTES.md

```markdown
# Reproduction Notes: {{PAPER_TITLE}}

> This document records every implementation choice, whether the paper specified it,
> and what alternatives exist. If you are reproducing this paper, read this first.

## Paper
- **Title:** {{PAPER_TITLE}}
- **Authors:** {{AUTHORS}}
- **Year:** {{YEAR}}
- **arXiv:** https://arxiv.org/abs/{{ARXIV_ID}}
- **Official code:** {{URL or "None found"}}

## What this implements
{{one-paragraph contribution statement from Stage 2}}

## Verified against
- [ ] Paper equations (§X.Y, Eq. N)
- [ ] Paper Algorithm box (Algorithm 1)
- [ ] Official code (link specific files/lines)
- [ ] Well-known reimplementation (name, link)
- [ ] None — based solely on the paper text
- [ ] Walkthrough sanity checks run (where: this chat / Colab / not yet)

## Unspecified choices
| Component | Our Choice | Alternatives | Paper Quote (if partial) | Section |
|---|---|---|---|---|
| LayerNorm epsilon | 1e-6 | 1e-5 (PyTorch default), 1e-8 | — | — |
| Activation in FFN | GELU | ReLU, SiLU | — | — |
| Weight initialization | PyTorch defaults | Xavier, normal(0, 0.02) | — | — |
| Dropout placement | after attention + FFN | various | "We use dropout" | §3.3 |

## Known deviations
| Deviation | Paper says | We do | Reason |
|---|---|---|---|
| Figure vs text | Figure 1 shows post-norm | pre-norm | §3.2 text says pre-norm; figure likely outdated |

## Expected results
| Metric | Paper's number | Dataset | Conditions |
|---|---|---|---|
| {{metric}} | {{value}} | {{dataset}} | {{e.g. Table 1, best config}} |

Exact reproduction needs every unspecified choice above to match, plus the same data,
hardware and seeds. Small deviations (0.1–0.5%) are normal even for correct code.

## Debugging tips
1. **Loss not decreasing**: check pre-norm vs post-norm; post-norm without warmup often diverges.
2. **NaN in attention**: a fully masked row gives NaN after softmax; check the mask.
3. **Lower accuracy than the paper**: check label smoothing, the LR schedule, and model.eval().

## Scope decisions
### Implemented
- {{component}} — {{reason}}
### Intentionally excluded
- {{component}} — {{reason}}
### Needed for full reproduction (not included)
- {{component}} — {{what it is, where to get it}}

## References
- {{citation}} — {{what was taken from it}}
```

## README.md (of the generated project)

````markdown
# {{PAPER_TITLE}}

Implementation of [{{PAPER_TITLE}}](https://arxiv.org/abs/{{ARXIV_ID}}) ({{AUTHORS}}, {{YEAR}}).

## What this implements
{{contribution statement}}

## Quick start
Install the packages listed in requirements.txt (in Colab most are already installed;
add any missing one with pip in the first cell), then:

```python
from src.model import {{MODEL_CLASS}}, ModelConfig
import torch

config = ModelConfig()
model = {{MODEL_CLASS}}(config)
x = torch.randn({{EXAMPLE_INPUT_SHAPE}})
print(model(x).shape)  # {{EXPECTED_OUTPUT_SHAPE}}
```

## File structure
```
{{PAPER_SLUG}}/
├── README.md               # this file
├── REPRODUCTION_NOTES.md   # what is specified vs assumed — read first
├── requirements.txt
├── src/
│   ├── model.py            # {{...}}
│   ├── loss.py             # {{...}}
│   ├── data.py             # {{...}}
│   ├── train.py            # {{...}}
│   ├── evaluate.py         # {{...}}
│   └── utils.py            # {{...}}
├── configs/
│   └── base.yaml           # all hyperparameters, each cited or flagged
└── notebooks/
    └── walkthrough.ipynb   # paper sections → code → sanity checks
```

## Important: read REPRODUCTION_NOTES.md
Every choice the paper does not specify is flagged there. Read it before using this code for research.

## Citation
```bibtex
{{BIBTEX_ENTRY}}
```
````

## configs/base.yaml

```yaml
# Configuration for {{PAPER_TITLE}}
# Paper: https://arxiv.org/abs/{{ARXIV_ID}}
# §X.Y = cited from the paper; [UNSPECIFIED] = our choice; [FROM_OFFICIAL_CODE] = authors' code
# All hyperparameters in one place. No magic numbers in code.

model:
  d_model: 512          # §3.1 — "d_model = 512"
  n_heads: 8            # §3.1 — "h = 8"
  dropout: 0.1          # §4.1 — "P_drop = 0.1"
  activation: "relu"    # [UNSPECIFIED] — activation in FFN not stated; alternatives: gelu, silu
  norm_eps: 1.0e-6      # [UNSPECIFIED] — LayerNorm epsilon not stated

training:
  optimizer: "adam"     # §X.Y — "quote"
  lr: 0.0001
  betas: [0.9, 0.999]   # [UNSPECIFIED] — PyTorch Adam defaults
  eps: 1.0e-8           # [UNSPECIFIED] — PyTorch Adam defaults
  weight_decay: 0.0     # [UNSPECIFIED] — no weight decay mentioned
  schedule: "cosine"    # §X.Y — "we use cosine annealing"
  warmup_steps: 1000    # §X.Y — "linear warmup for 1000 steps"
  total_steps: 100000   # §X.Y — "we train for 100k steps"
  gradient_clip: 1.0    # [UNSPECIFIED] — common default
  batch_size: 256       # §X.Y — "batch size of 256"
  batch_size_note: "total"   # §X.Y — "total across 8 GPUs", or [UNSPECIFIED]
  # hardware (reference only): gpus: 8, precision: fp32 [UNSPECIFIED]

data:
  dataset: "{{DATASET_NAME}}"   # §X.Y
  data_dir: "data/"             # set to where you put the data
  seq_length: 512               # §X.Y

eval:
  metric: "accuracy"            # §X.Y — "we report top-1 accuracy"
  eval_every: 1000              # [UNSPECIFIED] — evaluation frequency not stated
```

## src/model.py

```python
"""
{{PAPER_TITLE}} — Model Architecture

Paper: https://arxiv.org/abs/{{ARXIV_ID}}
Implements: {{one-line description}}

Section references:
  §X.Y — {{what it describes}}
"""

import math
from dataclasses import dataclass
from typing import Optional, Tuple

import torch
import torch.nn as nn
import torch.nn.functional as F


@dataclass
class ModelConfig:
    """Configuration for {{MODEL_NAME}}. Defaults from the paper unless marked [UNSPECIFIED]."""
    # §X.Y — "quote"
    d_model: int = 512
    # [UNSPECIFIED] LayerNorm epsilon not stated — Using: 1e-6 — Alternatives: 1e-5, 1e-8
    norm_eps: float = 1e-6


class ComponentA(nn.Module):
    """§X.Y — {{component from the paper}}.

    "{{exact quote describing it}}"
    """

    def __init__(self, config: ModelConfig):
        super().__init__()
        # layers, each with a § citation or [UNSPECIFIED] note

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # every line with a shape comment: (batch, seq, d_model) -> ...
        return x


class MainModel(nn.Module):
    """§X — {{paper's name for the model}}.

    Composed of:
      - ComponentA (§X.Y)
      - ComponentB (§X.Z)
    """

    def __init__(self, config: ModelConfig):
        super().__init__()
        self.block = ComponentA(config)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """Forward pass in the order of §X.Y.

        Args:
            x: {{description}} — shape (batch, ...)
        Returns:
            {{description}} — shape (batch, ...)
        """
        return self.block(x)  # (batch, ...) -> (batch, ...)
```

## src/loss.py

```python
"""{{PAPER_TITLE}} — Loss Functions. §X.Y, Eq. N — {{description}}"""

import torch
import torch.nn as nn
import torch.nn.functional as F


class PaperLoss(nn.Module):
    """§X.Y, Eq. N — {{loss name}}.

    "{{exact quote}}"
    Formula as written in the paper:  L = {{...}}
    """

    def __init__(self, temperature: float):
        super().__init__()
        self.temperature = temperature  # §X.Y specifies {{value}}

    def forward(self, predictions: torch.Tensor, targets: torch.Tensor) -> torch.Tensor:
        # step by step following Eq. N, each intermediate with a shape comment
        # NOTE on numerical stability: {{log-sum-exp, epsilons, where PyTorch's built-in differs}}
        raise NotImplementedError("Fill in Eq. N")
```

## src/data.py

```python
"""
{{PAPER_TITLE}} — Dataset skeleton. §X.Y — {{data description}}

You must:
  1. Download the dataset from {{DATASET_URL}} (not downloaded automatically)
  2. Set data_dir in configs/base.yaml
  3. Implement the dataset-specific parts marked TODO
"""

from pathlib import Path
from typing import Dict

import torch
from torch.utils.data import Dataset


class PaperDataset(Dataset):
    """§X.Y — "{{quote about the dataset}}"

    Expected data format: {{file structure / format}}
    How to obtain: {{instructions}}
    Preprocessing (from the paper): {{steps}}
    """

    def __init__(self, data_dir: str, split: str = "train"):
        self.data_dir = Path(data_dir)
        self.split = split  # "train", "val" or "test"
        self.samples = self._load_samples()

    def _load_samples(self) -> list:
        # TODO: list the samples for this split
        raise NotImplementedError("Download the dataset and implement _load_samples()")

    def _preprocess(self, sample):
        # TODO: preprocessing as described in §X.Y
        raise NotImplementedError("Implement preprocessing per §X.Y")

    def __len__(self) -> int:
        return len(self.samples)

    def __getitem__(self, idx: int) -> Dict[str, torch.Tensor]:
        # Returns e.g. {"input": (seq_len,) long tensor, "target": (seq_len,) long tensor}
        return self._preprocess(self.samples[idx])
```

## src/train.py (only if training is in scope)

```python
"""{{PAPER_TITLE}} — Training. §X.Y — {{training description}}"""

import math
import yaml
import torch
import torch.nn as nn

from src.model import MainModel, ModelConfig
from src.loss import PaperLoss


def load_config(path: str = "configs/base.yaml") -> dict:
    with open(path) as f:
        return yaml.safe_load(f)


def build_optimizer(model: nn.Module, config: dict) -> torch.optim.Optimizer:
    """§X.Y — "{{quote about the optimizer}}" """
    t = config["training"]
    # [ASSUMPTION] No weight decay on biases and normalization layers; paper does not say
    no_decay = ["bias", "LayerNorm.weight", "LayerNorm.bias"]
    groups = [
        {"params": [p for n, p in model.named_parameters() if p.requires_grad and not any(nd in n for nd in no_decay)],
         "weight_decay": t["weight_decay"]},
        {"params": [p for n, p in model.named_parameters() if p.requires_grad and any(nd in n for nd in no_decay)],
         "weight_decay": 0.0},
    ]
    if t["optimizer"] == "adam":
        return torch.optim.Adam(groups, lr=t["lr"], betas=tuple(t["betas"]), eps=t["eps"])
    if t["optimizer"] == "adamw":
        return torch.optim.AdamW(groups, lr=t["lr"], betas=tuple(t["betas"]), eps=t["eps"])
    if t["optimizer"] == "sgd":
        return torch.optim.SGD(groups, lr=t["lr"], momentum=t.get("momentum", 0.9))
    raise ValueError(f"Unknown optimizer: {t['optimizer']}")


def build_scheduler(optimizer: torch.optim.Optimizer, config: dict):
    """§X.Y — "{{quote about the LR schedule}}" (per-step schedule)"""
    t = config["training"]
    warmup, total = t.get("warmup_steps", 0), t["total_steps"]
    if t.get("schedule", "constant") == "constant":
        return None
    if t["schedule"] == "cosine":
        def f(step: int) -> float:
            if step < warmup:
                return step / max(warmup, 1)
            return 0.5 * (1.0 + math.cos(math.pi * (step - warmup) / max(total - warmup, 1)))
    elif t["schedule"] == "linear":
        def f(step: int) -> float:
            if step < warmup:
                return step / max(warmup, 1)
            return max(0.0, (total - step) / max(total - warmup, 1))
    else:
        raise ValueError(f"Unknown schedule: {t['schedule']}")
    return torch.optim.lr_scheduler.LambdaLR(optimizer, f)


def train_step(model, batch, loss_fn, optimizer, scheduler, clip) -> float:
    """One step of the paper's training procedure (§X.Y / Algorithm 1)."""
    model.train()
    optimizer.zero_grad(set_to_none=True)
    loss = loss_fn(model(batch["input"]), batch["target"])
    loss.backward()
    if clip is not None:
        torch.nn.utils.clip_grad_norm_(model.parameters(), clip)  # after backward, before step
    optimizer.step()
    if scheduler is not None:
        scheduler.step()  # per step
    return loss.item()
```

## src/evaluate.py

```python
"""{{PAPER_TITLE}} — Evaluation metrics only (no data or model loading). §X.Y"""

from typing import Dict
import torch


def compute_metric(predictions: torch.Tensor, targets: torch.Tensor) -> float:
    """§X.Y — "{{quote about the metric}}"

    NOTE: {{which implementation is used and how it may differ, e.g. sacreBLEU vs NLTK}}
    """
    raise NotImplementedError


def compute_all_metrics(predictions: torch.Tensor, targets: torch.Tensor) -> Dict[str, float]:
    """All metrics in the paper's main results table (§X.Y)."""
    return {"metric": compute_metric(predictions, targets)}
```

## PAPER_GUIDE.md (educational mode only)

```markdown
# Paper guide: {{PAPER_TITLE}}

## The big idea in plain words
{{2-3 sentences a secondary school student can follow}}

## Words you need
- {{term}}: {{plain explanation}}

## Section by section
### §1 Introduction
What it says: ... Why it matters: ... Where it appears in the code: ...
### §3 Method
...

## Questions to check your understanding
1. ...
```

## Example of review coverage (from a worked DDPM example)

A short self-review after generation helps the student see what is and is not covered:

| Paper content | Implemented? | Where / why not |
|---|---|---|
| Forward diffusion q(x_t given x_0), Eq. 4 | yes | `utils.py: q_sample()` |
| L_simple objective, Eq. 14 | yes | `loss.py` |
| Algorithm 1 (training), Algorithm 2 (sampling) | yes | `train.py`, `utils.py: sample()` |
| EMA 0.9999 (§4) | yes | `utils.py: EMA` |
| Batch size 128, gradient clipping 1.0, data scaled to [-1, 1] | yes | `[FROM_OFFICIAL_CODE]`, not in the paper |
| Full variational bound L_vlb, learned variance | no | the paper recommends L_simple with fixed variance |
| CelebA-HQ / LSUN experiments, compression analysis | no | not the core contribution |
