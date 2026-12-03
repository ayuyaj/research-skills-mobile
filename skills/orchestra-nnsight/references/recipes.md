# nnsight recipes for Google Colab

Paste one cell at a time, run it, and check the output before going on. All recipes start with the setup cells. The code follows the nnsight 0.5 style; if a line errors, paste the error and the version number.

## Setup (every notebook)

```python
# Cell 1: install nnsight inside Colab (this runs on Google's computer, not your phone)
%pip -q install nnsight
```

```python
# Cell 2: load GPT-2 and look at its structure
import torch
from nnsight import LanguageModel

model = LanguageModel("openai-community/gpt2", device_map="auto")
print(model)          # shows module names such as transformer.h[0].attn
```

```python
# Cell 3: check how prompts are split into tokens
def show_tokens(text):
    ids = model.tokenizer(text)["input_ids"]
    print(len(ids), [model.tokenizer.decode(i) for i in ids])

show_tokens("The Eiffel Tower is in the city of")
show_tokens("The Colosseum is in the city of")
```

Change a prompt until both have the same number of tokens before patching by position.

---

## Recipe 1: Activation analysis

```python
prompt = "The capital of France is"
n_layers = len(model.transformer.h)          # 12 for GPT-2 small

with model.trace(prompt):
    layer_outputs = [model.transformer.h[i].output[0].save() for i in range(n_layers)]
    logits = model.output.logits.save()

for i, out in enumerate(layer_outputs):
    print(f"Layer {i}: shape {tuple(out.shape)}, norm {out.norm().item():.2f}")

probs = torch.softmax(logits[0, -1], dim=-1)
top = probs.topk(5)
for token_id, p in zip(top.indices, top.values):
    print(repr(model.tokenizer.decode(token_id)), round(p.item(), 3))
```

Notes:
- `model.output` is the Hugging Face output object; `.logits` holds the scores. In some versions `model.output` can be indexed directly (`model.output[0]`).
- Attention weights: GPT-2's attention probabilities are the input to its dropout module, `model.transformer.h[i].attn.attn_dropout.input`. Whether this is filled depends on how the model's attention is implemented; if it errors or is empty, load the model with `attn_implementation="eager"` and try again.

Checklist:
- [ ] Model loaded with the `LanguageModel` wrapper
- [ ] Operations written inside the trace block
- [ ] `.save()` called on every value needed afterwards
- [ ] Saved values used outside the block
- [ ] `.shape`, `.norm()` and similar used for analysis

---

## Recipe 2: Activation patching

```python
# Cell A: prompts, answer tokens, metric, baselines
clean_prompt = "The Eiffel Tower is in the city of"
corrupted_prompt = "The Colosseum is in the city of"
paris = model.tokenizer.encode(" Paris")[0]
rome = model.tokenizer.encode(" Rome")[0]

def logit_diff(logits):
    return (logits[0, -1, paris] - logits[0, -1, rome]).item()

with model.trace(clean_prompt):
    clean_states = [model.transformer.h[i].output[0].save() for i in range(n_layers)]
    clean_logits = model.output.logits.save()
with model.trace(corrupted_prompt):
    corrupted_logits = model.output.logits.save()

clean_score, corrupted_score = logit_diff(clean_logits), logit_diff(corrupted_logits)
print(f"Clean: {clean_score:.3f}   Corrupted: {corrupted_score:.3f}")
```

```python
# Cell B: patch the whole output of one layer at a time
for layer in range(n_layers):
    with model.trace(corrupted_prompt):
        model.transformer.h[layer].output[0][:] = clean_states[layer]
        patched = model.output.logits.save()
    s = logit_diff(patched)
    print(f"Layer {layer:2d}: {s:.3f}  normalised {(s - corrupted_score) / (clean_score - corrupted_score):.2f}")
```

```python
# Cell C: patch one position at a time (layer x position grid)
seq_len = clean_states[0].shape[1]
grid = torch.zeros(n_layers, seq_len)
for layer in range(n_layers):
    for pos in range(seq_len):
        with model.trace(corrupted_prompt):
            model.transformer.h[layer].output[0][:, pos, :] = clean_states[layer][:, pos, :]
            patched = model.output.logits.save()
        grid[layer, pos] = (logit_diff(patched) - corrupted_score) / (clean_score - corrupted_score)

labels = [model.tokenizer.decode(i) for i in model.tokenizer(clean_prompt)["input_ids"]]
print("layer | " + " | ".join(repr(t) for t in labels))
for layer in range(n_layers):
    print(f"{layer:5d} | " + " | ".join(f"{v:.2f}" for v in grid[layer].tolist()))
```

