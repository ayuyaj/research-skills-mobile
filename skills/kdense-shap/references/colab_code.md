# Colab code, version notes and troubleshooting

Open a new notebook at colab.research.google.com in the phone's browser and run the cells in order. Colab usually has SHAP already; if `import shap` fails, run a cell with `%pip -q install shap` and restart the runtime. Never name a notebook file or uploaded file `shap.py`, `numpy.py`, `pandas.py`, `sklearn.py`, `xgboost.py`, `lightgbm.py` or `joblib.py`: a local file with that name hides the real package.

## Version notes

| SHAP release | Needs Python | Note |
|---|---|---|
| 0.52 | 3.12 or newer | NumPy 2 required; the version the original was checked against |
| 0.51 | 3.11 or newer | Newest release for Python 3.11 |
| 0.49.1 | 3.9 or newer | Last release for Python 3.9 and 3.10 |

Installing without a version number picks the newest release that fits the runtime's Python. Changes that break old code:

- **0.45**: multi-output values changed from a list of arrays to one array with outputs on the last axis. Old `values[1]` (meaning class 1) becomes `explanation[..., 1]`; `explanation[1]` now means row 1. The old `feature_dependence` argument was removed.
- **0.47**: TreeExplainer `feature_perturbation="auto"` became the default (interventional when background data are given); pass `approximate=True` when calling, not when constructing.
- **0.52**: tabular backgrounds are capped at 100 rows unless the masker's `max_samples` is set; `Explainer(algorithm="deep")` fails (use `DeepExplainer`); Kernel SHAP keeps at most 10 features by default; tree interactions need the raw, path-dependent explainer; loss baselines may be functions of the label.

Old to new API:

| Old | New |
|---|---|
| `values = explainer.shap_values(X)` | `explanation = explainer(X)`, then `.values` |
| `explainer.expected_value` | `explanation.base_values` (scalar, per row, per output, or both: inspect the shape) |
| `shap.summary_plot(values, X)` | `shap.plots.beeswarm(explanation)` |
| `shap.summary_plot(values, X, plot_type="bar")` | `shap.plots.bar(explanation)` |
| `shap.dependence_plot("age", values, X, interaction_index="bmi")` | `shap.plots.scatter(explanation[:, "age"], color=explanation[:, "bmi"])` |
| `shap.force_plot(explainer.expected_value, values[i], X.iloc[i])` | `shap.plots.force(explanation[i])` |
| `shap.image_plot(values, images)` | `shap.plots.image(explanation)` |

Typical shapes: scikit-learn random forest classifier `(samples, features, classes)`; XGBoost binary classifier with raw output `(samples, features)`. Never hard-code one shape for all model families.

## Cell 1: validated SHAP analysis (built-in breast cancer data)

This is the original's report procedure: a random forest, probability output for one chosen class, an explicit background size, finite-value and additivity checks, importance tables and four plots. It loads no outside data and no saved model file.

