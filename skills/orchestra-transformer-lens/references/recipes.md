# TransformerLens recipes for Google Colab

Each recipe is a set of Colab cells. Paste one cell at a time, run it, and check the output before going on. All recipes start with the setup cells.

## Setup (every notebook)

```python
# Cell 1: install TransformerLens inside Colab (this runs on Google's computer, not your phone)
%pip -q install transformer-lens
```

```python
# Cell 2: load a small model
import torch
from transformer_lens import HookedTransformer

model = HookedTransformer.from_pretrained("gpt2-small")
print(f"{model.cfg.n_layers} layers, {model.cfg.n_heads} heads per layer, d_model = {model.cfg.d_model}")
```

```python
# Cell 3: check how your prompts are split into tokens
def show_tokens(text):
    toks = model.to_str_tokens(text)
    print(len(toks), toks)

show_tokens("The Eiffel Tower is in the city of")
show_tokens("The Colosseum is in the city of")
```

If the two prompts have different numbers of tokens, change the corrupted prompt (for example, choose another landmark) until they match.

---

## Recipe 1: Basic activation analysis

Goal: load a model, cache activations, look inside.

```python
prompt = "The capital of France is"
tokens = model.to_tokens(prompt)
logits, cache = model.run_with_cache(tokens)
print("Logits shape:", logits.shape)          # [batch, position, vocabulary]
print("Number of cached activations:", len(cache.keys()))

# Size (norm) of the residual stream after each layer
for layer in range(model.cfg.n_layers):
    resid = cache["resid_post", layer]
    print(f"Layer {layer}: residual norm {resid.norm().item():.2f}")

# Attention pattern shape for layer 0: [batch, head, query position, key position]
print(cache["pattern", 0].shape)

# Top 5 predictions for the next token
probs = torch.softmax(logits[0, -1], dim=-1)
top = probs.topk(5)
for token_id, p in zip(top.indices, top.values):
    print(repr(model.to_string(token_id.unsqueeze(0))), round(p.item(), 3))
```

To save memory, cache only what you need:

```python
logits, cache = model.run_with_cache(tokens, names_filter=lambda name: "resid_post" in name)
```

---

## Recipe 2: Activation patching (causal tracing)

Goal: find which activations causally affect the answer, by copying clean activations into the corrupted run.

Concept:
1. Run the clean input and cache its activations.
2. Run the corrupted input.
3. Patch (copy) one clean activation into the corrupted run.
4. Measure how much of the clean answer comes back.

```python
# Cell A: prompts, answer tokens, metric, baselines
clean_prompt = "The Eiffel Tower is in the city of"
corrupted_prompt = "The Colosseum is in the city of"
clean_tokens = model.to_tokens(clean_prompt)
corrupted_tokens = model.to_tokens(corrupted_prompt)
assert clean_tokens.shape == corrupted_tokens.shape, "Prompts need the same number of tokens"

paris = model.to_single_token(" Paris")   # errors if " Paris" is more than one token
rome = model.to_single_token(" Rome")

def logit_diff(logits):
    """Positive = model prefers Paris over Rome at the last position."""
    return (logits[0, -1, paris] - logits[0, -1, rome]).item()

_, clean_cache = model.run_with_cache(clean_tokens)
clean_score = logit_diff(model(clean_tokens))
corrupted_score = logit_diff(model(corrupted_tokens))
print(f"Clean: {clean_score:.3f}   Corrupted: {corrupted_score:.3f}")
```

```python
# Cell B: patch the whole residual stream, one layer at a time
results = []
for layer in range(model.cfg.n_layers):
    def patch_hook(activation, hook, layer=layer):
        activation[:] = clean_cache["resid_post", layer]
        return activation
    patched = model.run_with_hooks(
        corrupted_tokens,
        fwd_hooks=[(f"blocks.{layer}.hook_resid_post", patch_hook)],
    )
    score = logit_diff(patched)
    normalised = (score - corrupted_score) / (clean_score - corrupted_score)
    results.append(normalised)
    print(f"Layer {layer:2d}: logit diff {score:.3f}  normalised {normalised:.2f}")
```

