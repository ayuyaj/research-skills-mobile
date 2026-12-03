# Stage 3: Gap analysis

The paper says "trained for 100 epochs with AdamW". That sentence hides at least eight settings. This stage extracts every value needed to start a training run, each with a **provenance tag** that says where it came from and therefore how confident we are.

## Provenance tags

Every value gets exactly one:

- `[paper §X]`: stated in the paper's text or a table.
- `[code: <path>:<line>]`: found in the official code.
- `[venue convention]`: common practice at that conference or journal (for example the standard "ImageNet augmentations").
- `[framework default]`: deliberately using the library's default value.
- `[guess: <reasoning>]`: a best guess, with the reasoning written down.

The fewer `[guess]` tags, the more likely the reproduction will match.

## What to extract

For each component marked missing in stage 2, fill these blocks in `gaps_filled.md`. The values below are only examples of the format; use the paper's and code's real values.

### Optimizer block

| Setting | Value | Provenance |
|---|---|---|
| optimizer | AdamW | `[paper §4.1]` |
| peak learning rate | 3e-4 | `[paper hyperparameter table]` |
| learning-rate schedule | cosine | `[paper §4.1]` |
| warmup length | 5 epochs | `[paper §4.1]` |
| warmup type | linear | `[guess: framework default]` |
| weight decay | 0.05 | `[paper hyperparameter table]` |
| Adam betas | (0.9, 0.999) | `[guess: PyTorch default; paper says "default settings"]` |
| epsilon | 1e-8 | `[guess: PyTorch default]` |
| gradient clipping | 1.0 | `[paper §4.1]` |
| layer-wise lr decay | none | `[code: not implemented]` |

### Batch size block

| Setting | Value | Provenance |
|---|---|---|
| per-device batch size | 64 | `[paper §4.1]` |
| devices | 8× A100 | `[paper §4.1]` |
| global batch size | 512 | computed; check against the paper's table |
| gradient accumulation | 1 | `[code]` |

If the student has fewer GPUs than the paper, note how the global batch will be kept (gradient accumulation) or how the learning rate will be rescaled, and tag it.

### Schedule block

| Setting | Value | Provenance |
|---|---|---|
| epochs | 100 | `[paper §4.1]` |
| total steps | dataset size × 100 ÷ 512 | computed |
| evaluate every | 5 epochs | `[code]` or `[guess]` |
| save every | 5 epochs | `[code]` or `[guess]` |

### Augmentation pipeline

Reconstruct the **order**, not just the list; order changes the statistics (random crop before or after colour jitter is different).

```yaml
augmentation:
  - { name: RandomResizedCrop, size: 224, scale: [0.08, 1.0] }  # [paper §4.2]
  - { name: RandomHorizontalFlip, p: 0.5 }                      # [paper §4.2]
  - { name: ColorJitter, brightness: 0.4, contrast: 0.4 }       # [paper §4.2]
  - { name: RandAugment, N: 2, M: 9 }                           # [code, default config]
  - { name: ToTensor }                                          # [framework]
  - { name: Normalize, mean: imagenet, std: imagenet }          # [framework]
```

"Standard ImageNet augmentations" is a `[venue convention]` tag: write the assumption out explicitly.

### Loss formulation

For each term in the paper's main loss equation, record its weight and every coefficient, with the equation number:

```yaml
loss:
  - name: CrossEntropy
    weight: 1.0
    label_smoothing: 0.1      # [paper eq 3, lambda_smooth = 0.1]
  - name: KLDivergenceWithTeacher
    weight: 0.5               # [paper eq 4, beta = 0.5]
    temperature: 4.0          # [paper §4.1]
```

### Tricks

The "tricks" often hide the details that decide whether a reproduction works. Check for each and give it a row with provenance:
- label smoothing,
- mixup / cutmix (probability and alpha),
- stochastic depth (drop path rate),
- exponential moving average of weights (decay rate, update frequency),
- gradient checkpointing,
- mixed precision (fp16 / bf16),
- distillation temperature,
- weight initialisation scheme (truncated normal, Kaiming, and so on).

Add an architecture-specific block if the model needs one.

## Round-trip check

After filling `gaps_filled.md`, verify it against `paper.md`: every value tagged `[paper §X]` must really appear in section X. Re-read each cited section and fix any wrong attribution before stage 4.

## Success criteria

- Every component marked missing in stage 2 now has values in `gaps_filled.md`.
- Fewer than 30% of values are `[guess]`. More than that means the paper is under-specified and the reproduction will be approximate; say so to the student.
- The round-trip check finds no contradictions.
