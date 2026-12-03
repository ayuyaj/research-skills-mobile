# Screening and Decoding Families

Family notes for vocabulary projection, magnitude analysis, probing and gradient detection. Read the whole family section before planning in that family, and the submethod notes before choosing hyperparameters or writing code. Paper titles are the canonical references for each submethod.

---

## 1. Vocabulary Projection

**Idea.** The unembedding matrix W_U, which turns the final hidden state into next-token logits, can be used as a universal decoder for **intermediate** states: p = softmax(z · W_U), usually after applying the model's final layer norm to z. Reading the top-ranked tokens shows what an internal object "says" in the model's own vocabulary.

**Signal.** Tokens promoted when an internal object is projected into vocabulary space.

**Cost.** Cheap: no training, no labels, one forward pass.

**Answers.** What content is already linearly decodable from this state by the final layer?

**Advantage.** Zero-shot and intuitive: unlike probing, no labelled dataset or extra classifier.

**Limitation.** Assumes intermediate states live in the same basis as the output vocabulary. This roughly holds for the residual stream (because each layer adds to it), less so inside sub-layers (attention, MLP) and in models whose representation space rotates across layers. Treat results as an approximation of what the final layer could read out.

**Typical role.** A screen (where does the answer first appear?) and a decoder (what does this head write?), before causal tests.

### Submethods (by object)

**1a. Residual stream state (logit lens, tuned lens).** Project the residual stream at each layer to trace how the prediction evolves through depth and find the layers where a concept emerges.
- *Logit lens*: apply the final layer norm and W_U directly to each layer's residual stream.
- *Tuned lens*: learn one small affine "translator" per layer, trained so its decoded distribution matches the final output (minimizing KL divergence); more reliable in early layers and in models where the plain logit lens is noisy. Pre-trained lenses exist for several open models (check the tuned-lens project).
- Report: per layer, the rank or probability of the target token and the top-k tokens; a layer-by-position heatmap is the usual plot.
- Pitfalls: early layers often decode to junk under the plain logit lens (basis mismatch, not absence of information); always compare against the final layer.
- Paper: *Eliciting Latent Predictions from Transformers with the Tuned Lens* (arXiv 2303.08112).

**1b. Attention head output.** Project an individual head's output (its contribution to the residual stream) to see what it transmits, for example a copied name or a next-token candidate. Instrumental in identifying functional heads (name movers, induction heads).
- Use the head's output after the output projection W_O (in TransformerLens: `result` per head, which needs `use_attn_result`, or `z` multiplied by W_O).
- Paper: *LogitLens4LLMs: Extending Logit Lens Analysis to Modern Large Language Models* (arXiv 2503.11667), which applies the lens layer by layer to models such as Llama-3.1-8B and Qwen-2.5-7B.

**1c. Neuron value weight (FFN as key-value memory).** View each MLP neuron as a key (its input weight row, matching input patterns) and a value (its output weight vector). Projecting the value vector through W_U shows which tokens that neuron promotes; neurons often boost semantically related clusters ("press", "news", "media").
- Steps: find a neuron's **trigger examples** (inputs where its key fires most); project its value vector to vocabulary; measure **key-value agreement**: how often the value's top tokens match the next tokens of its trigger examples. Agreement tends to be higher in upper layers.
- Pitfall: full trigger-example extraction over a large corpus is memory-heavy; sample.
- Paper: *Transformer Feed-Forward Layers Are Key-Value Memories* (arXiv 2012.14913).

---

## 2. Magnitude Analysis

**Idea.** Internal elements with larger values often exert more influence on the computation.

**Signal.** Static magnitudes (weight norms) or dynamic ones (activation statistics, layer-wise distances).

**Cost.** The cheapest family: no backward pass, no auxiliary training; scales to large models.

**Answers.** Which components are present and prominent? A first-pass filter before expensive methods.

**Limitation.** A heuristic only. High magnitude means presence, not causal necessity (a large feature may be cancelled by a later layer). It depends on the input data: if the data never elicit the behaviour, the relevant components stay dormant and are missed. Pair with causal attribution before any functional claim.

### Submethods

