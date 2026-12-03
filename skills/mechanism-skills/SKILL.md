---
name: mechanism-skills
description: Routes a question about how a neural network works inside to the right mechanistic-interpretability method, out of eleven families (vocabulary projection, magnitude analysis, representation and parameter analysis, probing, feature dictionary learning, gradient detection, causal attribution, circuit discovery, SHAP, neural feature learning, multimodal concept labelling), then plans the experiment, writes ready-to-run code for Google Colab, and interprets the results with the right strength of claim. Covers which internal object (layer, attention head, neuron, sparse-autoencoder feature, weight, input feature) drives a behaviour, how influential it is, and what changes when it is intervened on, using a cheap-screen then causal-verify pipeline. Use when the student asks why a model does something internally, wants mechanistic evidence for a claim, or wants to try logit lens, probing, activation patching, steering vectors, sparse autoencoders, circuits or SHAP.
license: MIT
---

# Mechanism Skills

Helps a student study **how a neural network computes internally**, not just how well it performs. The method families differ in what signal they use to find the internal object responsible for a behaviour, and in how strong a claim that signal can support.

Key words, explained once:

- **Model internals**: a transformer language model turns tokens (word pieces) into vectors and passes them through **layers**. Each layer has **attention heads** (which move information between token positions) and an **MLP** (a feed-forward block whose units are **neurons**). The running vector at each token position that every layer reads from and adds to is the **residual stream**.
- **Logits**: the model's raw scores for every possible next token; **unembedding** is the final matrix that turns a residual-stream vector into logits.
- **Activation**: the value a component outputs on a given input. **Weights** (parameters) are the fixed learned numbers.
- **Intervention**: changing an activation or weight on purpose and seeing what happens to the output.
- **Correlational vs causal evidence**: "this component is active when the behaviour happens" vs "changing this component changes the behaviour".
- **SAE (sparse autoencoder)**: a separately trained network that rewrites an activation as a few active "features", each ideally meaning one thing.

## What to give me

Ask one at a time, only what is missing:

1. **The question or claim**: what behaviour, in which model, and what you suspect ("layer 8 stores capital cities", "this head copies names").
2. **The model**: name and size, and whether its weights are openly downloadable. Most methods need open weights; only SHAP and some probing-style tests work on a black box.
3. **How the behaviour is measured**: a metric on a fixed prompt set (for example the logit difference between the right and wrong answer token, accuracy on a probe set, a behaviour rate).
4. **Data**: the prompts or dataset, and any contrasting or "corrupted" versions (same prompt with one key detail changed).
5. **Compute**: usually free Google Colab (a browser notebook with a free GPU at times). Small models (GPT-2 small, Pythia-160M to about 1B, Gemma-2-2B) are realistic there; 7B+ models usually are not.
6. **History**: methods already tried on this behaviour and what they showed (confirmed, refuted, inconclusive).

If the question is purely about external performance (accuracy, robustness, calibration) and does not depend on internal structure, say this skill is not the right tool and suggest an ordinary evaluation.

## How to work

Explain the reasoning behind each step so the student learns what each method can and cannot show, and let the student make the key choices (the behaviour metric, the method family, the counterfactual prompts, how strong a claim to make).

### 1. Loading protocol (do not skip levels)

The method notes are layered: this file, then a **family note**, then a **submethod note** in the references. Each level adds detail the level above only sketches.

1. Pick a family with the table in step 2. The summaries here are previews only and are not enough to plan from.
2. Once a family is chosen, read its full note in the references **before** any recommendation, plan or code in that family:
   - Vocabulary projection, magnitude analysis, probing, gradient detection: [references/screening-and-decoding.md](references/screening-and-decoding.md)
   - Causal attribution, circuit discovery, representation and parameter analysis: [references/intervention-methods.md](references/intervention-methods.md)
   - Feature dictionary learning, multimodal concept labelling: [references/feature-methods.md](references/feature-methods.md)
   - SHAP, neural feature learning: [references/attribution-and-theory.md](references/attribution-and-theory.md)
