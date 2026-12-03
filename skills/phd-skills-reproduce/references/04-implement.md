# Stage 4: Implementation

Write the code that fills the gaps. Goal: as little new code as possible, as much reuse of the existing repository as possible. Claude writes the code in the chat; the student runs it in Google Colab, Kaggle or on their own machine.

## Set up the environment

In Colab or Kaggle most core libraries (PyTorch, NumPy) are already there. Add only what the paper's code imports (for example `timm`, `einops`, `pyyaml`), one package at a time as imports fail, using a `%pip` notebook cell followed by the package names.

On a lab machine, use a fresh virtual environment so the reproduction does not depend on other projects. Record the library versions used (for example `!pip freeze > requirements.txt`).

## Reuse before writing

Before writing any new file:
1. Check the repository for an existing scaffold (folders like `scripts/` or `tools/` with starter training code). Even incomplete, it shows the right import and config conventions.
2. Match the repository's style: if it uses `argparse`, do not introduce `hydra`; if configs are YAML, do not introduce TOML; if it uses PyTorch Lightning, do not write a raw training loop.
3. Take missing pieces from established libraries (`timm`, `transformers`, `accelerate`) rather than writing them from scratch.

## Write the missing pieces

One file per concern, only for components marked missing in `inventory.md`:
- `train.py`: the training loop (most often missing),
- `configs/<paper-name>-default.yaml`: the settings matching `gaps_filled.md`,
- `optim_factory.py`: optimizer and schedule construction, if not already present,
- `losses.py`: loss functions matching the paper's equations, if not already present,
- `eval.py`: the paper's evaluation protocol, if missing or different.

Keep files small. A 200-line training loop is suspicious.

## Config first

Write the config before the training loop. The config is the contract between `gaps_filled.md` and the code: every value in the config appears in `gaps_filled.md` with its provenance.

```yaml
# configs/repro-default.yaml
optimizer:
  name: AdamW
  lr: 3e-4
  weight_decay: 0.05
  betas: [0.9, 0.999]
  eps: 1e-8

schedule:
  epochs: 100
  warmup_epochs: 5
  warmup_type: linear
  decay: cosine

batch:
  per_device: 64
  global: 512   # checked at runtime

# ... rest matching gaps_filled.md
```

## One change per gap

Save each gap fill as its own change, tied to its provenance. With Git, that means one commit per gap:

```
config: optimizer block from paper §4.1 + hyperparameter table

Optimizer is AdamW (lr=3e-4, wd=0.05, betas=default).
betas tagged [framework default] since the paper says "default AdamW settings".
```

```
losses: cross-entropy + KL-divergence-with-teacher from paper eq 3-4

L = CE(student, label) + 0.5 * KL(student || teacher) at T=4.
Coefficients from paper §4.1.
```

Without Git, keep a dated change log in `gaps_filled.md`. Benefits: when results diverge, you can see which gap might be wrong; when the authors publish more code, you can compare piece by piece; reviewers can follow each change.

## Imports

Match the repository's import style (absolute imports from a top-level package, or relative imports inside subpackages). A mismatch can silently break how the existing modules find each other.

## What not to do

- Do not refactor the existing code "to make it cleaner" before reproducing the result. Reproduce first.
- Do not add type hints, docstrings or tests to the existing code unless their absence breaks imports.
- Do not fix the existing code's bugs unless they stop the run. The paper's result came from the code as written, bugs included; "fixing" one may explain a failed reproduction.
- Do not skip `train.py` because "the student can write it". The reproduction is incomplete without a runnable launch.

## Output

A working launch, for example in a Colab cell:

```bash
!python train.py --config configs/repro-default.yaml --debug-mode
```

`--debug-mode` should run 10 iterations and exit cleanly. If it does not, stage 6 will be a mess: fix it now, using the error output the student pastes.

## Success criteria

- `train.py` exists and accepts `--config`.
- `configs/repro-default.yaml` matches `gaps_filled.md` one to one.
- `--debug-mode` runs 10 iterations without error (confirmed by pasted output).
- Every change names the gap it filled and the paper section that justified the value.