---

## Recipe 3: Cross-prompt activation sharing

Several prompts in one trace with `tracer.invoke`. Values from one prompt can be used in another.

```python
with model.trace() as tracer:
    with tracer.invoke("The cat sat on the mat"):
        cat_hidden = model.transformer.h[6].output[0].save()
    with tracer.invoke("The dog ran through the park"):
        model.transformer.h[6].output[0][:] = cat_hidden     # inject the cat run's layer-6 state
        dog_with_cat = model.output.logits.save()

print(dog_with_cat.shape)
```

The two prompts must have the same number of tokens for a full replacement.

---

## Recipe 4: Steering with activation addition

```python
with model.trace("I love this movie, it's wonderful"):
    positive = model.transformer.h[6].output[0].save()
with model.trace("I hate this movie, it's terrible"):
    negative = model.transformer.h[6].output[0].save()
steering_vector = positive.mean(dim=1) - negative.mean(dim=1)     # [1, hidden size]

test_prompt = "This restaurant is"
with model.trace(test_prompt):
    normal_logits = model.output.logits.save()
with model.trace(test_prompt):
    model.transformer.h[6].output[0][:] += 3.0 * steering_vector
    steered_logits = model.output.logits.save()

top = lambda lg: model.tokenizer.decode(lg[0, -1].argmax())
print("Normal: ", repr(top(normal_logits)))
print("Steered:", repr(top(steered_logits)))
```

### Generation with an intervention

```python
with model.generate("Once upon a time", max_new_tokens=30) as tracer:
    model.transformer.h[5].output[0][:] *= 1.2      # applied while generating
    output = model.generator.output.save()
print(model.tokenizer.decode(output[0]))
```

The generation API differs between nnsight versions (older versions used `model.generate(...)` inside a trace with `tracer.invoke`). If this errors, paste the error.

---

## Recipe 5: Logit lens

```python
prompt = "The quick brown fox jumps over the lazy"
with model.trace(prompt):
    residuals = [model.transformer.h[i].output[0].save() for i in range(n_layers)]

ln_f = model._model.transformer.ln_f          # final LayerNorm
lm_head = model._model.lm_head                # unembedding
with torch.no_grad():
    for i, resid in enumerate(residuals):
        probs = torch.softmax(lm_head(ln_f(resid))[0, -1], dim=-1)
        best = probs.argmax()
        print(f"Layer {i:2d}: {model.tokenizer.decode(best)!r} ({probs[best].item():.3f})")
```

---

## Recipe 6: Gradient analysis

How much does each part of a hidden state affect a chosen output?

```python
target = model.tokenizer.encode(" jumps")[0]
with model.trace("The quick brown fox"):
    hidden = model.transformer.h[5].output[0]
    hidden.retain_grad()
    logits = model.output.logits
    loss = -logits[0, -1, target]
    loss.backward()
    grad = hidden.grad.save()

print("Gradient shape:", grad.shape, " norm:", grad.norm().item())
```

nnsight 0.5 changed gradient access to a `with loss.backward():` block in which `hidden.grad.save()` is called. If the code above errors, ask for the version and use the matching pattern. Gradients are not available with remote execution or the vLLM backend.

---

## Common issues and fixes

**Module path differs between models.**
```python
model.transformer.h[5].output[0]   # GPT-2
model.model.layers[5].output[0]    # LLaMA, Mistral
print(model)                        # check the real names
```

**Forgot to save.** A value not saved inside the trace is not available afterwards.
```python
with model.trace("Hello"):
    hidden = model.transformer.h[5].output[0].save()   # .save() is required
print(hidden.shape)
```

**Memory with many saved activations.** Save only the layers needed, e.g. `for i in [0, 5, 11]`.

**Shape mismatch when patching.** Prompts have different token counts: check with Setup Cell 3.

**Output is a tuple or a tensor depending on version.** If `output[0]` has an unexpected shape, print `type(model.transformer.h[0].output)` inside a trace (saved) and adjust the indexing.

**Remote timeout** (only with NDIF access): pass a longer `timeout` to `model.trace(..., remote=True)`.