3. Once a submethod is chosen, read its submethod notes in that file **before** choosing hyperparameters, writing code, citing it or recommending it.
4. Never go from this file straight to a submethod: the screen-then-verify pairings, shared metrics and layer and position conventions are defined at the family level.
5. If the analysis switches family or submethod, repeat the cascade; do not carry assumptions across families.

Code starting points are in [references/colab-sketches.md](references/colab-sketches.md).

### 2. Choose the family

| Research question | Start with | Why |
|---|---|---|
| Which components are prominent for this behaviour? | Magnitude analysis | Cheapest screen; surfaces candidates without interventions |
| What semantic content does this state carry, without labels? | Vocabulary projection | Zero-shot, no training, intuitive |
| Is property y linearly decodable from this layer or head? | Probing | Standardized cross-layer comparison with a fixed probe family |
| Is this object a first-order influencer of the output? | Gradient detection | Fast ranking from a few backward passes |
| Is this object causally necessary for the behaviour? | Causal attribution | Gold standard; use after a cheaper method narrows the set |
| Which subgraph of edges is necessary and sufficient? | Circuit discovery | Recovers an end-to-end circuit at the edge level |
| What are the monosemantic feature units at this site? | Feature dictionary learning | Sparse, over-complete basis of interpretable atoms |
| Is a direction (in activations or weights) sufficient to control the behaviour? | Representation and parameter analysis | Tests directional sufficiency by adding the direction or doing task arithmetic |
| How did the network learn its features; can a kernel reproduce them? | Neural feature learning | Backprop-free analysis through the neural feature matrix and gradient outer product |
| How does the model use each input feature for this prediction? | SHAP | Game-theoretic input attribution, comparable across model types |
| What named concepts drive this vision model's predictions? | Multimodal concept labelling | Open-vocabulary labels via CLIP-style alignment |

If the question spans several granularities (tokens, residual stream, heads, neurons, SAE features, weights), use the submethod tables inside the family notes: granularity is the main axis along which submethods are organized.

### 3. The eleven families at a glance

| Family | Premise and signal | Cost | Main limitation |
|---|---|---|---|
| Vocabulary projection | The unembedding matrix can decode intermediate states: softmax(z · W_U); read the top tokens | Cheap; no training or labels | Assumes intermediate states share the output basis; weaker inside attention and MLP sub-layers and where the space rotates across layers |
| Magnitude analysis | Large weights or activations often matter more; weight norms, activation statistics, layer-to-layer distances | Cheapest; no backward pass | Heuristic only: high magnitude can be cancelled downstream; dormant components are missed if the data never trigger them |
| Representation and parameter analysis | Concepts are linear directions in activations (v_c) or weights (task vector = fine-tuned minus pre-trained weights); project to read, add to steer | Moderate; a few forward passes | Assumes linear encoding; edits spill into neighbouring features; directions do not transfer across models; large edits go off-distribution |
| Probing | Train a small (often linear) classifier to decode a labelled property from a frozen internal vector | Moderate; needs labels | Decodability is not causality; sensitive to labels, token positions and probe family |
| Feature dictionary learning | Rewrite activations as a sparse combination of many dictionary atoms (SAE, transcoder, crosscoder, ICA) | High to train, cheap to use | Dead, split or absorbed features; reconstruction error; dictionaries rarely transfer across sites or checkpoints |
| Gradient detection | Sensitivity of a target score to an object: gradient norm, gradient × input, integrated gradients | Moderate; few backward passes | Local first-order proxy; can be cancelled downstream; diverges from real interventions in non-linear regimes |
| Causal attribution | Intervene (patch from a counterfactual, ablate, or the first-order attribution-patching estimate) and measure the change | Expensive (exact) or cheap (attribution patching) | Cost grows with the number of objects; attribution patching is only first-order accurate |
| Circuit discovery | Find the minimal subgraph of head and MLP edges that reproduces the behaviour (ACDC, EAP-IG, transcoder replacement) | Moderate to expensive | Search over edges; results depend on task distribution, corrupted inputs and faithfulness metric |
| SHAP | Shapley values: each input feature's fair share of one prediction, f(x) = phi_0 + sum of phi_i | Model-dependent (exact for trees) | Exponential in general, so estimators; correlational; additive form hides interactions |
| Neural feature learning | The weight Gram matrix W^T W aligns with the expected gradient outer product (EGOP) | Moderate to high | An empirical ansatz, not universal; infinite-width predictions are approximate |
| Multimodal concept labelling | Name vision units by similarity to CLIP text embeddings of a concept set | Moderate; needs probing images | Inherits CLIP's blind spots; correlational; depends on image and concept sets |

