---
name: hermes-saelens
description: Explains, plans and writes code for sparse autoencoders (SAEs) with the SAELens and TransformerLens Python libraries, which split a language model's tangled internal activations into separate, interpretable features. Covers loading pre-trained SAEs, training a custom SAE, finding what a feature responds to, feature attribution, steering and ablation, and reading training metrics. Use when the student is learning mechanistic interpretability, wants a runnable notebook for a small model such as GPT-2, or needs help understanding SAE results or errors from a run done elsewhere.
license: MIT
---

# Sparse Autoencoders for Interpretability (SAELens)

Helps a student look inside a language model. A sparse autoencoder (SAE) takes the model's internal numbers at one layer and rewrites them as a much larger set of "features", only a few of which are on at a time, and many of which match a human-readable idea (for example "French cities" or "code syntax"). This skill explains the ideas, writes notebook code with the SAELens library, and interprets the results the student pastes back.

## What to give me

- **What you want to do**: understand the concept, explore features of an existing SAE, train your own, or test what a feature does (steering or ablation).
- **Your setup** if you will run code: usually Google Colab (free, runs in a phone or computer browser) with a GPU runtime, or another machine.
- **Optionally**: prompts or a concept you want to investigate (e.g. "Paris", "negative sentiment"), code you already have, or output and error messages copied from your notebook.

Ask for missing details one at a time. If the student only wants to understand the ideas, no code is needed.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the model, layer, prompts and which features to investigate.

1. **Check the goal and level.** If the student is new, start with the core concepts below in plain language, then offer Workflow 1, the gentlest start.
2. **Pick the workflow** (see below) and say why. Point out when a different tool fits better (see "When to use something else").
3. **Plan before code.** State the model, the layer and hook point (the named spot inside the model where activations are read), the SAE release, and the prompts. For training, state the hyperparameters and the metric targets.
4. **Write the code** from the recipes in [references/code-recipes.md](references/code-recipes.md), adapted to the student's prompts and goal. Use the SAELens v6 API (see Version notes). Make device choice automatic (GPU if available, else CPU) so it also runs without a GPU, just slower.
5. **Explain how to run it**: in Colab, set the runtime to GPU, install the `sae-lens` package (it brings `transformer-lens`) with pip in the first cell, then paste the code cells in order.
6. **Interpret results** the student pastes back: what the numbers mean, whether metrics are healthy (tables below), and what to try next. Never invent outputs, feature numbers or feature meanings; a feature's meaning is a hypothesis until checked on many examples.
7. **Debug** errors with the common-issues table and the version notes.

If a code tool is available in this chat, it may be used for small calculations (for example sizes, d_sae from an expansion factor, or token counts), but downloading models and running SAEs needs a notebook such as Colab.

### Core concepts (explain as needed)

- **Activation**: the list of numbers a model computes at one layer for one token (word piece). For GPT-2 small, each activation has 768 numbers (`d_model` = 768).
- **Polysemantic neuron**: a single neuron that fires for several unrelated things. This happens because of **superposition**: the model stores more concepts than it has neurons by overlapping them.
- **Sparse autoencoder**: a small network trained to rebuild the activation through a much wider but **sparse** middle layer (most values are zero). Each middle unit is a **feature**; ideally each one is **monosemantic** (one meaning).

```
Input activation → Encoder → Sparse features → Decoder → Reconstructed activation
   (d_model)          ↓       (d_sae >> d_model)    ↓          (d_model)
                  sparsity penalty            reconstruction loss
```

- **Loss** (what training tries to make small): `MSE(original, reconstructed) + L1_coefficient × L1(features)`. MSE (mean squared error) measures how badly it rebuilds the activation; the L1 term pushes most features to zero. The L1 coefficient sets the balance.
- Evidence it works: in Anthropic's 2023 "Towards Monosemanticity" study, human raters judged most SAE features (about 70%) genuinely interpretable, finding features for things like DNA sequences, legal language, HTTP requests, Hebrew text and code syntax.

### Workflows

**Workflow 1: Load and analyze a pre-trained SAE** (no training; best first project)
- [ ] Load the model with TransformerLens.
- [ ] Load the matching SAE for the target layer and hook point.
- [ ] Run a prompt, cache activations, encode them to SAE features.
- [ ] List the top-activating features for each token.
- [ ] Check reconstruction quality (reconstruction error or MSE).

Pre-trained releases: `gpt2-small-res-jb` (GPT-2 small, residual-stream SAEs at several layers), `gemma-2b-res` (Gemma 2B), and community SAEs on Hugging Face under the `saelens` tag. Features of many public SAEs can also be browsed on the Neuronpedia website from a phone browser, with URLs of the form `neuronpedia.org/{model}/{layer}-{sae_type}/{feature_id}`, e.g. `neuronpedia.org/gpt2-small/8-res-jb/1234`.