```python
import platform, json
import numpy as np, pandas as pd, matplotlib.pyplot as plt
import shap, sklearn
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

SEED = 7
CLASS_INDEX = 1          # which class probability to explain (checked below)
BACKGROUND_SIZE = 100    # rows of training data used as the reference
EXPLAIN_SIZE = 100       # held-out rows to explain
MAX_DISPLAY = 15
ATOL, RTOL = 1e-6, 1e-5  # additivity tolerances

print("Python", platform.python_version(), "| SHAP", shap.__version__,
      "| NumPy", np.__version__, "| scikit-learn", sklearn.__version__)

data = load_breast_cancer(as_frame=True)
X = data.data.astype(np.float32)          # forests predict in float32; match it
y = data.target
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=SEED)
model = RandomForestClassifier(n_estimators=200, min_samples_leaf=3,
                               random_state=SEED, n_jobs=-1).fit(X_train, y_train)
print("Held-out accuracy:", round(model.score(X_test, y_test), 3))
class_meaning = {i: str(data.target_names[int(c)]) for i, c in enumerate(model.classes_)}
print("Output index -> class:", class_meaning)   # here 0 = malignant, 1 = benign
assert CLASS_INDEX < len(model.classes_), "CLASS_INDEX is outside the model's classes"

background = shap.sample(X_train, min(BACKGROUND_SIZE, len(X_train)), random_state=SEED)
X_explain = X_test.iloc[:min(EXPLAIN_SIZE, len(X_test))].copy()

explainer = shap.TreeExplainer(
    model,
    data=shap.maskers.Independent(background, max_samples=len(background)),  # a bare table is cut to 100 rows
    feature_perturbation="interventional",
    model_output="probability",
)
all_outputs = explainer(X_explain)
all_outputs.output_names = [class_meaning[i] for i in range(len(model.classes_))]
print("All-output shape:", np.shape(all_outputs.values))

# Select one output
if np.ndim(all_outputs.values) == 2:
    assert CLASS_INDEX == 0, "Only one output was produced; use CLASS_INDEX = 0"
    explanation = all_outputs
elif np.ndim(all_outputs.values) == 3:
    explanation = all_outputs[..., CLASS_INDEX]
else:
    raise ValueError(f"Unexpected shape {np.shape(all_outputs.values)}")

# Checks: finite values and additivity against the exact output explained
values = np.asarray(explanation.values, dtype=float)
base_values = np.asarray(explanation.base_values, dtype=float)
predictions = model.predict_proba(X_explain)[:, CLASS_INDEX]
for name, arr in [("values", values), ("base values", base_values), ("predictions", predictions)]:
    assert np.isfinite(arr).all(), f"Non-finite {name}: cannot be reported"
reconstructed = base_values + values.sum(axis=1)
errors = reconstructed - predictions
print("Max abs additivity error:", float(np.abs(errors).max()))
np.testing.assert_allclose(reconstructed, predictions, rtol=RTOL, atol=ATOL)   # do not loosen to make it pass

# Tables
names = list(explanation.feature_names) if explanation.feature_names is not None else X_explain.columns.tolist()
importance = (pd.DataFrame({"feature": names,
                            "mean_abs_shap": np.abs(values).mean(axis=0),
                            "mean_signed_shap": values.mean(axis=0)})
              .sort_values("mean_abs_shap", ascending=False, ignore_index=True))
print(importance.head(MAX_DISPLAY).round(4).to_string())
order = np.argsort(np.abs(values[0]))[::-1]
first_row = pd.DataFrame({"feature": np.asarray(names)[order],
                          "feature_value": X_explain.iloc[0].to_numpy()[order],
                          "shap_value": values[0, order]})
print(first_row.head(10).round(4).to_string())

# Plots (title states the output and units)
title = f"SHAP values for P({class_meaning[CLASS_INDEX]})"
for draw in [lambda: shap.plots.bar(explanation, max_display=MAX_DISPLAY, show=False),
             lambda: shap.plots.beeswarm(explanation, max_display=MAX_DISPLAY, show=False),
             lambda: shap.plots.waterfall(explanation[0], max_display=MAX_DISPLAY, show=False),
             lambda: shap.plots.scatter(explanation[:, importance.loc[0, "feature"]],
                                        color=explanation, alpha=0.6, show=False)]:
    draw(); plt.gcf().suptitle(title); plt.tight_layout(); plt.show()

record = {
    "python": platform.python_version(), "shap": shap.__version__, "numpy": np.__version__,
    "scikit_learn": sklearn.__version__, "model": type(model).__name__,
    "held_out_accuracy": float(model.score(X_test, y_test)), "seed": SEED,
    "background_rows_requested": BACKGROUND_SIZE,
    "background_mean_prediction": float(model.predict_proba(background)[:, CLASS_INDEX].mean()),
    "explained_rows": len(X_explain), "features": X_explain.shape[1],
    "selected_output_index": CLASS_INDEX, "selected_output_meaning": class_meaning[CLASS_INDEX],
    "output_units": "class probability", "feature_perturbation": "interventional",
    "max_abs_additivity_error": float(np.abs(errors).max()),
    "top_feature": importance.loc[0, "feature"],
    "interpretation": "Predictive attribution demo; no causal or clinical claim.",
}
print(json.dumps(record, indent=2))
```

What to look for: the base value should be close to `background_mean_prediction`; the first row's waterfall should end at its predicted probability. To download tables, add `importance.to_csv("feature_importance.csv", index=False)` and use the Colab file panel.

Note: the original rejected one setting (seed 3 with a 150-row background) because a constant offset of about 3e-5 remained. If the assertion fails by a tiny constant amount, do not shift the baseline or loosen the tolerance; report it and cross-check with a model-agnostic explainer.

## Cell 2: adapting to other models (pick the line that fits)

```python
# Regression model (target units; check whether the target was transformed)
exp = shap.Explainer(regressor, background)(X_test)
np.testing.assert_allclose(exp.base_values + exp.values.sum(axis=1), regressor.predict(X_test), rtol=1e-5, atol=1e-6)

# Logistic regression: attributions are in log-odds and match decision_function, not predict_proba
exp = shap.LinearExplainer(logreg, shap.maskers.Independent(background))(X_test)
np.testing.assert_allclose(exp.base_values + exp.values.sum(axis=1), logreg.decision_function(X_test), atol=1e-6)

# Any model as a function, e.g. probability of one class from a whole pipeline (numeric columns)
cols = raw_background.columns.tolist()
def positive_probability(batch):
    return pipeline.predict_proba(pd.DataFrame(batch, columns=cols))[:, positive_class_index]
masker = shap.maskers.Independent(raw_background, max_samples=100)
explainer = shap.PermutationExplainer(positive_probability, masker, feature_names=cols, seed=7)
exp = explainer(raw_test, max_evals=(2 * raw_test.shape[1] + 1) * 5)
np.testing.assert_allclose(exp.base_values + exp.values.sum(axis=1), positive_probability(raw_test), atol=1e-6)
```