Most families apply to text and multimodal models alike. Use the multimodal family only when the goal is vision-specific natural-language labels for internal units.

### 4. Cross-round family selection

When earlier rounds have already tested this behaviour and mechanism direction:

- **Skip settled families**: do not route again to a family already shown **confirmed** or **refuted** for this behaviour and direction; choose one that probes the still-open question.
- A family left **inconclusive** is not settled; it stays a candidate, optionally with a refined submethod.
- An **explicit choice by the student** overrides this. If it repeats a settled family, mention that once and then follow the student's decision.

### 5. Compose a screen-to-verify pipeline

Mechanism work rarely uses one family. The common pipeline:

1. **Screen** cheaply (magnitude analysis, vocabulary projection or gradient detection) to narrow the candidate layers, heads, neurons or features.
2. **Decode** (probing, vocabulary projection or multimodal labelling) to confirm the candidates carry the property.
3. **Verify** (causal attribution or representation and parameter analysis) to establish necessity or sufficiency by intervention.
4. **Recover** an end-to-end mechanism with circuit discovery if the claim is about how components interact.
5. **Re-base** with feature dictionary learning when polysemantic neurons (neurons that respond to many unrelated things) obscure the analysis, then repeat steps 2–4 in feature space.

Neural feature learning sits beside this pipeline as a theoretical lens on how the features came to exist; SHAP sits beside it for input-side attribution.

### 6. Practical rules that apply across families

**Look for an existing SAE first.** Check whether a sparse autoencoder (or transcoder, crosscoder) has been released for the target model and layer; SAE features are far more monosemantic than raw directions and give cleaner interventions. Do not train a dictionary from scratch unless the student asks. Commonly used public releases (verify before relying on them; if web search is available, check the current list, otherwise ask the student to look):

- GPT-2 Small: jbloom/GPT2-Small-OAI-v5-32k-resid-post-SAEs (Hugging Face); also the SAELens pretrained list
- Gemma 2 / 3: google/gemma-scope
- Llama 3.1 / 3.2: EleutherAI sparse-autoencoders collection
- Qwen3: Qwen/SAE-Res-Qwen3-1.7B-Base-W32K-L0_100
- Mistral 7B: lmxxf/mistral-7b-sae-layer16
- Pythia: nileshsarkar-ai/pythia-410m-saes-x32-l1-3e-4-fixed
- CLIP / ViT: Prisma-Multimodal
- ESM2-650M (protein): liambai/InterProt-ESM2-SAEs; Elana/InterPLM-esm2-650m
- Evo2-7B (DNA): Goodfire/Evo-2-Layer-26-Mixed

If none covers the model, use a feature found directly in the model's own activations; the same intervention procedure applies without the encode/decode step.

**Token position for steering and extraction.** Last token: default for prompt-based extraction (next-token signal concentrates there). Mean over response tokens: for a behaviour that spans the whole answer, pair a positive and negative response to the same input and average over response positions only, excluding the shared prefix. Head or MLP outputs: match pooling to the claim (last token for next-token effects, mean for sequence-level properties).

**Choosing the intervention layer.** Start at middle (about 40–60% of depth) to middle-late (about 60–80%) layers: representations are compositional there but not yet committed to the output, so additive edits redirect behaviour without breaking fluency. If that fails, treat the layer as a hyperparameter and narrow it with probing accuracy or gradient-based localization before full sweeps.

