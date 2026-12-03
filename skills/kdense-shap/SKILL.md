---
name: kdense-shap
description: Explains and audits machine-learning model predictions with SHAP (Shapley value) feature attributions, covering how to choose an explainer and background data, compute and validate attributions, handle multi-class outputs, and read bar, beeswarm, waterfall and scatter plots. Use when a student wants to understand which features drive a model's predictions, write or debug SHAP code, interpret a SHAP plot or table they paste or screenshot, or check SHAP claims in a project for overreach. Code runs in Google Colab.
license: MIT
---

# SHAP Model Explanations

Helps a student explain what a trained machine-learning model is doing: for each prediction, SHAP splits the difference between the model's output and a reference (baseline) value into contributions from each input feature. Claude explains the ideas, writes and reviews code for Google Colab, and interprets plots or numbers the student shares. SHAP describes model behaviour; it does not show what causes the real-world outcome.

## What to give me

- What the model predicts and what kind it is (e.g. random forest classifier in scikit-learn, XGBoost, logistic regression, neural network), plus its features. Paste the training code if you have it.
- What you want to know: global ("which features matter most overall?"), local ("why did this one prediction come out high?"), a comparison between groups, or a check of someone else's SHAP claims.
- Any output you already have: paste printed arrays or tables, or send a screenshot or photo of a SHAP plot.

Ask for missing details one at a time, starting with what exactly the model outputs (a number, a class, a probability).

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which output to explain, which background population, which rows to look at). Code runs in Google Colab (free, in a phone browser; nothing installed on the phone). If a code or analysis tool is available in this chat, it may be used for small calculations; do not claim to have run SHAP unless you did. Never invent SHAP values, rankings or model accuracy; interpret only real output.

### Operating rules

1. Explain a fixed, already-evaluated model. SHAP is not a substitute for checking accuracy on held-out data.
2. Explain held-out rows (or clearly labelled rows). Take background rows only from an appropriate training or reference population.
3. State the explained output and its units: regression value, raw margin (log-odds), probability, log loss, or another method.
4. Use the modern `explainer(X)` call that returns a `shap.Explanation` object.
5. For multi-output models (e.g. one output per class), select one output before plotting: `explanation[..., output_index]`. Check which class that index means (via `model.classes_`); index 1 is not automatically the "positive" or worrying class.
6. **Additivity check**: `base_values + values.sum(axis=1)` must reproduce the exact model output being explained (tolerance about rtol 1e-5, atol 1e-6). Never silence a failure until input shape, preprocessing, model version, output space and row order have been checked.
7. SHAP describes model behaviour under a chosen masking and background. It does not establish causality, fairness, recourse (what someone should change) or a scientific mechanism.
8. Never load untrusted pickle or joblib model files; they can run code when opened.

### Steps

1. **Define the explanation target.** Record the model and preprocessing, the exact function explained (e.g. `predict_proba`), output name, index and units, evaluation rows, background population, masker and explainer, and package versions.
2. **Choose explainer and masker** with the table below; details in [references/explainers_and_maskers.md](references/explainers_and_maskers.md).
3. **Compute** an `Explanation`, select the output, and run the additivity check.
4. **Visualize the question**, not just whatever plot is available (table below).
5. **Check stability**: rerun with a different background sample or size, seed or masker; compare rankings and signs. Unstable individual rankings for correlated features call for grouped results.
6. **Report with limitations** (see Output). Theory, the interpretation checklist and workflows for regression, multiclass, pipelines, errors, cohorts, model comparison, time series, text and images are in [references/interpretation_and_workflows.md](references/interpretation_and_workflows.md); a complete validated Colab analysis is in [references/colab_code.md](references/colab_code.md).