**2a. Static parameters (weights, no inference needed).** Compute per-weight or per-row norms to find outliers ("heavy hitters") that dominate inner products; such weights are often linked to knowledge storage or outlier features.
- Example study: concentrated **massive values** in the query and key projections of attention, in specific (low-frequency) dimensions under rotary position embeddings (RoPE). Identify them by thresholding norms at a high percentile (the reference demo used the 99th percentile), then **disrupt** them (set to the mean or zero) and compare tasks that need contextual knowledge (passkey retrieval, reading a passage) with tasks using stored (parametric) knowledge. The reported finding: disrupting massive values hurts contextual-knowledge tasks far more. Quantization methods that do not protect these values degrade contextual understanding.
- Paper: *Massive Values in Self-Attention Modules are the Key to Contextual Knowledge Understanding* (arXiv 2502.01563).

**2b. Dynamic components (activation statistics).** Rank units whose activity varies with input by their statistics over a dataset, to localize specialized capabilities.
- Example: **language-specific neurons**. For each MLP neuron, compute its activation probability (fraction of tokens where it is positive) in each language; normalize these into a distribution over languages and compute its entropy (language activation probability entropy). Low entropy means the neuron fires mostly for one language. Verify by **deactivating** the selected neurons (forcing activation to zero) and measuring perplexity per language: a specific language's perplexity should rise much more than others'. Controls: deactivate an equal number of random neurons.
- Paper: *Language-Specific Neurons: The Key to Multilingual Capabilities in Large Language Models* (arXiv 2402.16438).

**2c. Layer-wise representation (distances).** Measure distances between representations: across contrastive inputs (localizes layers where task-specific information diverges most) or across consecutive layers (layers with minimal updates point to redundant computation).
- Example: **TruthX** edits representations in a learned "truthful space": an autoencoder maps internal representations into semantic and truthful latent spaces, contrastive learning separates truthful from untruthful directions, and the edit is applied at inference to reduce hallucination. Layers where truthful and untruthful representations differ most are natural edit sites. Evaluated on TruthfulQA.
- Pitfall: distances depend on normalization; compare cosine and Euclidean, and normalize per layer since residual-stream norms grow with depth.
- Paper: *TruthX: Alleviating Hallucinations by Editing Large Language Models in Truthful Space* (arXiv 2402.17811).

---

## 3. Probing

**Idea.** Train an auxiliary predictor (often linear) to decode a labelled property y from an internal vector z, treating the language model as a frozen feature extractor.

**Signal.** Probe accuracy (or an information-theoretic surrogate) across candidate objects.

**Cost.** Moderate: needs a labelled dataset and probe training; the model stays frozen.

**Answers.** Is property y recoverable from this object by a restricted hypothesis class? Supports comparing layers, heads and MLPs under one protocol.

**Advantage.** A fixed probe family gives standardized layer-wise and head-wise comparisons; simple probes are light and interpretable, so broad sweeps are cheap.

**Limitation.** Decodability is not causality: high accuracy does not mean the model uses that object, or that it is necessary or sufficient. Results are sensitive to labels, token positions and probe family. Controls and follow-up causal tests are required for functional claims.

**Protocol rules (all submethods).**
- Fix the probe family (for example logistic regression with fixed regularization) across all objects compared.
- Split train and test by item, not by token, so the same sentence never appears in both.
- Report a **control**: the same probe on shuffled labels or a control task, and the majority-class baseline. Prefer probes whose accuracy is high on the real task and low on the control (selectivity).
- State the token position probed; results change a lot with position.

### Submethods (by object)

**3a. Residual stream states.** Probe x^l (and mid-layer residual states) layer by layer to track where context knowledge, knowledge conflicts or truthfulness signals become most decodable.
- Example: **hallucination / error detection**. Truthfulness information concentrates in the **exact answer tokens** of the model's own generated answer; probes trained there detect errors better than probes on the last token. Probes generalize poorly across task types, suggesting several task-specific "truthfulness" encodings. The model can encode the right answer internally yet still generate a wrong one.
- Paper: *LLMs Know More Than They Show: On the Intrinsic Representation of LLM Hallucinations* (arXiv 2410.02707).

