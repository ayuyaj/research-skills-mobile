# pyvene recipes for Google Colab

Paste one cell at a time and check the output before going on. Every recipe starts with the setup cells. In pyvene, the **base** run is the one being changed and the **source** run supplies the values swapped in.

## Setup (every notebook)

```python
# Cell 1: install pyvene inside Colab (this runs on Google's computer, not your phone)
%pip -q install pyvene
```

```python
# Cell 2: load GPT-2 small and its tokenizer
import torch
import pyvene as pv
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("gpt2")
tokenizer = AutoTokenizer.from_pretrained("gpt2")
model.eval()
n_layers = model.config.n_layer
print("Layers:", n_layers)
```

```python
# Cell 3: check tokens
def show_tokens(text):
    ids = tokenizer(text)["input_ids"]
    print(len(ids), [tokenizer.decode(i) for i in ids])

show_tokens("The Eiffel Tower is in the city of")
show_tokens("The Colosseum is in the city of")
```

---

## Recipe 1: Basic activation patching

Swap the layer-8 block output from the source run into the base run.

```python
base_prompt = "The Colosseum is in the city of"       # base: answer should be Rome
source_prompt = "The Eiffel Tower is in the city of"  # source: answer should be Paris
base_inputs = tokenizer(base_prompt, return_tensors="pt")
source_inputs = tokenizer(source_prompt, return_tensors="pt")
rome = tokenizer.encode(" Rome")[0]
paris = tokenizer.encode(" Paris")[0]

config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=8, component="block_output",
                            intervention_type=pv.VanillaIntervention)
])
intervenable = pv.IntervenableModel(config, model)

original, patched = intervenable(base=base_inputs, sources=[source_inputs])
probs = torch.softmax(patched.logits[0, -1], dim=-1)
print(f"P(Rome) = {probs[rome].item():.4f}   P(Paris) = {probs[paris].item():.4f}")
```

The call returns a pair: the original (un-intervened) output and the intervened output.

---

## Recipe 2: Layer sweep (causal tracing with a counterfactual prompt)

Locate where the fact is carried: for each layer, restore the clean (source) activation in the corrupted (base) run, at the last token of the subject.

```python
def p_paris(logits):
    return torch.softmax(logits[0, -1], dim=-1)[paris].item()

with torch.no_grad():
    p_source = p_paris(model(**source_inputs).logits)
    p_base = p_paris(model(**base_inputs).logits)
print(f"Baselines: source {p_source:.4f}  base {p_base:.4f}")

seq_len = base_inputs["input_ids"].shape[1]
results = torch.zeros(n_layers, seq_len)
for layer in range(n_layers):
    config = pv.IntervenableConfig(representations=[
        pv.RepresentationConfig(layer=layer, component="block_output",
                                intervention_type=pv.VanillaIntervention,
                                unit="pos", max_number_of_units=1)
    ])
    intervenable = pv.IntervenableModel(config, model)
    for pos in range(seq_len):
        _, out = intervenable(base=base_inputs, sources=[source_inputs],
                              unit_locations={"sources->base": ([[[pos]]], [[[pos]]])})
        results[layer, pos] = (p_paris(out.logits) - p_base) / (p_source - p_base)

labels = [tokenizer.decode(i) for i in base_inputs["input_ids"][0]]
print("layer | " + " | ".join(repr(t) for t in labels))
for layer in range(n_layers):
    print(f"{layer:5d} | " + " | ".join(f"{v:.2f}" for v in results[layer].tolist()))
```

Checklist:
- [ ] Clean prompt with the target fact
- [ ] Corrupted version (counterfactual subject, same token count)
- [ ] One intervention config per (layer, position)
- [ ] Sweep run, results normalised
- [ ] Causal hotspots identified in the table or heatmap

### Outline: noise-based causal tracing (ROME style)

The original ROME method corrupts the subject's embeddings with noise, then restores clean states one at a time. In pyvene this combines a noise intervention at the input with a restoring intervention:

```python
config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=0, component="block_input",
                            intervention_type=pv.NoiseIntervention),       # corrupt
    pv.RepresentationConfig(layer=target_layer, component="block_output",
                            intervention_type=pv.VanillaIntervention),     # restore
])
```

How sources and positions are passed for the two interventions depends on the pyvene version; check against pyvene's own "Causal Tracing" tutorial before running. The ROME paper used gpt2-xl, which needs a GPU runtime.

---

## Recipe 3: Position-specific intervention

```python
base_inputs = tokenizer("John and Mary went to the store", return_tensors="pt")
source_inputs = tokenizer("Alice and Bob went to the store", return_tensors="pt")

config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=5, component="block_output",
                            intervention_type=pv.VanillaIntervention,
                            unit="pos", max_number_of_units=1)
])
intervenable = pv.IntervenableModel(config, model)

# position 0 only (the first name)
_, out = intervenable(base=base_inputs, sources=[source_inputs],
                      unit_locations={"sources->base": ([[[0]]], [[[0]]])})
```

For several positions at once, set `max_number_of_units` to the number of positions and pass `([[[0, 2]]], [[[0, 2]]])`.

---

## Recipe 4: Attention-output patching for indirect object identification