Get `positive_class_index` from `pipeline.classes_`, never by assuming 1. For XGBoost classifiers, raw explanations are margins: compare with `model.predict(X, output_margin=True)`, or use `model_output="probability"` with interventional background for probability units.

## Cell 3: background stability check

```python
runs = []
for seed in range(10):
    bg = shap.sample(X_train, 100, random_state=seed)
    exp = shap.TreeExplainer(model, data=shap.maskers.Independent(bg, max_samples=len(bg)),
                             feature_perturbation="interventional", model_output="probability")(X_explain)
    if np.ndim(exp.values) == 3:
        exp = exp[..., CLASS_INDEX]
    runs.append(np.abs(exp.values).mean(axis=0))
runs = np.stack(runs)
stab = pd.DataFrame({"feature": X_explain.columns, "mean": runs.mean(0),
                     "low_2.5%": np.quantile(runs, 0.025, axis=0), "high_97.5%": np.quantile(runs, 0.975, axis=0)})
print(stab.sort_values("mean", ascending=False).head(10).round(4).to_string())
# Also try background sizes 25, 50, 100, 250 and compare base values and top features.
```

These ranges reflect background sampling only for one fixed model, not total uncertainty.

## Cell 4: diagnostic packet (when something fails)

```python
import importlib.metadata, platform
from pathlib import Path
print("Python:", platform.python_version(), "| SHAP:", shap.__version__, "| NumPy:", np.__version__)
print("SHAP imported from:", Path(shap.__file__).resolve())     # must not be a local file
for pkg in ["pandas", "scikit-learn", "xgboost", "lightgbm", "catboost", "tensorflow", "keras", "torch"]:
    try: print(pkg, importlib.metadata.version(pkg))
    except importlib.metadata.PackageNotFoundError: pass
print("values:", np.shape(explanation.values), "| base_values:", np.shape(explanation.base_values),
      "| data:", np.shape(explanation.data))
print("feature_names:", explanation.feature_names, "| output_names:", explanation.output_names)
```

Do not paste sensitive row values into a public question or bug report.

## Common problems and fixes

- **Plot fails or looks wrong with a 3-D array**: select one output first, `explanation[..., i]`, and check `values.ndim == 2`. Waterfall needs one row: `explanation[..., i][row]`.
- **Feature count mismatch**: preprocessing applied to only background or only evaluation data; reordered columns; different one-hot categories; names taken from a different table; an ID or target column included.
- **Additivity failure**, in this order: same rows and order; same transformed columns, order, data types, missing coding and sparse/dense form as training; explainer and model are the same fitted object; correct output index and units; recompute one row; explicit representative background; only then version changes; finally a minimal reproduction. `check_additivity=False` is acceptable only after identifying a documented numerical limitation, measuring the discrepancy, judging it acceptable and recording the decision. It never fixes huge, non-finite or wrong-unit values; NaN cannot be fixed by a larger tolerance.
- **Background size seems to have no effect**: check `len(explainer.data)` or the masker's data; a bare 250-row table becomes 100 rows.
- **Model needs column names inside a function**: rebuild the DataFrame inside the function (Cell 2). Mixed text or category columns can still fail; use a numeric transformed representation.
- **Categorical split errors** (trees): record versions, try CPU TreeExplainer on one row, confirm the model itself predicts on the same table, read release notes; do not recode categories as arbitrary integers.
- **Pandas nullable types** crashed older TreeExplainer versions; convert only after checking missing values and categories stay identical.
- **Deep models**: unsupported layer, outputs not sliced, model in training mode, custom layer, tuple or dict outputs, or mismatched background structure. Try a one-output wrapper keeping `(batch, 1)`, one row, smaller background, GradientExplainer, or PartitionExplainer with a function; document the changed method. Put model, background and inputs on the same device.
- **Plots not showing or overlapping**: call each plot with `show=False`, then `plt.show()` (or save and `plt.close()`) before the next. Force plots in notebooks need `shap.plots.initjs()` or `matplotlib=True`. No colours in a beeswarm means the explanation has no `data`.
- **Slow**: cost is rows x evaluations per row x background rows x model speed. Reduce in this order: explain a subset chosen in advance; restrict outputs; use a specialized explainer; shrink the background after convergence testing; batch model calls; lower the permutation budget with an accuracy check; use a defensible hierarchy. Never subset after seeing which explanations look interesting.
- **Saved model files**: pickle and joblib files can run code when opened. Load only files you or a trusted pipeline produced; prefer rebuilding the model in the notebook.