```python
# Cell C: patch one position at a time in each layer (layer x position grid)
seq_len = clean_tokens.shape[1]
grid = torch.zeros(model.cfg.n_layers, seq_len)
for layer in range(model.cfg.n_layers):
    for pos in range(seq_len):
        def patch_hook(activation, hook, layer=layer, pos=pos):
            activation[:, pos, :] = clean_cache["resid_post", layer][:, pos, :]
            return activation
        patched = model.run_with_hooks(
            corrupted_tokens,
            fwd_hooks=[(f"blocks.{layer}.hook_resid_post", patch_hook)],
        )
        grid[layer, pos] = (logit_diff(patched) - corrupted_score) / (clean_score - corrupted_score)

# Print as a table the student can paste back
labels = model.to_str_tokens(clean_prompt)
print("layer | " + " | ".join(repr(t) for t in labels))
for layer in range(model.cfg.n_layers):
    print(f"{layer:5d} | " + " | ".join(f"{v:.2f}" for v in grid[layer].tolist()))
```

```python
# Cell D (optional): heatmap
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 6))
plt.imshow(grid.numpy(), aspect="auto", cmap="RdBu", vmin=-1, vmax=1)
plt.xticks(range(seq_len), labels, rotation=45)
plt.xlabel("Position"); plt.ylabel("Layer"); plt.colorbar(label="Normalised restoration")
plt.title("Activation patching"); plt.show()
```

TransformerLens also has a ready-made helper, `transformer_lens.patching.generic_activation_patch(model=..., corrupted_tokens=..., clean_cache=..., patching_metric=..., patch_setter=..., activation_name="resid_post", index_axis_names=("layer", "pos"))`. The hand-written loop above is easier to understand first.

Checklist:
- [ ] Clean and corrupted inputs differ minimally
- [ ] Metric captures the behaviour difference
- [ ] Clean activations cached
- [ ] Each (layer, position) patched systematically
- [ ] Results shown as a table or heatmap
- [ ] Causal hotspots identified

---

## Recipe 3: Circuit analysis with direct logit attribution (indirect object identification)

The task: "When John and Mary went to the store, Mary gave a bottle to" → the model should predict " John" (the indirect object, IO) rather than " Mary" (the subject, S). This repeats the setup of the paper "Interpretability in the Wild".

```python
prompt = "When John and Mary went to the store, Mary gave a bottle to"
tokens = model.to_tokens(prompt)
logits, cache = model.run_with_cache(tokens)
john = model.to_single_token(" John")
mary = model.to_single_token(" Mary")
print("Logit difference (IO - S):", (logits[0, -1, john] - logits[0, -1, mary]).item())

# Direct contribution of each head to the logit difference at the final position
head_contrib = torch.zeros(model.cfg.n_layers, model.cfg.n_heads)
direction = model.W_U[:, john] - model.W_U[:, mary]           # [d_model]
for layer in range(model.cfg.n_layers):
    z = cache["z", layer][0, -1]                                # [head, d_head]
    for head in range(model.cfg.n_heads):
        head_out = z[head] @ model.W_O[layer, head]             # [d_model]
        head_contrib[layer, head] = (head_out @ direction).item()

flat = head_contrib.flatten()
top = flat.abs().topk(10)
for idx in top.indices:
    layer, head = divmod(idx.item(), model.cfg.n_heads)
    print(f"L{layer}H{head}: {flat[idx].item():+.3f}")
```

This ignores the scaling from the final LayerNorm, so the numbers are approximate; TransformerLens's `cache.apply_ln_to_stack` and `cache.logit_attrs` give the exact version.

Checklist:
- [ ] Task with clear IO and S tokens
- [ ] Baseline logit difference computed
- [ ] Decomposed by attention head
- [ ] Key components named (name movers, S-inhibition heads, induction heads, as in the paper)
- [ ] Validated with ablation (Recipe 7)

---

## Recipe 4: Induction head detection

Induction heads implement the pattern [A][B] … [A] → [B]: when a token repeats, they look at what came after it last time.

```python
torch.manual_seed(0)
half = 10
seq = torch.randint(1000, 5000, (1, 2 * half))
seq[0, half:] = seq[0, :half]                 # second half repeats the first half

_, cache = model.run_with_cache(seq)
scores = torch.zeros(model.cfg.n_layers, model.cfg.n_heads)
for layer in range(model.cfg.n_layers):
    pattern = cache["pattern", layer][0]      # [head, query pos, key pos]
    for offset in range(half - 1):
        q_pos = half + offset                 # a repeated token
        k_pos = offset + 1                    # the token that followed its first occurrence
        scores[layer] += pattern[:, q_pos, k_pos]
    scores[layer] /= (half - 1)

for layer in range(model.cfg.n_layers):
    for head in range(model.cfg.n_heads):
        if scores[layer, head] > 0.3:
            print(f"L{layer}H{head}: {scores[layer, head]:.3f}")
```