```python
clean = tokenizer("When John and Mary went to the store, Mary gave a bottle to", return_tensors="pt")
corrupted = tokenizer("When John and Mary went to the store, John gave a bottle to", return_tensors="pt")
john = tokenizer.encode(" John")[0]
mary = tokenizer.encode(" Mary")[0]

def logit_diff(logits):
    """IO - S: positive means the model prefers John."""
    return (logits[0, -1, john] - logits[0, -1, mary]).item()

for layer in range(n_layers):
    config = pv.IntervenableConfig(representations=[
        pv.RepresentationConfig(layer=layer, component="attention_output",
                                intervention_type=pv.VanillaIntervention)
    ])
    intervenable = pv.IntervenableModel(config, model)
    _, out = intervenable(base=corrupted, sources=[clean])
    print(f"Layer {layer:2d}: logit diff = {logit_diff(out.logits):.3f}")
```

Measure `logit_diff` on the clean and corrupted runs without intervention first, so the numbers can be normalised.

---

## Recipe 5: Collecting activations

```python
config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=5, component="block_output",
                            intervention_type=pv.CollectIntervention),
    pv.RepresentationConfig(layer=10, component="attention_output",
                            intervention_type=pv.CollectIntervention),
])
collector = pv.IntervenableModel(config, model)
result = collector(base=tokenizer("Hello world", return_tensors="pt"))
print(type(result), len(result))
```

The collected activations come back with the model output; where exactly in the returned tuple depends on the version, so print the structure first and then index it.

---

## Recipe 6: Steering during generation

Idea: collect a "happy minus sad" direction from an MLP output, then add it during generation with an `AdditionIntervention`.

```python
happy = tokenizer("I am very happy and", return_tensors="pt")
sad = tokenizer("I am very sad and", return_tensors="pt")
# 1. collect layer-6 mlp_output for both prompts (Recipe 5 pattern), then
#    steering_direction = happy_acts.mean(dim=1) - sad_acts.mean(dim=1)

config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=6, component="mlp_output",
                            intervention_type=pv.AdditionIntervention)
])
steerer = pv.IntervenableModel(config, model)
tokenizer.pad_token = tokenizer.eos_token
prompt = tokenizer("Today I feel", return_tensors="pt")
# 2. generate, supplying the direction as the source representation
#    (recent versions accept source_representations=...; check yours)
out = steerer.generate(prompt, source_representations=steering_direction,
                       max_new_tokens=20, do_sample=True, temperature=0.7)
print(out)
```

This is an outline: how a fixed vector is passed in and what `generate` returns vary between versions. Print the result's structure and decode the token IDs with `tokenizer.decode`.

---

## Recipe 7: Interchange intervention training (IIT) with DAS

Goal: learn a low-dimensional subspace of an activation that carries a specific variable (for example, "which country the landmark is in").

Ingredients:
- many training triples: a base input, a source input, and the **counterfactual label**: the answer the model should give if the variable from the source were placed into the base;
- a held-out set of triples for testing.

```python
config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=6, component="block_output",
                            intervention_type=pv.LowRankRotatedSpaceIntervention,
                            low_rank_dimension=1)          # look for one causal direction
])
intervenable = pv.IntervenableModel(config, model)
intervenable.disable_model_gradients()                     # train only the intervention
optimizer = torch.optim.Adam(intervenable.get_trainable_parameters(), lr=1e-3)

for epoch in range(3):
    for base, source, label_id in train_triples:           # tokenized inputs, int label
        optimizer.zero_grad()
        _, out = intervenable(base=base, sources=[source])
        loss = torch.nn.functional.cross_entropy(out.logits[:, -1], torch.tensor([label_id]))
        loss.backward()
        optimizer.step()

# Evaluate: interchange-intervention accuracy on held-out triples
```

Then report the **interchange intervention accuracy**: how often the intervened model gives the counterfactual label on held-out triples. High accuracy with a 1-dimensional subspace is strong evidence the variable is encoded along that direction. `RotatedSpaceIntervention` is the full-rank version; `BoundlessRotatedSpaceIntervention` learns the subspace size; `SigmoidMaskIntervention` learns a mask.

---

## Saving and sharing

```python
intervenable.save("./my_intervention")                                   # Colab session folder
intervenable = pv.IntervenableModel.load("./my_intervention", model=model)
# Hugging Face Hub (needs an account): intervenable.save_intervention("username/my-intervention")
```

Colab files disappear when the session ends; mount Google Drive to keep them.

---

## Common issues and fixes

**Wrong component name.**
```python
pv.RepresentationConfig(component="mlp")          # wrong
pv.RepresentationConfig(component="mlp_output")   # right
```

**Dimension mismatch with positions.** Use `unit="pos"` with `max_number_of_units` equal to the number of positions, and give explicit `unit_locations={"sources->base": ([[[5]]], [[[5]]])}`. Different positions in source and base are allowed: `([[[5]]], [[[10]]])`.

**Different prompt lengths.** Check with Setup Cell 3 and change a prompt.

**Memory with large models.** Intervene on fewer components (one layer at a time), use `torch.no_grad()` when not training, or enable `model.gradient_checkpointing_enable()` when training.

**LoRA as an intervention.** pyvene 0.1.8+ supports `pv.LoRAIntervention` with `low_rank_dimension=16`.

**Return value surprises.** If unpacking `original, intervened = ...` fails, print `type(result)` and its length and adjust.
