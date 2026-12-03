# Input Attribution and Theory Families

Family notes for SHAP and neural feature learning. Read the whole family section before planning in that family, and the submethod notes before choosing hyperparameters or writing code.

---

## 1. SHAP (Shapley additive explanations)

**Idea.** Treat a prediction as a cooperative game among input features and give each feature its **Shapley value**: its average marginal contribution over all orders in which features could be added. This is the unique attribution satisfying local accuracy, missingness and consistency.

**Signal.** Per-feature contributions phi_i to one prediction, with f(x) = phi_0 + sum of phi_i, where phi_0 is the base value (the average model output over the background data).

**Cost.** Depends on the model: exact and polynomial-time for tree ensembles (TreeSHAP); sampling-based for arbitrary models (KernelSHAP); a learned neural explainer for real-time use (FastSHAP).

**Answers.** How does the model use each **input** feature for this prediction, on a scale comparable across model families? The standard input-level importance tool and the reference other attribution methods are compared with.

**Advantages.** Unifies LIME, DeepLIFT, layer-wise relevance propagation and classic Shapley methods in one axiomatic framework; local (one prediction) yet averaging absolute values over a dataset gives a global importance ranking with the same foundation; exact and fast for XGBoost, LightGBM, CatBoost and scikit-learn trees.

**Limitations.** Exact values are exponential in the number of features for arbitrary models, so estimators are used, whose accuracy depends on the number of samples and on how "missing" features are simulated (marginal or conditional expectation). Values are **correlational**: they describe how the model uses features, not whether those features cause the outcome in the world. The additive form hides strong interactions (use interaction values to surface them).

**Checks to report.** Additivity (base value + sum of SHAP values = model output for each row); which output scale is explained (log-odds, probability or raw); background data used; for correlated features, a warning that credit may be split arbitrarily between them.

### Submethods

