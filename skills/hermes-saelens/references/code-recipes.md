# SAELens code recipes (v6 API)

Notebook cells for Google Colab or any Python environment with a GPU. First cell: install the `sae-lens` package with pip (it also installs `transformer-lens` and `torch` if missing). Each recipe below assumes the setup cell has been run.

## Setup cell (shared by all recipes)

```python
import torch
from transformer_lens import HookedTransformer
from sae_lens import SAE

device = "cuda" if torch.cuda.is_available() else "cpu"   # GPU if the runtime has one

model = HookedTransformer.from_pretrained("gpt2-small", device=device)
# v6: from_pretrained returns just the SAE (not a tuple)
sae = SAE.from_pretrained(
    release="gpt2-small-res-jb",
    sae_id="blocks.8.hook_resid_pre",   # layer 8, residual stream before the block
    device=device,
)
# If the config dict and feature sparsity are needed too:
# sae, cfg_dict, sparsity = SAE.from_pretrained_with_cfg_and_sparsity(
#     release="gpt2-small-res-jb", sae_id="blocks.8.hook_resid_pre", device=device)

print(f"SAE input dim: {sae.cfg.d_in}")       # 768 for GPT-2 small
print(f"SAE hidden dim: {sae.cfg.d_sae}")
print(f"Expansion factor: {sae.cfg.d_sae / sae.cfg.d_in:.1f}x")
```

## SAE object quick reference

| Attribute / method | Shape or effect |
|---|---|
| `sae.W_enc` | [d_in, d_sae] encoder weights |
| `sae.W_dec` | [d_sae, d_in] decoder weights; row i is feature i's direction |
| `sae.b_enc`, `sae.b_dec` | [d_sae], [d_in] biases |
| `sae.encode(acts)` | [batch, pos, d_in] → [batch, pos, d_sae] |
| `sae.decode(feats)` | [batch, pos, d_sae] → [batch, pos, d_in] |
| `sae(acts)` | encode + decode (reconstruction) |
| `sae.save_model(path)` / `SAE.load_from_disk(path, device=...)` | save / load |
| `sae.cfg.hook_name`, `sae.cfg.d_in`, `sae.cfg.d_sae` | config values |

Other classes: `HookedSAETransformer` (a TransformerLens model with SAEs spliced in: `model.add_sae(sae)`, `model.run_with_saes(tokens, saes=[sae])`, `model.run_with_cache_with_saes(tokens, saes=[sae])`), `ActivationsStore` (collects and batches activations for training), `upload_saes_to_huggingface` (share a trained SAE; needs a Hugging Face token).

## Recipe 1: Top features per token and reconstruction quality

```python
prompt = "The capital of France is Paris"
tokens = model.to_tokens(prompt)
_, cache = model.run_with_cache(tokens)
activations = cache["resid_pre", 8]          # [1, seq_len, 768]

features = sae.encode(activations)           # [1, seq_len, d_sae]

active_per_token = (features > 0).sum(dim=-1)
print(f"Average active features per token (L0): {active_per_token.float().mean():.1f}")

str_tokens = model.to_str_tokens(prompt)
for pos in range(len(str_tokens)):
    top = features[0, pos].topk(5)
    print(f"\nToken {str_tokens[pos]!r}:")
    for idx, val in zip(top.indices, top.values):
        print(f"  Feature {idx.item()}: {val.item():.3f}")

reconstructed = sae.decode(features)
mse = ((activations - reconstructed) ** 2).mean()
print(f"\nReconstruction MSE: {mse.item():.6f}")
```

Note: the first token of every GPT-2 prompt (beginning-of-text) often has unusually large activations; ignore it when looking for meaningful features.

## Recipe 2: What makes one feature fire

```python
feature_idx = 1234            # the feature to investigate
test_texts = [
    "The scientist conducted an experiment",
    "I love chocolate cake",
    "The code compiles successfully",
    "Paris is beautiful in spring",
]
for text in test_texts:
    toks = model.to_tokens(text)
    _, c = model.run_with_cache(toks)
    f = sae.encode(c["resid_pre", 8])
    print(f"{f[0, :, feature_idx].max().item():.3f}: {text}")
```

Use many texts (20 or more), including ones expected to be negative, before naming a feature.

## Recipe 3: Features shared by prompts about one concept

```python
prompts = [
    "The Eiffel Tower is located in",
    "Paris is the capital of",
    "France's largest city is",
    "The Louvre museum is in",
]
all_features = []
for p in prompts:
    toks = model.to_tokens(p)
    _, c = model.run_with_cache(toks)
    f = sae.encode(c["resid_pre", 8])
    all_features.append(f[0].max(dim=0).values)   # max over positions
all_features = torch.stack(all_features)          # [n_prompts, d_sae]

mean_act = all_features.mean(dim=0)
min_act = all_features.min(dim=0).values
consistent = (min_act > 0.5).nonzero().squeeze(-1)  # active in every prompt
print(f"Features active in all prompts: {len(consistent)}")
if len(consistent) > 0:
    top = mean_act[consistent].topk(min(10, len(consistent)))
    for i, v in zip(top.indices, top.values):
        print(f"  Feature {consistent[i].item()}: mean activation {v.item():.3f}")
```

## Recipe 4: Feature attribution for one predicted word

```python
prompt = "The capital of France is"
tokens = model.to_tokens(prompt)
_, cache = model.run_with_cache(tokens)
feats = sae.encode(cache["resid_pre", 8])[0, -1]     # [d_sae], final position

target = model.to_single_token(" Paris")
# contribution = feature activation x (decoder direction . unembedding column)
contrib = feats * (sae.W_dec @ model.W_U[:, target])   # [d_sae]

top = contrib.topk(10)
print("Top features pushing toward ' Paris':")
for i, v in zip(top.indices, top.values):
    print(f"  Feature {i.item()}: {v.item():.3f}")
```