**Workflow 2: Train a custom SAE**
- [ ] Choose the target layer and hook point.
- [ ] Set the expansion factor (d_sae = 4–16 × d_model).
- [ ] Tune the L1 coefficient for the sparsity you want.
- [ ] Turn on L1 warm-up (penalty ramps up gradually) to prevent dead features.
- [ ] Monitor metrics during training (Weights & Biases logging, or printed metrics).
- [ ] Check L0 and CE loss recovered against the targets.
- [ ] Check the dead-feature ratio.

Explain that the full recipe (100 million training tokens) is a long job; on a free Colab GPU suggest a small demo run (e.g. 10 million tokens), and warn that free sessions can disconnect, so checkpoints matter.

**Workflow 3: Feature analysis, attribution, steering and ablation**
- **What activates a feature**: run many varied texts and record the feature's maximum activation on each. Look for the common thread, and include texts that should *not* activate it.
- **Comparing prompts about one concept**: find features active in all of them (candidate concept features).
- **Attribution** (which features push the model toward a given next word): contribution = feature activation × (decoder direction · unembedding column for that word).
- **Steering**: add a feature's decoder direction, times a strength, to the model's activations while generating, and see how the output changes.
- **Ablation** (switching a feature off): encode, set the feature to zero, decode, and measure how the probability of the target word changes. This tests whether the feature actually matters (a causal test), not just whether it is present.

### Key hyperparameters

| Parameter | Typical value | Effect |
|---|---|---|
| `d_sae` | 4–16 × d_model | More features, more capacity |
| `l1_coefficient` | 5e-5 to 1e-4 | Higher = sparser but less accurate |
| `lr` (learning rate) | 1e-4 to 1e-3 | Size of each training step |
| `l1_warm_up_steps` | 500–2000 | Prevents features dying early |

### Evaluation metrics

| Metric | Target | Meaning |
|---|---|---|
| **L0** | 50–200 | Average number of active features per token |
| **CE loss score** | 80–95% | How much of the model's next-word accuracy (cross-entropy) is kept when the SAE's reconstruction replaces the real activation |
| **Dead features** | under 5% | Features that never activate |
| **Explained variance** | over 90% | Reconstruction quality |

### Tuning guide

| If you see... | Try... |
|---|---|
| High L0 (over 200) | Increase `l1_coefficient`, or use a TopK SAE |
| Low CE recovery (under 80%) | Decrease `l1_coefficient`, increase `d_sae` |
| Many dead features (over 5%) | Increase `l1_warm_up_steps` (ghost grads were removed in v6) |
| Features not interpretable | Increase sparsity (higher L1) or use TopK with a fixed k |
| Training unstable | Lower `lr`, add learning-rate warm-up |
| Out of memory | Lower `train_batch_size_tokens`, `store_batch_size_prompts`, `n_batches_in_buffer` |

### SAE architectures

| Architecture | Description | Use case |
|---|---|---|
| Standard | ReLU + L1 penalty | General purpose |
| Gated | Learned gating mechanism | Better sparsity control |
| TopK | Exactly k features active | Consistent sparsity |
| JumpReLU | Learned thresholds; uses `l0_coefficient` | Strong recent results |

### Version notes (common source of errors)

- In SAELens v6, `SAE.from_pretrained(...)` returns **only the SAE**, not a tuple. Use `SAE.from_pretrained_with_cfg_and_sparsity(...)` if the config dict and sparsity are needed. Older tutorials write `sae, cfg_dict, sparsity = SAE.from_pretrained(...)`; update such code.
- v6 training config is **nested**: SAE options (`d_in`, `d_sae`, `l1_coefficient`, `k`) go in a `sae=` sub-config (`StandardTrainingSAEConfig`, `TopKTrainingSAEConfig`, `GatedTrainingSAEConfig`, `JumpReLUTrainingSAEConfig`), logging goes in `logger=LoggingConfig(...)`. Old flat options (`architecture`, `expansion_factor`, `hook_layer`, `activation_fn`, `activation_fn_kwargs`, `use_ghost_grads`, `log_to_wandb` at top level) were removed; the layer is inferred from `hook_name`.
- `LanguageModelSAETrainingRunner` is the training runner; `SAETrainingRunner` still works as an alias.

### When to use something else

- Only basic activation analysis → TransformerLens on its own.
- Causal intervention experiments in general → pyvene or TransformerLens hooks.
- Production steering → direct activation engineering.

## Output

Depending on the request:

- **Concept explanation**: short sections with the diagram above and one worked example.
- **Plan**: a table of model, layer/hook point, SAE release or training config, prompts, and the metrics to check with their targets.
- **Code**: numbered notebook cells in fenced Python blocks, each with a one-line comment on what it does, then "What you should see" describing the expected shape of the output (not invented numbers).
- **Interpretation of pasted output**:

```markdown
## What your results show
| Metric / observation | Your value | Healthy range | Verdict |
|---|---|---|---|
## What this means
[plain-language reading; feature meanings stated as hypotheses]
## Next step
[one concrete experiment or fix]
```

## Limits of the phone version

The original assumes Claude installs SAELens and runs models and training on a GPU machine. On the phone, nothing is downloaded or trained here: Claude explains, plans, writes notebook code for Google Colab or another machine, and interprets the output and errors the student pastes back. Results can only be discussed once the student has run the code.
