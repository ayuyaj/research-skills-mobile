# Explainers, background data and maskers

Written for SHAP 0.52 (the version the original was checked against). Older versions behave mostly the same; differences are noted in [colab_code.md](colab_code.md). Always use the call form `explanation = explainer(X)`, which keeps values, baselines, data, feature names and output names together in a `shap.Explanation`.

## Selection checklist

Before choosing an explainer, answer:

1. What exact function or model output is being explained?
2. Is the model supported by a specialized explainer (trees, linear, deep)?
3. What does "missing" (hidden) mean for each input feature?
4. Are features independent, correlated, grouped, sequential or spatial?
5. How many model evaluations per row are affordable?
6. Is the output one number or several (e.g. one per class)?
7. Is an exact result needed under the chosen game, or is a sampled estimate acceptable?

## Decision path

| Model / input | First choice | Alternative | Main risk |
|---|---|---|---|
| Supported tree ensemble | `TreeExplainer` | GPU tree explainer (experimental) | Output units and how dependent features are handled |
| Linear model | `LinearExplainer` | `ExactExplainer` | Correlation assumptions |
| Small tabular feature set | `ExactExplainer` | `PermutationExplainer` | Exponential cost without a partition tree |
| Any tabular model as a function | `PermutationExplainer` | `PartitionExplainer`, `KernelExplainer` | Evaluation cost, unrealistic masked rows |
| Hierarchically grouped inputs | `PartitionExplainer` | Permutation with `Partition` masker | Results are Owen values for a constrained game |
| Differentiable TensorFlow or PyTorch model | `DeepExplainer` or `GradientExplainer` | `PartitionExplainer` | Operator support, background, output shape |
| Text or image model | `PartitionExplainer` with a text or image masker | Deep explainer | The masking method dominates the interpretation |

`shap.Explainer(model, masker, algorithm="auto", ...)` picks a specialized explainer. Use it when the model and background are conventional and default output meaning is fine. Build the specialized class directly when the tree output or feature perturbation must be explicit, when an evaluation budget is part of the analysis, or for deep models (in 0.52, `algorithm="deep"` fails with a `TypeError`; call `shap.DeepExplainer(model, background)` directly). Passing a background table is shorthand for a standard tabular masker; an explicit masker is clearer in a written record.

## TreeExplainer

Arguments: `model`, `data` (background), `model_output` ("raw", "probability", "log_loss" or a method name such as "predict_proba"), `feature_perturbation` ("interventional", "tree_path_dependent" or "auto").

- **interventional**: needs background data; runtime grows roughly linearly with background size.
- **tree_path_dependent**: uses the training counts stored in the tree leaves; no separate background.
- **auto** (default since 0.47): interventional when data are supplied, path-dependent otherwise. The two answer different questions and can split credit differently between dependent features; neither makes a predictive model causal.
- `"probability"` and `"log_loss"` outputs require interventional perturbation plus background data.
- Raw output depends on the model: regression usually gives the predicted value; XGBoost binary classifiers give a margin (log-odds); scikit-learn tree classifiers give one probability per class. Always inspect the shape and check additivity against the exact output.
- The built-in additivity check covers raw output only; check probability and loss reconstructions yourself.
- A bare table passed as background is cut to 100 rows. To keep a larger chosen sample, pass `data=shap.maskers.Independent(background, max_samples=len(background))` and record the effective size.
- `explainer(X, approximate=True)` gives a faster single-ordering (Saabas-type) approximation that loses the consistency guarantee and can over-weight lower splits; label it approximate. Do not pass `approximate` to the constructor (deprecated).
- **Interaction values** need a separate raw, path-dependent explainer: `shap.TreeExplainer(model, feature_perturbation="tree_path_dependent", model_output="raw").shap_interaction_values(X)`. Shapes: `(samples, features, features)`, plus an outputs axis for several outputs. Each row of the matrix sums to that feature's ordinary SHAP value (check against ordinary values from the same path-dependent explainer); each symmetric off-diagonal cell carries half the pair contribution. Probability or loss explainers reject interaction calls, and the interventional path can return zeros with a warning: never read those as "no interaction". Interaction arrays can be huge; subset rows and features.
- XGBoost 3.4 defaults to `enable_categorical=True`, which SHAP 0.52 rejects on the interventional path even for numeric data. For a numeric-only model build it with `enable_categorical=False`; for genuinely categorical models use a supported path-dependent raw or model-agnostic workflow. Never turn categories into arbitrary integer codes just to silence an error.
- scikit-learn forests predict in float32; cast inputs to float32 to match. Even then a small constant offset (about 3e-5 was seen with one seed and a 150-row background) can remain; do not hide it by changing the baseline or loosening the tolerance. Use a separately validated model-agnostic explainer for the same output instead.

## LinearExplainer

