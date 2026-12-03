# TransformerLens API cheat sheet

Names can change between versions. If something errors, print `transformer_lens.__version__` and check the error.

## HookedTransformer

The main class: wraps a transformer with a HookPoint on every activation.

```python
from transformer_lens import HookedTransformer
model = HookedTransformer.from_pretrained("gpt2-small")
model = HookedTransformer.from_pretrained("gpt2-medium", device="cuda", dtype=torch.float16)
```

### from_pretrained() parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `model_name` | required | Name from the supported list |
| `fold_ln` | True | Fold LayerNorm weights into the next layer |
| `center_writing_weights` | True | Centre the weights that write to the residual stream |
| `center_unembed` | True | Centre the unembedding weights |
| `dtype` | None | Number precision (e.g. `torch.float16` to save memory) |
| `device` | None | `"cpu"` or `"cuda"` |
| `n_devices` | 1 | Number of devices for model parallelism |

### Supported model families (50+)

| Family | Examples |
|--------|----------|
| GPT-2 | gpt2 (gpt2-small), gpt2-medium, gpt2-large, gpt2-xl |
| EleutherAI | pythia-70m up to pythia-12b, gpt-neo, gpt-j-6b |
| LLaMA | llama-7b, llama-2-7b (gated: need Hugging Face access) |
| Mistral | mistral-7b, mixtral-8x7b |
| Others | phi, qwen, opt, gemma |

For a free Colab notebook, stay with gpt2-small, gpt2-medium or pythia models up to about 1B parameters.

### Weight matrices

| Property | Shape | Meaning |
|----------|-------|---------|
| `W_E` | [d_vocab, d_model] | Token embedding |
| `W_U` | [d_model, d_vocab] | Unembedding (residual → logits) |
| `W_pos` | [n_ctx, d_model] | Positional embedding |
| `W_Q`, `W_K`, `W_V` | [n_layers, n_heads, d_model, d_head] | Query, key, value weights |
| `W_O` | [n_layers, n_heads, d_head, d_model] | Attention output weights |
| `W_in` | [n_layers, d_model, d_mlp] | MLP input weights |
| `W_out` | [n_layers, d_mlp, d_model] | MLP output weights |

### Core methods

```python
logits = model(tokens)                                   # return_type="logits" by default
loss = model(tokens, return_type="loss")
logits, loss = model(tokens, return_type="both")
# other arguments: prepend_bos, start_at_layer, stop_at_layer

logits, cache = model.run_with_cache(tokens)
logits, cache = model.run_with_cache(tokens, names_filter=lambda n: "resid_post" in n, device="cpu")

logits = model.run_with_hooks(tokens, fwd_hooks=[("blocks.5.hook_resid_post", my_hook)])

out = model.generate(tokens, max_new_tokens=50, temperature=0.7, top_k=40, top_p=0.9,
                     freq_penalty=1.0, use_past_kv_cache=True)
```

### Tokenisation

```python
tokens = model.to_tokens("Hello world")                 # [1, seq_len], BOS token added
tokens = model.to_tokens("Hello", prepend_bos=False)
text = model.to_string(tokens)
model.to_str_tokens("Hello world")                      # ['<|endoftext|>', 'Hello', ' world']
model.to_single_token(" Paris")                         # int, or an error if not one token
```

### Hook management

```python
model.reset_hooks()                                     # remove all hooks
model.add_hook("blocks.0.hook_resid_post", my_hook)     # permanent hook
with model.hooks(fwd_hooks=[(name, my_hook)]):          # temporary hooks for a block of code
    ...
```

## ActivationCache

```python
cache["resid_post", 5]                # by short name and layer
cache["blocks.5.hook_resid_post"]     # by full name
```

| Key | Shape | Meaning |
|-----|-------|---------|
| `hook_embed` | [batch, pos, d_model] | Token embeddings |
| `hook_pos_embed` | [batch, pos, d_model] | Positional embeddings |
| `resid_pre, L` | [batch, pos, d_model] | Residual before attention |
| `resid_mid, L` | [batch, pos, d_model] | Residual after attention |
| `resid_post, L` | [batch, pos, d_model] | Residual after MLP |
| `attn_out, L` | [batch, pos, d_model] | Attention output |
| `mlp_out, L` | [batch, pos, d_model] | MLP output |
| `pattern, L` | [batch, head, q_pos, k_pos] | Attention pattern (after softmax) |
| `attn_scores, L` | [batch, head, q_pos, k_pos] | Attention scores (before softmax) |
| `q`, `k`, `v`, L | [batch, pos, head, d_head] | Query, key, value vectors |
| `z, L` | [batch, pos, head, d_head] | Attention output per head (before W_O) |

### Analysis methods

```python
components, labels = cache.decompose_resid(layer=5, return_labels=True, mode="attn")  # or "mlp", "full"
accumulated = cache.accumulated_resid(layer=None, incl_mid=False, apply_ln=True)      # for the logit lens
attrs = cache.logit_attrs(residual_stack, tokens=target_tokens, incorrect_tokens=incorrect_tokens)
head_results = cache.stack_head_results(layer=-1, pos_slice=None)  # [n_layers*n_heads, batch, pos, d_model]
cache = cache.to("cpu"); cache = cache.remove_batch_dim()
for name, act in cache.items(): print(name, act.shape)
```

## HookPoint functions

A hook function takes `(activation, hook)` and returns the (possibly changed) activation; `hook.name` gives its name.

```python
def zero_hook(act, hook):            # zero ablation
    act[:] = 0
    return act

def mean_hook(act, hook):            # mean ablation over the batch
    act[:] = act.mean(dim=0, keepdim=True)
    return act

def patch_hook(act, hook):           # patch position 5 from a clean cache
    act[:, 5, :] = clean_cache[hook.name][:, 5, :]
    return act

def steer_hook(act, hook):           # add a steering vector
    act += 0.5 * steering_vector
    return act
```

## FactoredMatrix

Efficient work with products of weight matrices:

```python
from transformer_lens import FactoredMatrix
QK = FactoredMatrix(model.W_Q[layer], model.W_K[layer].transpose(-2, -1))   # QK circuit
OV = FactoredMatrix(model.W_V[layer], model.W_O[layer])                     # OV circuit
full = QK.AB
U, S, Vh = QK.svd()
```

## Configuration

`model.cfg` holds: `n_layers`, `n_heads`, `d_model`, `d_head`, `d_mlp`, `d_vocab`, `n_ctx`, `act_fn`, `normalization_type` ("LN" or "LNPre").

## Key classes

| Class | Purpose |
|-------|---------|
| `HookedTransformer` | Model wrapper with hooks |
| `ActivationCache` | Dictionary-like store of activations |
| `HookedTransformerConfig` | Model configuration |
| `FactoredMatrix` | Efficient factored matrix operations |

Version notes: v2.0 moved sparse autoencoder support out to SAELens; v3.0 (alpha) adds a "TransformerBridge" for loading other model types.
