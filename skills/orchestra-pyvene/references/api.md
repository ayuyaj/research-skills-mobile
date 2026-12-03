# pyvene API cheat sheet

Standard import: `import pyvene as pv`. Details vary between versions; check `pv.__version__` when something errors.

## IntervenableModel

Wraps any PyTorch model so interventions can be applied.

```python
config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=5, component="block_output",
                            intervention_type=pv.VanillaIntervention)
])
intervenable = pv.IntervenableModel(config, model)

original, intervened = intervenable(base=base_inputs, sources=[source_inputs])
_, out = intervenable(base=base_inputs, sources=[source_inputs],
                      unit_locations={"sources->base": ([[[5]]], [[[5]]])})     # position 5
original, intervened = intervenable(base=base_inputs, sources=[source_inputs],
                                    output_original_output=True)

out = intervenable.generate(base_inputs, sources=[source_inputs], max_new_tokens=50, do_sample=False)

params = intervenable.get_trainable_parameters()       # for trainable interventions
intervenable.save("./dir"); pv.IntervenableModel.load("./dir", model=model)
```

## IntervenableConfig

A container for one or more `RepresentationConfig`s:

```python
config = pv.IntervenableConfig(representations=[
    pv.RepresentationConfig(layer=3, component="block_output", intervention_type=pv.VanillaIntervention),
    pv.RepresentationConfig(layer=5, component="mlp_output", intervention_type=pv.VanillaIntervention),
    pv.RepresentationConfig(layer=7, component="attention_output", intervention_type=pv.VanillaIntervention),
])
```

## RepresentationConfig parameters

| Parameter | Type | Meaning |
|-----------|------|---------|
| `layer` | int | Layer index |
| `component` | str | Which part of the layer (table below) |
| `intervention_type` | class | Intervention class (table below) |
| `unit` | str | Unit to intervene on: `"pos"` (token position), `"h"` (head), etc. |
| `max_number_of_units` | int | Maximum number of units per intervention |
| `low_rank_dimension` | int | Subspace size for trainable interventions |
| `subspace_partition` | list | Dimension ranges, e.g. `[[0, 256], [256, 512]]` |

## Components

| Component | Meaning |
|-----------|---------|
| `block_input` | Input to the transformer block |
| `block_output` | Output of the transformer block |
| `mlp_input` | Input to the MLP |
| `mlp_output` | Output of the MLP |
| `mlp_activation` | MLP hidden activations |
| `attention_input` | Input to attention |
| `attention_output` | Output of attention |
| `attention_value_output` | Attention value output |
| `query_output`, `key_output`, `value_output` | Query, key, value vectors |
| `head_attention_value_output` | Per-head value output |

## Intervention types

| Type | What it does | Use case |
|------|--------------|----------|
| `VanillaIntervention` | Replace base values with source values | Activation patching |
| `AdditionIntervention` | Add source values to base | Steering |
| `SubtractionIntervention` | Subtract source values | Ablation |
| `ZeroIntervention` | Set values to zero | Knock a component out |
| `CollectIntervention` | Record values, change nothing | Probing, analysis |
| `NoiseIntervention` | Add noise | Corruption for causal tracing |
| `RotatedSpaceIntervention` | Trainable full-rank rotation (DAS) | Causal discovery |
| `LowRankRotatedSpaceIntervention` | Trainable low-rank DAS | Find a few causal directions |
| `BoundlessRotatedSpaceIntervention` | DAS that learns the subspace size | Causal discovery |
| `SigmoidMaskIntervention` | Learnable mask | Find which dimensions matter |
| `LoRAIntervention` | LoRA as an intervention (v0.1.8+) | Parameter-efficient steering |

## unit_locations format

```python
{"sources->base": (source_locations, base_locations)}
{"sources->base": ([[[5]]], [[[5]]])}              # one position
{"sources->base": ([[[3, 5, 7]]], [[[3, 5, 7]]])}  # several positions
{"sources->base": ([[[5]]], [[[10]]])}             # source position 5 into base position 10
```

## Supported models

Any PyTorch model; tested families include:

| Family | Models |
|--------|--------|
| GPT-2 | gpt2, gpt2-medium, gpt2-large, gpt2-xl |
| LLaMA | llama-7b, llama-2-7b, llama-2-13b (gated) |
| Pythia | pythia-70m to pythia-12b |
| Mistral | mistral-7b, mixtral-8x7b |
| Gemma | gemma-2b, gemma-7b |
| Vision | BLIP, LLaVA |
| Other | OPT, Phi, Qwen, ESM (proteins), Mamba |

## Common patterns

```python
# Activation patching
pv.RepresentationConfig(layer=layer, component="block_output", intervention_type=pv.VanillaIntervention)

# Position-specific
pv.RepresentationConfig(layer=5, component="block_output", intervention_type=pv.VanillaIntervention,
                        unit="pos", max_number_of_units=1)

# DAS: one causal direction
pv.RepresentationConfig(layer=layer, component="block_output",
                        intervention_type=pv.LowRankRotatedSpaceIntervention, low_rank_dimension=1)
```

Pre-trained interventions shared on the Hugging Face Hub can be loaded with `pv.IntervenableModel.load("<hub name>", model=model)`. The original skill's example loads an "honest LLaMA" steering intervention for Llama-2-7B-chat, which needs a GPU and gated model access.