A score near 1 means the head almost always attends to "the token after the previous copy".

---

## Recipe 5: Logit lens

See what the model "would predict" at each layer if it stopped there.

```python
prompt = "The quick brown fox jumps over the lazy"
tokens = model.to_tokens(prompt)
logits, cache = model.run_with_cache(tokens)

accumulated = cache.accumulated_resid(layer=None, incl_mid=False, apply_ln=True)
# shape: [n_layers + 1, batch, pos, d_model]
layer_logits = accumulated @ model.W_U
for layer in range(model.cfg.n_layers + 1):
    probs = torch.softmax(layer_logits[layer, 0, -1], dim=-1)
    best = probs.argmax()
    print(f"Layer {layer:2d}: {model.to_string(best.unsqueeze(0))!r} ({probs[best].item():.3f})")
```

---

## Recipe 6: Steering with activation addition

Add a direction to the residual stream to push the model's behaviour.

```python
layer = 6
_, pos_cache = model.run_with_cache(model.to_tokens("I love this! It's absolutely wonderful and"))
_, neg_cache = model.run_with_cache(model.to_tokens("I hate this! It's absolutely terrible and"))
steering_vector = (pos_cache["resid_post", layer].mean(dim=1)
                   - neg_cache["resid_post", layer].mean(dim=1))      # [1, d_model]

def steer_hook(activation, hook):
    activation += 2.0 * steering_vector
    return activation

test_tokens = model.to_tokens("The movie was")
torch.manual_seed(0)
print("Normal: ", model.to_string(model.generate(test_tokens, max_new_tokens=20)[0]))
torch.manual_seed(0)
with model.hooks(fwd_hooks=[(f"blocks.{layer}.hook_resid_post", steer_hook)]):
    print("Steered:", model.to_string(model.generate(test_tokens, max_new_tokens=20)[0]))
```

Try different layers and strengths (the 2.0) and compare. Generation is random, so fix the seed and run several samples before drawing conclusions.

---

## Recipe 7: Ablation (knocking a component out)

```python
def zero_head_hook(z, hook, head=9):
    z[:, :, head, :] = 0          # z has shape [batch, pos, head, d_head]
    return z

model.reset_hooks()
ablated = model.run_with_hooks(tokens, fwd_hooks=[("blocks.9.attn.hook_z", zero_head_hook)])
```

Compare the metric with and without the ablation. Mean ablation (replacing with the average over many prompts) is often fairer than zeroing.

---

## Using SAELens (optional)

TransformerLens works with SAELens for sparse autoencoders (tools that split activations into more interpretable "features"):

```python
%pip -q install sae-lens
from sae_lens import SAE
sae = SAE.from_pretrained("gpt2-small-res-jb", "blocks.8.hook_resid_pre")
```

Recent SAELens versions changed what `from_pretrained` returns; if this errors, paste the error.

---

## Common issues and fixes

**Hooks persist after debugging.** Old hooks added with `add_hook` stay active.
```python
model.reset_hooks()     # always reset before a new experiment
```

**Tokenisation surprises.** Names may split into several tokens ("Neel" → "Ne" + "el"). Leading spaces matter: " Paris" and "Paris" are different tokens.
```python
print(model.to_str_tokens("Neel", prepend_bos=False))
```

**LayerNorm ignored.** Multiplying a raw residual by weights skips normalisation.
```python
ln_out = model.blocks[layer].ln2(residual)    # apply LayerNorm first
pre_activation = ln_out @ model.W_in[layer]
```

**Memory errors with larger models.** Cache selectively and on CPU:
```python
logits, cache = model.run_with_cache(
    tokens, names_filter=lambda n: "resid_post" in n or "pattern" in n, device="cpu")
```

**Shape mismatch when patching.** The clean and corrupted prompts have different token counts. Use Setup Cell 3 and change a prompt.

**`to_single_token` error.** The answer is more than one token. Pick another answer word or compare the first token only, and say so.

**Closure bug in loops.** Hook functions defined in a loop must take the loop variables as default arguments (`layer=layer, pos=pos`), as in the recipes, or every hook uses the last value.
