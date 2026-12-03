# Feature Families

Family notes for feature dictionary learning and multimodal concept labelling. Read the whole family section before planning in that family, and the submethod notes before choosing hyperparameters or writing code.

---

## 1. Feature Dictionary Learning

**Idea.** Re-express dense activations a as a sparse combination of atoms from an over-complete dictionary: a ≈ D · f(a), with only a few non-zero entries in f(a) out of m dictionary atoms (m much larger than the activation width d). Each atom should be an interpretable, ideally **monosemantic** (single-meaning) feature.

**Signal.** Per-token, per-feature firings of a trained sparse encoder.

**Cost.** High up front (training a dictionary is expensive); cheap to use once trained (one linear pass plus a non-linearity).

**Answers.** What are the monosemantic units at this site, and how do they interact across sites? Underpins feature dashboards, attribution-graph circuits and SAE-based steering.

**Advantages.**
- More monosemantic than individual neurons (though not perfectly), so far better for interpretation, attribution and steering.
- Cheap inference: intervening on a feature means scaling or zeroing its value before reconstruction.
- Composes with downstream tools at large-model scale.

**Limitations.**
- **Reconstruction fidelity**: the reconstruction error is an implicit "error node" whose contribution must be tracked in any full-circuit claim.
- **Dictionary quality**: dead features (never fire), ultra-rare features, **feature splitting** (one concept spread over several atoms) and **feature absorption** (a general concept swallowed by a more specific atom on some tokens).
- **Site and checkpoint specificity**: a dictionary trained on one layer or model rarely transfers; training and storing one per site is costly.