**3b. Block outputs.** Probe an attention head output or an MLP output (optionally per token) with a matched probe family across layers and heads; compare decodability over (layer, head) to localize where a property is most linearly accessible, and contrast attention-based with MLP-based localization under one protocol.

**3c. SAE feature activation state.** Train classifiers on sparse SAE feature activations (all, or a selected subset), giving concept-aligned decoding axes that can be cross-checked against feature interpretations.
- **k-sparse probing**: allow the probe to use only the top k features; watch how accuracy grows with k. A big jump from k = 1 to k = 2 or more suggests **feature splitting** (one concept spread across several features).
- **Feature absorption**: a general feature (for example "starts with S") fails to fire on some tokens because a more specific feature (for example the token "snake") has absorbed it. Detect it by finding tokens where the main feature is silent but the probe direction is present, and confirm with **feature ablation** and attribution (integrated-gradient attribution patching) to see which features actually drive the output.
- Example task: first-letter spelling ("The word 'cat' starts with the letter").
- Paper: *A is for Absorption: Studying Feature Splitting and Absorption in Sparse Autoencoders* (arXiv 2409.14507).

---

## 4. Gradient Detection

**Idea.** Score internal objects by the sensitivity of a scalar target F(x) (for example the logit of the correct token) to the object: s_j(x) = phi(gradient of F with respect to o_j, o_j).

**Signal.** Gradient norm; gradient × input (gradient dotted with the activation); integrated gradients (average gradient along a straight path from a baseline to the input, multiplied by the input minus baseline).

**Cost.** Moderate: a few backward passes, much cheaper than one intervention per object.

**Answers.** Which objects are first-order influential on the target? Fast rankings to narrow candidates before a causal test.

**Advantage.** Works on inputs, activations and parameters with no extra training.

**Limitation.** A local, first-order proxy: salience can be cancelled downstream, and finite interventions can differ from first-order estimates in non-linear regimes. Validate top-ranked objects with causal attribution.

### Submethods (by object)

**4a. Inputs and layer-wise states.** Compute the gradient of F with respect to input embeddings x_i^0 or residual states x^l; token-level influence = gradient norm, gradient × input, or integrated gradients; aggregate over positions (and optionally layers) to rank which tokens or spans and which depth regions most shape the output. Related saliency signals support token pruning and inference-time steering.
- Example: **fast vs slow thinking**. Layer-wise gradient statistics (for example the nuclear norm of each layer's weight-gradient matrix) during fine-tuning on short direct answers versus detailed chain-of-thought answers: the detailed reasoning data gave smaller, more stable gradients across layers, while fast-thinking data gave larger gradients with bigger differences between layers.
- Paper: *What Happened in LLMs Layers when Trained for Fast vs. Slow Thinking: A Gradient Perspective* (arXiv 2410.23743).

**4b. Intermediate outputs.** Score internal units whose activations vary with input (head outputs, MLP outputs, neurons).
- Example: **relevance patching (RelP)**, which replaces the plain gradient in attribution patching with propagation coefficients from Layer-wise Relevance Propagation (LRP), giving estimates that track true activation patching more faithfully, at similar cost. Common benchmark: indirect object identification (IOI), e.g. "When Mary and John went to the store, John gave a drink to" should be completed with " Mary".
- Paper: *RelP: Faithful and Efficient Circuit Discovery via Relevance Patching* (arXiv 2508.21258).

**4c. Parameters.** Because F is differentiable in the weights, score blocks (attention projections W_Q, W_K, W_V, W_O per head; MLP in/out matrices) by gradient norms, or individual weights and structured blocks by a first-order importance such as |gradient × weight|.
- Example: **linguistic regions**. A small core region of parameters (around 1%) supports many languages; perturbing it causes broad language collapse, while separate monolingual regions affect single languages; freezing the core region during further pre-training reduces forgetting.
- Paper: *Unveiling Linguistic Regions in Large Language Models* (arXiv 2402.14700).

**Practical notes.** Put the model in evaluation mode; detach and re-enable gradients on the tensor of interest; for integrated gradients use 20–50 steps and check the completeness property (attributions sum to F(x) minus F(baseline)); state the baseline (zero embedding, padding token or a neutral prompt).