```python
masker = shap.maskers.Independent(background)
explainer = shap.LinearExplainer(model, masker)
explanation = explainer(X_eval)
```

With independent masking, each attribution is about `coefficient_i x (x_i - background mean_i)`. For correlation-aware allocation use `shap.maskers.Impute(background, method="linear")`; this shares credit among correlated inputs and can credit a feature the model does not use (a property of the conditional game, not a coefficient or causal effect). For logistic regression, linear attributions reconstruct `model.decision_function(X)` in log-odds, not `predict_proba`. For probability-scale attributions explain a probability function with a model-agnostic explainer.

## ExactExplainer

Enumerates feature coalitions with optimizations. Use for small feature sets, as a correctness check against an approximate explainer, or for partition games. Avoid for many unconstrained features.

## PermutationExplainer (general model-agnostic default)

```python
masker = shap.maskers.Independent(background, max_samples=100)
explainer = shap.PermutationExplainer(model_fn, masker, feature_names=feature_names, seed=7)
minimum_budget = 2 * len(feature_names) + 1
explanation = explainer(X_eval, max_evals=minimum_budget * 10, error_bounds=True)
```

One forward and reverse pass guarantees additivity and is exact for models with interactions no higher than second order; more random permutations improve estimates when higher-order interactions exist. Cost scales with rows x features x permutations x background rows x model speed. Keep the seed and budget. `error_bounds` estimates sampling variation across paths; it is not a confidence interval for the model or for any real-world effect.

## Links and output units

For a probability function, `link=shap.links.logit` makes the additive units log-odds:

```python
explainer = shap.Explainer(probability_fn, background, algorithm="permutation", link=shap.links.logit, seed=7)
exp = explainer(X_eval, max_evals=(2 * X_eval.shape[1] + 1) * 5)
np.testing.assert_allclose(exp.base_values + exp.values.sum(axis=1),
                           shap.links.logit(probability_fn(X_eval)), atol=1e-6)
```

Probabilities must be strictly between 0 and 1 (exact 0 or 1 make log-odds infinite). The baseline is then logit(mean background probability), not the mean background logit. Applying a link inside the model function defines a different game. This is not the same as a force plot's display-only `link`. TreeExplainer ignores link arguments; set `model_output` instead.

## PartitionExplainer

```python
masker = shap.maskers.Partition(background, max_samples=100, clustering="correlation")
explainer = shap.PartitionExplainer(model_fn, masker, output_names=output_names)
explanation = explainer(X_eval, max_evals=1000)
```

Follows a hierarchical clustering of features, giving Owen values for a constrained game. Useful when groups should enter together, correlated inputs should be organized hierarchically, tokens or image regions have structure, or exact enumeration is too costly. Do not call these plain Shapley values without noting the changed game.

## KernelExplainer (legacy)

Fits a weighted linear surrogate over sampled coalitions: `shap.KernelExplainer(model_fn, background, link="identity")`, then `.shap_values(X, nsamples="auto", l1_reg="num_features(10)")` to control the sample budget. The default `l1_reg="num_features(10)"` keeps at most ten features, so omitted features are not evidence of zero use; choose and record regularization (`l1_reg=0` removes the selection when the system is well determined). Slow and can create unrealistic masked rows; summarizing the background changes the question as well as runtime. For new tabular work prefer PermutationExplainer.

## DeepExplainer and GradientExplainer

- Put a PyTorch model in evaluation mode first (its `.eval()` method). `shap.DeepExplainer(model, background_tensor).shap_values(test_tensor)`; same pattern for Keras with arrays.
- Background cost is linear in size; about 100 samples is a useful estimate, 1000 more accurate; test convergence.
- Shapes since 0.45: one input and one output may keep a final singleton axis; several outputs put outputs last; several inputs return a list (one array per input). `ranked_outputs=k` goes in `.shap_values(...)` and returns values plus indexes, which can differ per row. Never assume a binary model returns a two-item list.
- PyTorch wrappers should return `(batch, outputs)`, including `(batch, 1)` for one output.
- Only known operators are supported; an additivity failure can mean an unsupported layer, not a tolerance problem.
- `GradientExplainer(model, background, batch_size=50, local_smoothing=0).shap_values(x, nsamples=200, rseed=7)` uses expected gradients; report nsamples, seed, background and smoothing.

Other explainers (Additive for first-order additive models only, Sampling, Coalition) are rarely needed.

## Multi-output handling

```python
print(explanation.values.shape, explanation.output_names)
one_output = explanation[..., output_index]
one_output = explanation[..., list(explanation.output_names).index("output_name")]   # if names are set
```

- `explanation[output_index]` selects a **row**, not a class.
- In 0.52 permutation dispatch may drop output names; set them yourself from the verified model mapping. Resolve a name to an integer index first (ellipsis plus a string can raise an error).
- Do not average signed values across outputs, compare outputs in different units, or pass a 3-D explanation to a plot that needs `(samples, features)`.