**Practical rule.** Always search for an existing pre-trained SAE, transcoder or crosscoder for the target model first (Hugging Face, the SAELens pretrained list, Neuronpedia, the model's own release). Do **not** train one from scratch unless the student explicitly asks.

**Quality metrics to report** for any dictionary used: L0 (average number of active features per token), fraction of variance explained or reconstruction MSE, **loss recovered** (next-token loss with the reconstruction spliced in, compared with the clean model and with zero ablation), and the fraction of dead features.

### Submethods (increasing scope: one site, site-to-site, across layers or models)

**1a. Sparse autoencoders (SAE).** Train on activations from one site. Encoder: f(a) = act(W_e a + b_e), where act is ReLU with an L1 sparsity penalty, top-k, or JumpReLU depending on the variant; decoder: a_hat = W_d f(a) + b_d, whose columns are the dictionary atoms. The per-token values of f(a) are the feature firings.
- Tooling: SAELens loads many pre-trained SAEs (GPT-2 small, Gemma Scope and others) and plugs them into TransformerLens models; feature dashboards can be browsed on Neuronpedia. SAELens provides Colab tutorials (loading and analysing pre-trained SAEs, logit lens with features, training an SAE).
- Pitfalls: check the hook point the SAE was trained on (for example `blocks.8.hook_resid_pre`) and use exactly that; check whether inputs must be normalized; API names change across library versions.
- Paper: *Gemma Scope: Open Sparse Autoencoders Everywhere All At Once on Gemma 2* (arXiv 2408.05147).

**1b. Transcoders.** The encoder reads one site (typically the MLP input) and the decoder predicts another (the MLP output): a_out_hat = W_d f(a_in) + b_d. Each feature has an explicit input-to-output mapping, so transcoders act as a sparse, interpretable **replacement for the MLP** and slot into circuit discovery (attribution graphs, circuit-tracer).
- Practice: weights are per layer (load each layer's transcoder separately); swap MLPs for transcoders inside a context manager so the model is restored afterwards; circuit analysis is iterative (find the top features for the output, then recursively their upstream inputs); layer-0 MLP features are often important. Public GPT-2 small transcoders: pchlenski/gpt2-transcoders on Hugging Face.
- Paper: *Transcoders Find Interpretable LLM Feature Circuits* (arXiv 2406.11944).

**1c. Crosscoders.** One shared dictionary reconstructs activations from several layers of one model, or from paired checkpoints (for example a base model and its chat-tuned version). The shared basis shows which features are common and which are specific to one layer or model, which helps find concepts introduced by fine-tuning (**model diffing**).
- Caution: crosscoders trained with an L1 penalty can produce artefacts that make features look specific to the fine-tuned model when they are not. The reference work proposed a **latent scaling** check to measure how much each latent is really present in each model, and found BatchTopK training reduces these artefacts.
- Tools: the dictionary_learning / crosscoder_learning libraries (built on nnsight); a pre-trained Gemma-2-2B crosscoder exists on Hugging Face.
- Paper: *Robustly Identifying Concepts Introduced During Chat Fine-Tuning Using Crosscoders* (arXiv 2504.02922).

**1d. ICA lens (training-free baseline).** Run independent component analysis (FastICA) directly on cached activations at a hook point: f(a) = W_ICA a, with W_ICA fitted to make components maximally non-Gaussian and independent. The premise: interpretable directions are often token-selective and therefore less Gaussian than random directions. Reported to match public SAEs on sparse probing and to beat them on targeted perturbation under a constrained budget, with no gradient training.

| Situation | ICA lens | SAE / transcoder / crosscoder |
|---|---|---|
| First inventory of a new site or model | preferred | overkill |
| Budget-constrained perturbation study | preferred | weaker at matched budget |
| Independent baseline to score a learned dictionary | preferred | the object under test |
| Need more directions than activation dimensions | not possible (at most d components) | preferred |
| Explicit input-to-output mapping for circuit replacement | not possible | transcoder |
| Shared basis across sites or checkpoints | not possible | crosscoder |

Rule: start with the ICA lens; escalate to a learned dictionary only when its resolution, over-completeness or circuit-replacement ability is demonstrably insufficient.

Best practices: pick the site before the method (residual stream, MLP output, head output, after layer norm) and capture exactly that hook; start from released artefacts where they exist; rank hundreds of components by non-Gaussianity before inspecting them; score ICA and any SAE on the same protocol (targeted perturbation, sparse probe, overlap) before claiming one is more interpretable; **never claim a circuit-level mechanism from ICA alone**: promote a candidate with a targeted perturbation, or switch to a transcoder.
- Paper: *ICA Lens: Interpreting Language Models Without Training Another Dictionary* (arXiv 2606.11722); hosted explorer on Hugging Face Spaces (EEEAILab/ICAExplorer).

---

## 2. Multimodal Concept Labelling

**Idea.** Link an internal vision unit (neuron, channel or feature) to a **natural-language concept** through similarity to text embeddings from an aligned vision-language model such as CLIP.

**Signal.** Similarity between a unit's activation summary and the text embeddings of an open-vocabulary concept set.

**Cost.** Moderate: a probing image set and forward passes through the alignment model; the analyzed network is not fine-tuned.

**Answers.** Which named concepts drive a vision (or vision-language) model's predictions, and how do they compose?

**Advantage.** No crowdsourced labels: any text the alignment model understands is a candidate label; the labelled units compose with attribution and steering (mask, swap or steer a labelled unit and watch the prediction).

**Limitation.** Inherits the alignment model's blind spots (fine-grained categories, new domains, low-resource languages, abstract qualifiers give noisy or empty rankings). Labels depend on the probing images and concept set, so always report both. A high similarity is correlational; causal follow-up is still needed.

**Practical rule.** The other families already apply to multimodal models for layers, heads, neurons and features. Use this family only for **vision-specific, concept-level natural-language labels** of internal units.

### Submethods

**2a. Concept-set neuron description (CLIP-Dissect).** Training-free labelling of neurons in any vision network (CNN or vision transformer): record each neuron's activations over a probing image set; embed the images and the candidate concepts with CLIP; pick the concept whose text embedding best matches the pattern of high-activating images (the method uses a similarity function that emphasizes the top-activating images).
- Choices to report: probing set (for example Broden or the ImageNet validation set), concept set (for example the 3k, 10k or 20k most common English words, or a custom list), layers dissected (for example layer1 to layer4 and fc of ResNet-50).
- Evaluate against baselines such as NetDissect or MILAN, and check whether final-layer neuron labels predict the class they belong to.
- Paper: *CLIP-Dissect: Automatic Description of Neuron Representations in Deep Vision Networks* (arXiv 2204.10965).

**2b. Concept relevance propagation (Zennit-CRP).** Combines layer-wise relevance propagation (LRP, which redistributes the prediction score backwards through the network) with **concept-conditional masks**, giving a heatmap for one chosen latent concept (a channel, neuron or SAE feature) instead of one heatmap per class. Also supports relevance-maximization reference images and **attribution graphs** linking input regions to low-level, mid-level concepts and the output.
- Practice: merge BatchNorm layers into neighbouring layers (a "canonizer") before attribution for numerical stability; use an LRP composite rule set suited to the architecture (for example epsilon-plus-flat for CNNs); record activations and relevances at the layers of interest; prefer **relevance maximization** over activation maximization when picking reference images (it selects images where the concept is actually used for the decision, which is more faithful); precompute reference images once and query many times; layer names follow the framework's module names.
- Paper: *From Attribution Maps to Human-Understandable Explanations through Concept Relevance Propagation* (arXiv 2206.03208; Nature Machine Intelligence, 2023).

### Composing the two: "component to concept vector"

When the goal is to give each model component a vector in a foundation model's semantic space, use **both** submethods together; treating them as alternatives is a common routing mistake.

1. Run probing images through the vision model; record per-component activations.
2. For each component, take its top-K activating images.
3. **(CRP)** For each component and image, compute the concept-conditional heatmap and crop the image to the high-relevance region, removing background the foundation encoder would otherwise embed.
4. **(CLIP-Dissect style)** Embed each cropped image with the multimodal model (CLIP, SigLIP or DINOv2), average into a per-component vector v_c, and rank concepts (text queries or a vocabulary) by cosine similarity.

Step 4 alone is the faster baseline but gives noisier vectors, especially on natural images with large backgrounds. Choose both whenever the task asks to build per-neuron or per-channel concept vectors, embed top activating images into CLIP, SigLIP or DINOv2, represent components in foundation-model space, reproduce SemanticLens-style pipelines, rank channels against text queries by cosine, or label components by averaging top-K image embeddings.

- **CLIP-Dissect alone**: pure neuron labelling without cropping (very large concept scans, quick first passes).
- **Zennit-CRP alone**: explaining a single prediction (concept-conditional heatmaps, attribution graphs) with no plan to embed reference images.