This is a direct-path estimate: it ignores how later layers transform the signal, so confirm with ablation.

## Recipe 5: Steering with a feature

```python
def steer_with_feature(prompt, feature_idx, strength=5.0, max_new_tokens=30):
    toks = model.to_tokens(prompt)
    direction = sae.W_dec[feature_idx]               # [d_model]

    def steering_hook(activation, hook):
        activation[:, :, :] += strength * direction  # add at all positions
        return activation

    with model.hooks(fwd_hooks=[(sae.cfg.hook_name, steering_hook)]):
        out = model.generate(toks, max_new_tokens=max_new_tokens)
    return model.to_string(out[0])

print(steer_with_feature("I went for a walk and", feature_idx=1234, strength=10.0))
```

Compare with `strength=0.0` (no steering) and try a few strengths; too high a strength produces gibberish.

## Recipe 6: Ablation (switching features off)

```python
prompt = "The capital of France is"
tokens = model.to_tokens(prompt)
target = model.to_single_token(" Paris")

def p_target(logits):
    return torch.softmax(logits[0, -1], dim=-1)[target].item()

baseline = p_target(model(tokens))

def recon_hook(activation, hook):                    # SAE reconstruction, nothing removed
    return sae.decode(sae.encode(activation))
recon_only = p_target(model.run_with_hooks(tokens, fwd_hooks=[(sae.cfg.hook_name, recon_hook)]))
print(f"Baseline P(Paris): {baseline:.4f} | with SAE reconstruction: {recon_only:.4f}")

_, cache = model.run_with_cache(tokens)
top_feats = sae.encode(cache["resid_pre", 8])[0, -1].topk(10).indices

for fi in top_feats:
    def ablation_hook(activation, hook, fi=fi):
        f = sae.encode(activation)
        f[:, :, fi] = 0
        return sae.decode(f)
    p = p_target(model.run_with_hooks(tokens, fwd_hooks=[(sae.cfg.hook_name, ablation_hook)]))
    change = (p - recon_only) / recon_only * 100
    print(f"Ablate feature {fi.item()}: P(Paris)={p:.4f} ({change:+.1f}% vs reconstruction)")
```

Comparing against the reconstruction-only run separates the effect of one feature from the SAE's general reconstruction error.

## Recipe 7: Training a custom SAE (v6 nested config)

```python
from sae_lens import (
    LanguageModelSAETrainingRunner,
    LanguageModelSAERunnerConfig,
    StandardTrainingSAEConfig,
    LoggingConfig,
)

cfg = LanguageModelSAERunnerConfig(
    sae=StandardTrainingSAEConfig(
        d_in=768,                 # model dimension (GPT-2 small)
        d_sae=768 * 8,            # expansion factor 8
        l1_coefficient=8e-5,      # sparsity penalty
        apply_b_dec_to_input=True,
        normalize_activations="expected_average_only_in",
    ),
    model_name="gpt2-small",
    hook_name="blocks.8.hook_resid_pre",   # layer inferred from hook_name
    lr=4e-4,
    l1_warm_up_steps=1000,
    train_batch_size_tokens=4096,
    training_tokens=10_000_000,             # small demo; full recipe uses 100_000_000
    dataset_path="monology/pile-uncopyrighted",
    context_size=128,
    logger=LoggingConfig(
        log_to_wandb=False,                 # True needs a Weights & Biases account
        wandb_project="sae-training",
    ),
    checkpoint_path="checkpoints",
    n_checkpoints=5,
)

trainer = LanguageModelSAETrainingRunner(cfg)
sae = trainer.run()
sae.save_model("my_trained_sae")
```

Other SAE types: swap the `sae=` sub-config, e.g. `TopKTrainingSAEConfig(d_in=768, d_sae=768*8, k=50)` for exactly 50 active features, `GatedTrainingSAEConfig(...)`, or `JumpReLUTrainingSAEConfig(...)` (uses `l0_coefficient`).

Metrics to read during or after training: `l0`, `ce_loss_score`, `mse_loss`, `l1_loss`, dead-feature count. Compare with the targets table in SKILL.md.

## Common issues

| Problem | Fix |
|---|---|
| An unpacking error on `sae, cfg_dict, sparsity = SAE.from_pretrained(...)` | v6 returns only the SAE; remove the tuple unpacking or use `from_pretrained_with_cfg_and_sparsity` |
| An "unexpected keyword argument" error for `hook_layer`, `architecture` or `use_ghost_grads` | old flat config; move SAE options into `sae=...` and drop removed options |
| High dead-feature ratio | `l1_warm_up_steps=1000` instead of 0 |
| Poor reconstruction | `d_sae=768*16`, `l1_coefficient=5e-5` |
| Features not interpretable | `l1_coefficient=1e-4`, or TopK with `k=50` |
| CUDA out of memory | `train_batch_size_tokens=2048`, `store_batch_size_prompts=4`, `n_batches_in_buffer=8` |
| Very slow | runtime has no GPU; switch the Colab runtime type to GPU |
| `to_single_token` error | the word splits into several tokens; pick a word that is one token (with its leading space) |

## Further reading (for the student to look up)

- Bricken et al. (2023), "Towards Monosemanticity" (Anthropic).
- Templeton et al. (2024), "Scaling Monosemanticity" (Anthropic).
- Cunningham et al. (2024), "Sparse Autoencoders Find Highly Interpretable Features in Language Models", ICLR 2024.
- The official SAELens tutorials (loading and analysing, training, logit lens with features) and the ARENA course on superposition and SAEs.
