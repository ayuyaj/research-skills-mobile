# Intervention Families

Family notes for causal attribution, circuit discovery, and representation and parameter analysis. Read the whole family section before planning in that family, and the submethod notes before choosing hyperparameters or writing code.

Shared vocabulary:

- **Clean run**: the model on the original prompt. **Corrupted (counterfactual) run**: the same prompt with the key information changed or noised, so the behaviour disappears or flips.
- **Metric**: one scalar per prompt, usually the **logit difference** between the correct and an incorrect answer token at the answer position, or the probability of the correct token.
- **Normalized effect** = (patched metric - corrupted metric) / (clean metric - corrupted metric). About 1 means the intervention fully restores the behaviour; about 0 means no effect.

---

## 1. Causal Attribution

**Idea.** Intervene on an object and measure the change in behaviour.

**Signal.** Effect of **patching** (replace an activation with one from a counterfactual run), **ablation** (zero out or remove), or **attribution patching** (a first-order approximation of patching).

**Cost.** Expensive for exact patching and ablation (one forward pass per object per prompt); cheap for attribution patching.

**Answers.** Is this object causally necessary or sufficient for the behaviour? The gold standard, but expensive enough that exact variants should usually follow a cheaper screen.

**Advantage.** Definitive evidence of functional responsibility: separates components that drive a behaviour from ones that are merely active or correlated.

**Limitation.** Cost grows linearly with the number of objects analyzed, so dense sweeps over large models are prohibitive; this is why gradient detection or magnitude analysis is usually run first. Attribution patching cuts the cost to a few backward passes but is only first-order accurate.

**Practical rule.** For long-response tasks (chain-of-thought, code, dialogue) every intervention must be re-run through generation, multiplying the cost by the output length T, and attribution patching often becomes infeasible because it must back-propagate through all T steps. Reduce the metric to a single-position scalar first (the next-token logit after the prompt, or a fixed-template answer position).

**Reporting.** Per object: clean, corrupted and patched metric, normalized effect, number of prompts, spread across prompts. Include a random-object control.

### Submethods

**1a. Patching (activation patching, causal tracing).** Replace an object computed on one input with the same object from another input, to isolate information pathways; patching systematically across layers and positions localizes where task information (for example a fact) enters or is transformed.
- **Denoising** (patch clean into corrupted; tests sufficiency to restore) vs **noising** (patch corrupted into clean; tests necessity). State which.
- **Causal tracing** (factual recall): corrupt the subject tokens' embeddings with Gaussian noise (the original work used a standard deviation of 3 times the empirical standard deviation of embeddings), then restore each clean hidden state (layer, token) one at a time and measure how much the probability of the correct object recovers. Also trace MLP outputs and attention outputs separately (restoring a window of about 10 layers). The reported finding: middle-layer MLPs at the **last subject token** are decisive for recalling facts in GPT models.
- **ROME (rank-one model editing)**: uses that localization to insert a new fact by a rank-one update to one MLP weight matrix. Evaluate **efficacy** (the new fact is produced), **generalization** (paraphrased prompts) and **specificity** (unrelated neighbouring facts unchanged). Editing needs a GPU and model-specific statistics.
- Pitfalls: corrupted prompts must have the same token length as clean ones; noise corruption can push activations off-distribution (prefer meaningful counterfactuals when possible); average over many prompts.
- Paper: *Locating and Editing Factual Associations in GPT* (arXiv 2202.05262).

**1b. Ablation.** Zero out or remove an object and measure the performance drop to test causal necessity.
- Variants: **zero ablation** (set to 0; can go off-distribution), **mean ablation** (replace with the mean over a reference dataset; usually preferred), **resample ablation** (replace with the value from another random input).
- **Attention knockout**: block attention edges from one set of positions to another (for example from the last position to the subject tokens) in a window of layers, and measure the drop in the correct prediction's probability. The reported factual-recall picture: (1) early MLPs enrich the subject representation with attributes, (2) relation information propagates to the last position, (3) upper-layer attention heads extract the attribute from the subject.
- Also used: **sublayer knockout** (removing MLP or attention updates) and projecting hidden states to the vocabulary to see which attributes the subject representation carries.
- Paper: *Dissecting Recall of Factual Associations in Auto-Regressive Language Models* (arXiv 2304.14767).