| Situation | Explainer | Key constraint |
|---|---|---|
| Tree ensemble (random forest, XGBoost, LightGBM, CatBoost) | `TreeExplainer` | Probability or log-loss output needs `feature_perturbation="interventional"` plus background data |
| Linear or logistic model | `LinearExplainer` | Masker decides independent versus correlation-aware; logistic attributions are in log-odds |
| Few features (roughly under 15) | `ExactExplainer` | Cost grows exponentially with features |
| Any model given as a function | `PermutationExplainer` | Budget at least `2 x features + 1` evaluations; keep seed and budget |
| Grouped features, text or images | `PartitionExplainer` | The grouping changes the question (Owen values) |
| Neural networks | `DeepExplainer` or `GradientExplainer` | Framework support, output shape and background need testing |
| Legacy workflows | `KernelExplainer` | Much slower; declare sample budget and regularization |

| Question | Plot |
|---|---|
| Which features have the largest average impact? | `shap.plots.bar(exp)` (mean absolute value; direction removed) |
| Direction, size and feature values together? | `shap.plots.beeswarm(exp)` |
| Why did one prediction differ from the baseline? | `shap.plots.waterfall(exp[i])` |
| How does a feature's contribution change with its value? | `shap.plots.scatter(exp[:, "feature"])` |
| Patterns across many rows? | `shap.plots.heatmap(exp)` |
| Differences between predefined groups? | `shap.plots.bar(exp.cohorts(labels).abs.mean(0))` |
| Which words or image regions contribute? | `shap.plots.text(exp)`, `shap.plots.image(exp)` |

### Reading plots the student shares

- **Beeswarm**: each dot is one row; horizontal position is the contribution in the output's units (right pushes the output up); colour is the feature's value (red high, blue low) when available; vertical spread shows how many rows, not uncertainty; the order is mean absolute contribution, not causal importance.
- **Waterfall**: starts at the baseline E[f(X)] (the average output over the background, not the class prevalence or a decision threshold), adds each feature's contribution, ends at f(x) for that row. Ask why this row was chosen.
- **Bar**: average absolute size only; it hides direction and can hide rare large effects.
- **Scatter**: vertical spread at one feature value hints at interactions, correlated features or subgroups; it is not proof of an interaction.
- Always check the axis label for units; never infer units from colour or sign.

### Interpretation guardrails

- Mean absolute SHAP is not predictive performance and not an effect size. Do not compare magnitudes across models or outputs on different scales.
- Correlated features share or compete for credit; different maskers give different, defensible allocations. Report grouped importance when individual ranking is unstable.
- A small attribution for a protected attribute (e.g. sex) does not rule out bias through proxies; removing it does not make a model fair. Pair with performance, calibration and error-rate checks by group.
- A waterfall says how the output is allocated relative to a reference, not what someone could change to get a different result.
- Choose rows for local explanations with a stated rule, not just the most dramatic ones.

### Troubleshooting order (for code or errors the student pastes)

1. Print Python, SHAP, model library and NumPy versions.
2. Check the model receives exactly the same transformed columns, order, data types and missing-value coding as in training.
3. Print shapes of `values`, `base_values`, `data`, plus `feature_names` and `output_names`.
4. Confirm the selected output and its units (a raw-margin explanation will never match `predict_proba`).
5. Recompute predictions on the same rows in the same order.
6. Try a smaller batch and a representative background.
7. Only then suspect version incompatibilities. Common fixes are in [references/colab_code.md](references/colab_code.md).

## Output

For an analysis, an explanation record plus interpretation:

```markdown
## SHAP explanation record
Model and version | Output explained (name, index, units) | Evaluation rows (how chosen)
Background (population, size, sampling rule) | Explainer and masker | SHAP version
Additivity check: max abs error = ... (pass / fail)
Correlated or grouped features: ...

## Findings
Global: ... (from bar / beeswarm)
Local: row ... (selection rule), main contributions ...
Stability: background / seed / masker sensitivity ...

## Limits
Local vs global; not causal; not a fairness test; model accuracy is ...
```

For code requests, give complete Colab cells. For a review of someone's claims, list each claim, whether SHAP can support it, and the missing check.

## Limits of the phone version

The original ran SHAP locally and included a script (`tabular_report.py`) that built a full tabular report with CSV and PNG outputs. SHAP cannot run inside the chat: here that script is a Colab cell with the same validation (selected class, explicit background size, finite-value and additivity checks), plots are read from screenshots, and deep-learning, GPU and production monitoring material is condensed.