**Calibrating intervention strength.** The response is non-monotonic: too small does nothing, moderate peaks, too large breaks fluency and then the target effect collapses. Sweep geometrically (alpha = 1, 2, 4, 8, 16, 32 ...), logging a **target metric** (behaviour rate on held-out prompts) and a **capability metric** (perplexity or a benchmark score) at each step. Pick the **smallest** alpha that meets the target while the capability drop stays within a tolerance (for example under 5–10%), not the alpha where the target peaks. The same recipe applies to SAE feature scaling and patch fractions. Earlier layers need larger multipliers; later layers saturate sooner; re-sweep whenever the layer, position or method changes. Subtracting a direction follows the same sweep.

**Long responses.** For chain-of-thought, code or dialogue, every intervention must be re-run through generation, multiplying cost by the output length, and attribution patching often becomes infeasible. Reduce the metric to a single-position scalar first (for example the next-token logit after the prompt, or a fixed answer position).

### 7. Claim strength

Match the wording to the evidence:

| Evidence | Supports | Does not support |
|---|---|---|
| Magnitude, vocabulary projection, probing, CLIP labels, SHAP | "X is present / decodable / associated with" | "X causes" or "the model uses X" |
| Gradient scores, attribution patching | "X is a first-order influencer (local estimate)" | Exact effect size under real interventions |
| Activation patching or ablation | "X is necessary (ablation) or sufficient to restore (patching) on this prompt distribution" | That X is the whole mechanism, or holds on other distributions |
| Steering a direction or feature | "Adding this direction is sufficient to shift the behaviour, at this layer and strength" | That the model naturally uses exactly this direction |
| A faithful circuit on held-out data | "This subgraph jointly reproduces the behaviour under this metric" | Uniqueness of the circuit |

Always include a control: random directions or random components of the same size, shuffled-label probes, or the unpatched corrupted baseline. Never report numbers the student has not run; leave them as placeholders until the output is pasted back.

### 8. Run and interpret

- Write a complete Colab notebook plan with code cells adapted from [references/colab-sketches.md](references/colab-sketches.md) to the student's model and prompts. Library APIs change between versions: tell the student to paste any error back.
- If a code or analysis tool is available in this chat, use it for small calculations or toy checks; otherwise work step by step and let the student run the code.
- When results come back, check: was the control run, is the effect larger than the control, is the metric normalized (for example (patched - corrupted) / (clean - corrupted)), does it hold across several prompts, and what is the strongest claim the evidence allows.

## Output

For a plan:

```markdown
## Mechanism study plan
- Question / claim: ...
- Model: ... (open weights: yes/no; runs on: Colab CPU / free GPU / needs more)
- Behaviour metric: ... (computed at token position ...)
- Prompt set: N clean prompts; counterfactual / corrupted versions: ...
- Family -> submethod: ... -> ... (why this one; families already settled: ...)
- Objects examined: layers / heads / neurons / features / weights / input features
- Pipeline: screen (...) -> decode (...) -> verify (...) [-> recover / re-base]
- Controls: ...
- Hyperparameters: layer range ..., position ..., strength sweep ..., thresholds ...
- Expected evidence and the strongest claim it could support: ...
- What would refute the hypothesis: ...
- Cost estimate: forward/backward passes, time on Colab
## Code
[cells, each with a one-line purpose]
```

For results:

```markdown
## Result interpretation
| Object | Score / effect | Control | Normalized effect | Prompts it held on |
|---|---|---|---|---|
- Strongest supported claim: ...
- Not supported: ...
- Family outcome for this behaviour + direction: confirmed / refuted / inconclusive
- Next step: (e.g. verify the screened candidates with activation patching)
```

## Limits of the phone version

The original bundled about 30 submethod demos (library-specific scripts and API references for tools such as TransformerLens, SAELens, ROME, ACDC, EAP-IG, tuned lens, CAA, RepE, SHAP, FastSHAP, CLIP-Dissect and Zennit-CRP) meant to run on a local GPU. Here they are condensed into method notes and short original Colab sketches; nothing runs on the phone, and large models usually need more than free Colab. Library versions change, so code may need small fixes the student reports back. Cross-round memory files from the original workflow are replaced by asking the student which families were already tried.