**1a. Foundational and estimator-based SHAP (the shap library).**
- Choosing an explainer: start with the automatic `shap.Explainer(model)`; for tree models prefer the tree explainer (exact, fast); for neural networks the deep explainer (fast) or gradient explainer (also explains intermediate layers); for any black-box function the kernel explainer (slow: limit the number of samples).
- Background data: trees, a training-set summary (for example k-means with 100 centres) or the training set; kernel explainer, a representative sample of about 100 rows; deep explainer, 100–200 random training rows.
- Plots: waterfall (one prediction), beeswarm (global distribution), bar (mean absolute value), scatter or dependence (one feature's effect against its value, coloured by an interacting feature), force plot, text plots for NLP.
- Multi-class models return one set of values per class; select the class before plotting.
- Interaction values (trees): the diagonal is the main effect, off-diagonal pairs are interactions split equally between the two features.
- Uses include debugging, auditing which features drive decisions, and fairness checks.
- Paper: *Consistent Individualized Feature Attribution for Tree Ensembles* (arXiv 1802.03888).

**1b. Amortized SHAP (FastSHAP).** Train an explainer network with a KernelSHAP-inspired objective so one forward pass returns Shapley value estimates for any input; useful for real-time or very large-scale explanation (interactive tools, streaming, images with superpixels).
- Surrogate: train a surrogate model that accepts (input, mask) pairs and imitates the original model when features are missing (or train the original model to accept masks: fewer models, but requires retraining).
- Imputers: marginal imputation (sample held-out features from the training distribution; more faithful for tabular data), baseline imputation (a fixed value such as the mean or zero; faster, less principled), constant-pixel baseline for images.
- Normalization: use additive normalization (enforces that values sum to output minus base value) unless there is a specific reason not to.
- Coalition samples per example during training: about 8–16 for tabular data, 4–8 for images; average 64–128 coalitions for a stable validation loss.
- For images, the explainer outputs a map the same spatial size as the (superpixel) input, for example a U-Net.
- Pass a link function (softmax) to explain probabilities instead of logits.
- Validate on a handful of examples against KernelSHAP with many samples.
- Paper: *FastSHAP: Real-Time Shapley Value Estimation* (arXiv 2107.07436).

---

## 2. Neural Feature Learning

**Idea.** Feature learning can be analysed without back-propagating through the network, using the **neural feature matrix** (NFM) W^T W of a layer's weights and its empirical fingerprint, the **expected (average) gradient outer product** (EGOP or AGOP): the average over data of grad f(x) times its transpose, taken with respect to the layer's input. Their alignment, the **deep neural feature ansatz**, predicts which input directions a trained network has learned to use.

**Signal.** Top eigenvectors of the NFM or EGOP; iterative kernel-EGOP fixed points (recursive feature machines); width-limit dynamics (NTK, NNGP, muP).

**Cost.** Moderate to high: the EGOP needs per-sample gradients, and the matrix grows with the square of the input dimension; infinite-width experiments depend on the chosen parameterization.

**Answers.** How did the network learn its features, and can the same features be recovered without gradient descent? Connects kernel methods, infinite-width theory and observed feature learning in finite networks.

**Advantage.** A kernel-shaped view of feature learning that transfers across layers and widths, gives features more interpretable than raw weights, needs only cheap input gradients (enabling backprop-free algorithms), and makes clean predictions in infinite-width limits.

**Limitation.** The NFM-EGOP alignment is an empirical ansatz verified on standard architectures, not a universal law. Infinite-width limits approximate finite networks only when initialization scales and learning rates match the chosen parameterization. Results are dataset- and layer-specific, and EGOP estimation is expensive for high-resolution inputs.

**Glossary.** NTK (neural tangent kernel): the kernel describing training of very wide networks in the "lazy" regime, where features barely change. NNGP: the Gaussian-process kernel of an infinitely wide network at initialization. muP (maximal update parameterization): a scaling of initialization and learning rates under which infinitely wide networks still learn features.

### Submethods (diagnostic, algorithm, theoretical limit, convolutional extension)

**2a. Eigenvector feature direction (deep neural feature ansatz, DNFA).** For each fully connected layer, the top eigenvectors of W^T W converge during training to the top eigenvectors of the EGOP measured at that layer's input, so the directions a network uses can be read from its weights.
- Verification recipe: train a fully connected network (for example on MNIST, Fashion-MNIST, SVHN or CIFAR); save both the trained weights and the initial weights; per layer, compute the NFM and the EGOP on a data subset (500–1,000 samples to keep memory manageable); report their correlation (and the overlap of top eigenvectors) after training versus at initialization; visualize top eigenvectors (for images, reshape to the image grid).
- Use identical configurations when training and verifying; set random seeds; per-sample Jacobians are available through `torch.func` in current PyTorch (older code used the separate functorch package).
- Paper: *Mechanism of Feature Learning in Deep Fully Connected Networks and Kernel Machines that Recursively Learn Features* (arXiv 2212.13881; published in Science).

**2b. Gradient outer product as an algorithm (recursive feature machines, RFM).** Turn the EGOP into a learning method: use a kernel with a learned Mahalanobis metric M (start M = identity); fit kernel ridge regression; set M to the EGOP of the fitted predictor; repeat. The fixed point reproduces neural-network-like feature learning without back-propagation through weights.
- Practice (reference package `rfm`, class LaplaceRFM): choose the kernel bandwidth; start with about 5 iterations and increase if underfitting; use the diagonal approximation for large problems; set classification or regression mode correctly; mind GPU memory (the kernel matrix is n by n).
- Typical tests: low-rank polynomial targets (does M recover the relevant subspace?) and image classification (SVHN).
- Paper: same as 2a (the RFM algorithm is introduced there).

**2c. Kernel / NTK feature regime (Tensor Programs IV).** In the infinite-width limit the parameterization decides the regime: Gaussian-process inference at initialization (NNGP), lazy kernel regression with frozen features (NTK), or genuine feature learning (muP). Standard and NTK parameterizations do not learn features in this limit; muP does, and gives the recipe for initialization scales and learning rates so finite networks learn features rather than collapse to a fixed kernel.
- Reference experiments: Word2Vec embeddings and MAML few-shot learning on Omniglot, comparing finite networks with GP, NTK and muP infinite-width limits; the feature-learning limit outperforms the kernel limits on these feature-dependent tasks.
- Paper: *Feature Learning in Infinite-Width Neural Networks* (arXiv 2011.14522).

**2d. Network as filter (convolutional neural feature ansatz, ConvRFM).** Extend the ansatz to convolutions: compute input gradients per image **patch** and aggregate them into a patch-level EGOP; the filter covariance of each convolutional layer aligns with it. Deep ConvRFM builds convolutional kernels from EGOP iterations alone and recovers edge-detector-like and VGG-like filters, making the familiar edge, texture, object-part hierarchy a consequence of the NFM-EGOP correspondence.
- Practice: verify on pretrained VGG layers (correlation between filter covariance and patch EGOP); visualize top eigenvectors as image patches; start on toy or CIFAR data before ImageNet.
- Paper: *Mechanism of Feature Learning in Convolutional Neural Networks* (arXiv 2309.00570).