## Background: start with the question

The background defines what "hidden" means, and so helps define the question:

- **Population-relative**: why is this prediction different from the training population?
- **Current-relative**: different from recent incoming data?
- **Control-relative**: different from a meaningful reference group (e.g. healthy controls)?
- **Case-relative**: why do two comparable cases receive different scores?

These can give different baselines, signs, sizes and rankings. State the question before sampling background rows.

Good background rows: come from the relevant population; went through the same preprocessing and checks; exclude targets, information recorded after the outcome, identifiers and leakage fields; include realistic values and missingness; are independent of rows picked for storytelling; are reproducibly sampled. Avoid: the explained row as the only background (unless a pairwise contrast is intended), using test labels to pick "representative" rows, the whole dataset by default, synthetic average rows that break category or physical constraints.

**Size**: `Independent` and `Partition` default to at most 100 rows, so asking `shap.sample(X_train, 250)` alone does not give a 250-row experiment; use `shap.maskers.Independent(background, max_samples=len(background))` and check the effective size. Treat size as a convergence choice: compare baselines and top attributions at sizes such as 25, 50, 100 and 250, repeat with several seeds, stop when conclusions are stable for the use, and record the rows or the selection rule. `shap.sample(X_train, 100, random_state=7)` samples without replacement. For mixed populations, stratified sampling (e.g. 20 rows per site with `groupby(...).sample(...)`) may fit better; stratify only on information available at prediction time.

## Tabular maskers

- **Independent**: hidden features are replaced by background values (marginal or "interventional" meaning). Risk: mixing observed and background columns can create impossible rows when features depend on each other.
- **Partition**: constrains coalitions with a feature hierarchy (clustering "correlation", or a linkage matrix encoding a domain hierarchy). Correlation clustering is descriptive, not causal; review the tree.
- **Impute**: estimates hidden features conditional on observed ones (often with LinearExplainer). Can credit unused correlated features; linear Gaussian imputation does not guarantee valid categories or physical values.
- **Fixed / Composite / FixedComposite / OutputComposite**: for fixed or multiple inputs; check the model's full call with a one-row test first.
- **Text**: `shap.maskers.Text(tokenizer)` respects token boundaries; mask token and special tokens affect results.
- **Image**: `shap.maskers.Image("inpaint_telea", image_shape)` (also blur or constant). Each asks a different "what if this region were hidden" question; inpainting does not guarantee a realistic image.

## Correlated and redundant features

There is no single correct allocation when inputs share information. Marginal (independent) masking shows how the model's function uses each input, including on unrealistic combinations; conditional masking stays closer to real data but shares credit with unused correlated features; grouped (partition) masking credits coalitions. For important correlated features: document correlations and domain links, compare at least two defensible masker or background choices, report grouped importance when individual allocation is unstable, avoid causal language, and never pick a masker because it supports the preferred story.

## Encoded and engineered features

SHAP explains whatever columns the model receives. Two options:

- **Transformed space** (faster, specialized explainers still work, additivity easy to check): transform background and evaluation data with the same fitted preprocessor; take names from `preprocessor.get_feature_names_out()` only if their order matches the matrix; group one-hot levels when reporting the original variable. Local group value = sum of the signed values of its columns. For global group importance decide between "mean absolute value of the summed group" and "sum of each column's mean absolute value"; they answer different questions.
- **Raw space**: wrap the whole pipeline in a function and use PermutationExplainer; rebuild the DataFrame inside the function because maskers may pass plain arrays. Works for numeric raw columns; mixed text or category columns can fail the masker's checks. Slower, and can create unrealistic raw combinations. Never silently convert categories to arbitrary numbers.

## Missing values

Distinguish values naturally missing (that the model handles), values hidden by the masker, and values imputed in preprocessing. Do not replace masked values with NaN unless the masker and model are designed for it. Tree libraries route missing values differently; recheck explanations after upgrades.

## Cohort comparisons and fairness

Use one shared background when comparing groups, so differences reflect model behaviour, not different reference populations. If separate backgrounds are scientifically needed, show each baseline, qualify magnitude comparisons and run a shared-background sensitivity check. A background cannot establish fairness. Do not conclude "the model is fair" from low protected-feature attribution, "the model does not use sex or age" because the column is absent, "removing the feature fixed bias", or "equal mean SHAP means equal treatment". Proxies, calibration, base rates, thresholds, error rates and label quality need separate analysis.

## Reproducibility record

Keep: background row identifiers or a selection rule with seed, raw and transformed feature lists, masker class and settings, output method, index, name and units, model and preprocessing versions, SHAP and library versions. Keep identifiers of explained rows separate if sensitive. Never put personal identifiers or private data in plot labels or shared outputs.
