# nnsight API cheat sheet

Names and details change between versions; check `nnsight.__version__` when something errors.

## LanguageModel

Wraps a Hugging Face language model so its internals can be traced.

```python
from nnsight import LanguageModel
model = LanguageModel("openai-community/gpt2", device_map="auto")
model = LanguageModel("gpt2", device_map="auto", torch_dtype=torch.float16)   # half precision to save memory

model._model            # the underlying Hugging Face model
model.tokenizer         # its tokenizer
model._model.config     # its configuration
```

## Tracing

```python
with model.trace("Hello world") as tracer:
    hidden = model.transformer.h[5].output[0].save()
    logits = model.output.save()
print(hidden.shape)      # available after the block ends
```

Optional arguments: `remote=False` (True runs on NDIF, needs access), `validate`, `scan` (shape checking), `timeout` (remote only).

## Proxies

Inside a trace, module accesses return proxies (placeholders). Operations on them are recorded and run later.

```python
with model.trace("Hello"):
    h = model.transformer.h[5].output[0]   # proxy
    first = h[:, 0, :]                      # indexing
    last = h[:, -1, :]
    mean = h.mean(dim=-1).save()            # PyTorch operations, then save
    normed = (h / h.norm()).save()
```

## Modifying values

```python
with model.trace("Hello"):
    model.transformer.h[5].output[0][:] = 0                   # zero out
    model.transformer.h[5].output[0][:] = some_tensor          # replace
    model.transformer.h[5].output[0][:] *= 0.5                 # scale
    model.transformer.h[5].output[0][:] += steering_vector     # add
```

## Module paths

| Model | Embeddings | Layers | Attention | MLP |
|-------|------------|--------|-----------|-----|
| GPT-2 | `transformer.wte` (+ `transformer.wpe` positions) | `transformer.h[i]` | `transformer.h[i].attn` | `transformer.h[i].mlp` |
| LLaMA | `model.embed_tokens` | `model.layers[i]` | `model.layers[i].self_attn` | `model.layers[i].mlp` |
| Mistral | `model.embed_tokens` | `model.layers[i]` | `model.layers[i].self_attn` | `model.layers[i].mlp` |

Final output: `model.output` (logits). To list every module name:

```python
for name, module in model._model.named_modules():
    print(name)
```

## Several prompts in one trace

```python
with model.trace() as tracer:
    with tracer.invoke("First prompt"):
        h1 = model.transformer.h[5].output[0].save()
    with tracer.invoke("Second prompt"):
        h2 = model.transformer.h[5].output[0].save()
```

## Other utilities

```python
with model.trace("Hello") as tracer:
    hidden = model.transformer.h[5].output[0].save()
    tracer.stop()                    # skip the remaining layers
```

## Key API

| Method / property | Purpose |
|-------------------|---------|
| `model.trace(prompt, remote=False)` | Start a tracing context |
| `proxy.save()` | Keep a value for use after the trace |
| `proxy[:] = ...` | Assignment patches the activation |
| `tracer.invoke(prompt)` | Add a prompt inside one trace |
| `model.generate(...)` | Generate text with interventions |
| `model.output` | Final model output (logits) |
| `model._model` | Underlying Hugging Face model |
| `model.session(remote=True)` | Group several traces into one remote request (NDIF) |

## Architecture support

nnsight works with any PyTorch `nn.Module`: transformers (GPT-2, LLaMA, Mistral), state space models (Mamba), vision models (ViT, CLIP) and custom models. The key is knowing the module structure, so print the model first.