**1c. Attribution patching.** Instead of swapping x for x' and re-running, estimate the change with one backward pass: delta F is approximately gradient(F at x) · (x' - x). Each score still predicts the effect of intervening on that component, but the cost drops from one forward pass per object to a few backward passes, enabling sweeps over heads, MLPs and individual edges.
- **Edge attribution patching (EAP)**: score every edge (upstream component to downstream input) by (activation difference of the upstream node) · (gradient at the downstream input); keep edges with the largest absolute scores to form a circuit. The reference demo pruned edges below a threshold (0.1) and raised it by 10% per pass.
- Pitfalls: first-order estimates fail where the effect is non-linear (often in attention patterns and early layers); verify top-scoring objects with exact patching. Use the absolute value of scores when ranking, since effects can be negative.
- Paper: *Attribution Patching Outperforms Automated Circuit Discovery* (arXiv 2310.10348).

---

## 2. Circuit Discovery

**Idea.** A transformer's computation forms a graph of attention-head and MLP nodes connected by edges; the minimal subgraph that reproduces a target behaviour is its **circuit**.

**Signal.** Edge-level effect under iterative pruning (ACDC), gradient attribution (EAP-IG), or sparse-feature replacement (transcoder-based attribution graphs).

**Cost.** Moderate to expensive. EAP-IG needs a few forward and backward passes; ACDC scales with the number of edges; feature-based replacement adds the cost of transcoders.

**Answers.** Which subgraph is jointly necessary and sufficient for the behaviour? Goes beyond per-component scores to an end-to-end mechanism (for example factual recall or indirect object identification).

**Advantage.** Says not only which components matter but how they communicate; the subgraph can be tested for **faithfulness** on held-out prompts, supporting cross-model comparison and mechanism-level claims.

**Limitation.** The search space is all edges, so much more expensive than per-object scoring; gradient shortcuts trade exactness for speed and can miss non-linear edges; different task distributions, corrupted inputs and faithfulness metrics can give different "circuits" for the same behaviour. Report all three choices.

**Faithfulness.** Run the model with every edge outside the circuit patched to its corrupted value, and compute the normalized metric (circuit - corrupted) / (clean - corrupted) on held-out prompts. Judge circuits by faithfulness, not by overlap with a previously published circuit.

### Submethods

**2a. Intervention-based edge search (ACDC, automatic circuit discovery).** Start from the full graph; walk edges in reverse topological order (from the output backwards); for each edge, patch its contribution with the corrupted-run activation; if the task metric (often KL divergence to the clean output) worsens by less than a threshold tau, remove the edge permanently. Repeat to convergence.
- tau trades size against faithfulness: sweep it and plot faithfulness against the number of edges.
- Causal and intervention-grounded, but needs many forward passes per edge; practical mainly for small models (GPT-2 small scale).
- Paper: *Towards Automated Circuit Discovery for Mechanistic Interpretability* (arXiv 2304.14997).

**2b. Attribution-based edge scoring (EAP-IG).** Approximate the effect of patching every edge with a gradient estimate, integrated along the path from clean to corrupted activations (integrated gradients, about 5–20 steps) to capture non-linear contributions. One score per edge in a few passes; build the circuit by keeping the top-n edges (or thresholding) and then **evaluate faithfulness** by actually patching.
- Reported: circuits found this way are more faithful than plain EAP circuits at the same size and rival exact search.
- Paper: *Have Faith in Faithfulness: Going Beyond Circuit Overlap When Finding Model Mechanisms* (arXiv 2403.17806).

**2c. Feature-based replacement models.** Replace dense MLPs with sparse-feature decoders (transcoders) so the circuit lives in interpretable feature space; attribution graphs then show which features feed which. An open-source implementation is circuit-tracer (github.com/safety-research/circuit-tracer). See the transcoder notes in [feature-methods.md](feature-methods.md). Track the transcoders' reconstruction error as an explicit "error node".

---

## 3. Representation and Parameter Analysis

**Idea.** Many concepts are encoded as **linear directions**: in activation space (a vector v_c the size of the residual stream) or in parameter space (a task vector tau = theta_fine-tuned - theta_pre-trained). A found direction can be read out (project onto it) or written in (add it). The write-in form is also a **causal intervention** that steers behaviour on demand.

**Signal.** Dot products of states with concept directions; arithmetic on task vectors.

**Cost.** Moderate: building a vector takes one or a few forward passes; evaluation and intervention are linear algebra.

**Answers.** Is a candidate direction **causally sufficient** (not just correlated) to drive the behaviour? Promotes a probe direction to a control handle and measures how much of the behaviour it accounts for. In parameter space, enables training-free model editing.

**Advantage.** One handle serves monitoring, classification, steering, editing and capability composition, with no fine-tuning; directions compose (subtract to contrast concepts, add or negate task vectors).

**Limitation.** Assumes linear encoding: non-linear, distributed or entangled concepts are missed, and additive edits spill into neighbouring features. Directions are basis- and checkpoint-specific and rarely transfer across models. Large edit strengths push the model off-distribution.

**Which submethod (what gets manipulated).**
- *Parameter-space task vectors* edit the **weights** once, before inference.
- The other three act on **activations** during inference:
  - *Steering features* amplify or shrink the model's own existing internal feature for the behaviour.
  - *Steering vectors* leave internal features untouched and add an externally built direction (a contrastive mean difference) to the residual stream.
  - *Representation engineering* is the read-and-write superset: extract concept directions to both monitor (project) and steer (add).

**Default.** If the student has not chosen, recommend **steering features** first: simplest to set up and run. Before implementing, check for a released SAE for the target model and layer (list in the main skill file); if none exists, use a feature found in the model's own activations, scaled in place with no encode/decode step.

**Evaluation for all steering.** Sweep strength geometrically; report a target metric and a capability metric (perplexity or a benchmark) at each strength; pick the smallest strength meeting the target within the capability tolerance; compare with a random direction of the same norm; test on held-out prompts not used to build the vector.

### Submethods

**3a. Representation engineering (RepE).** Extract concept directions from hidden states using contrastive stimuli (pairs of prompts that differ in the concept, for example honest vs dishonest instructions).
- *RepReading*: collect hidden-state differences across pairs, take the first principal component (PCA) per layer as the concept direction (linear artificial tomography), and project new states onto it to detect truthfulness, emotion, fairness, harmlessness, memorization or power-seeking.
- *RepControl*: add the direction (times a coefficient) to hidden states during generation to steer toward or away from the concept.
- Tips: match the chat template tags to the model (for example `[INST]` and `[/INST]` for Llama-2-chat); use middle-to-late layers; the sign of a PCA direction is arbitrary, so check it against labelled examples and flip if needed; start control coefficients small (about plus or minus 10–20 in the reference setup) and tune; use paired positive and negative examples.
- Paper: *Representation Engineering: A Top-Down Approach to AI Transparency* (arXiv 2310.01405).

**3b. Steering vectors (contrastive activation addition, CAA).** Build the vector as the mean difference of residual-stream activations between examples of the desired and undesired behaviour, then add it (times a multiplier) at one layer during generation.
- Reference recipe: multiple-choice questions with answer letters, where one letter matches the behaviour and the other does not; take activations at the **answer-letter position**; average the difference over many pairs; add the vector at all positions after the prompt. Studied behaviours include sycophancy, hallucination, refusal, corrigibility, myopic reward, survival instinct and AI coordination on Llama 2 chat models.
- Layer: sweep middle layers (the reference demo examined layers 10, 13, 15, 20 and 25 of a 32-layer model); multipliers both positive and negative (small values such as -1 and +1 first, widened with the geometric sweep if there is no effect).
- Analysis: cosine similarity between vectors for different behaviours and layers; projection of held-out activations onto the vector (does it separate the classes?).
- Paper: *Steering Llama 2 via Contrastive Activation Addition* (arXiv 2312.06681).

**3c. Steering features.** Locate the internal feature for the behaviour, score it by how strongly it drives the **output**, and amplify or shrink its activation during generation.
- **Input vs output features**: an input feature fires when the concept appears in the input; an output feature, when amplified, makes the model produce the concept. Compute both scores; drop features with low **output score**; prefer high output score with moderate input score. The reported gain from this selection was 2–3 times better steering.
- **Default intervention: encode, clamp, decode.** Unless the student explicitly asks for additive injection: (1) encode the residual stream into SAE feature space, (2) set or scale the target feature's activation, (3) decode and write the reconstruction back (optionally adding back the SAE's reconstruction error so only the target feature changes). Additive injection (hidden += factor × feature direction) only on request.
- Strength: test factors across a wide range (about 0.2 to 20), starting low.
- Feature descriptions and activation examples for many public SAEs can be browsed on Neuronpedia.
- Paper: *SAEs Are Good for Steering -- If You Select the Right Features* (arXiv 2505.20063).

**3d. Parameter-space task vectors.** tau = theta_fine-tuned - theta_pre-trained, computed per weight tensor.
- **Negation** (theta_pre - lambda × tau): remove a capability or behaviour (for example reduce toxic generation) while keeping others.
- **Addition** (theta_pre + lambda × sum of tau_i): one multi-task model from several fine-tunes.
- **Analogy** (tau_C + (tau_B - tau_A)): transfer to a task without its data.
- Choose lambda on a validation set (for example a grid from 0 to 1); always report a **control task** accuracy to show unrelated abilities are kept.
- Requires checkpoints that share the same pre-trained starting point and architecture; the reference work used CLIP ViT-B/32, ViT-B/16 and ViT-L/14 fine-tuned on eight image tasks.
- Paper: *Editing Models with Task Arithmetic* (arXiv 2212.04089).
