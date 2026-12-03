# Research and Experiment Tracker Issues

Use this layout for every GitHub tracker issue that records dataset builds, baseline reproductions, training sweeps or ablation studies (an ablation removes or changes one part to see how much it matters). Keep individual experiment rows in the tracker issue. Claude writes the issue text in Markdown; the student pastes it into the GitHub web editor (which works in a phone browser) and attaches images there by dragging or using the attach button.

## Canonical issue layout

Every tracker issue has five sections, in this order.

### 1. Top reproduction block (closed accordion)

Start the issue body with a closed, collapsible block containing the exact code version, environment, dataset path, starting weights with a checksum (a short fingerprint like `sha256`), and copy-pasteable training, evaluation and figure commands:

````markdown
> [!IMPORTANT]
> <details>
> <summary><b>How to reproduce</b>: code, environment, data, weights, training and evaluation</summary>
>
> **Code:** branch [`<branch>`](https://github.com/<org>/<repo>/tree/<branch>) ([`<sha7>`](https://github.com/<org>/<repo>/commit/<full-sha>)), scripts in `<path>/` (`train.py`, `eval.py`).
>
> **Environment:** `<venv-or-colab>` (`torch <ver>`, `<key-deps>`).
>
> **Data:** `<host>:<dataset-path>` (`<train-count>` train / `<val-count>` val images).
>
> **Starting weights:** `<path>/<weight>.pt` (`sha256:<prefix>`).
>
> ```bash
> # Train
> python train.py --config <cfg> --weights <weight>.pt --device 0
>
> # Evaluate
> python eval.py best.pt --data <data.yaml> --save-json predictions.json
> ```
>
> </details>
````

### 2. Short overview bullets (never a wall of text)

Right below, summarise the research question and headline results in 2–3 structured top-level bullets with short indented sub-bullets and inline links to commits or other issues:

```markdown
- **Goal:** Compare `<factors>` on `<benchmarks>` against [`#<ref-issue>`](url) `<baseline>` from identical `<init-weights>`.
  - **Architectures & inits:** `<arch-A>` (`<init-A>`) vs. `<arch-B>` (`<init-B>`).
  - **Ablated factors:** `<factor-1>`, `<factor-2>`, `<factor-3>` ([`<sha7>`](url)).
- **Key findings:**
  - **<Winner / factor 1> ([`<sha7>`](url)):** reaches **`<metric>`** (`+<delta>` over `<baseline>`).
  - **<Falsified factor 2> ([`<sha7>`](url)):** drops `<metric>` to `<val>` because `<one-line root cause>`.
```

### 3. `### Summary` figure and table (baselines and champions)

Place the main comparison figure and the summary table right below the overview, so readers see the state without opening anything:

- **Summary figure**: one comparison chart (metric vs metric scatter, same-epoch learning curves, or paired differences). Replace it in place on each update rather than stacking old charts. Use colour-blind-safe colours (for example grey for baselines and Okabe–Ito blue `#0072B2`, vermilion `#D55E00`, green `#009E73`, purple `#7851A9` for variants), label lines directly, and check the image before uploading.
- **Table rules**:
  - Reference baselines `(ref)` first, then the best row of each ablation group.
  - Name what changed in plain words (`Model`, `Change`), never internal shortcodes (`E4`, `run-1`).
  - Include a `Code` column linking the exact training commit and a `Progress` column (`✅ 25/25`, `🟡 12/25`, `⏹️ 12/25`, `❌`).
  - Bold winners within comparable settings. Use `-` for cells that do not apply and `pending` for cells not yet measured on active runs.

```markdown
### Summary

![<Experiment comparison: metric A vs. metric B>](<uploaded-image-url>)

| Model | Change | Code | Progress | Primary metric | Secondary metric |
| --- | --- | --- | --- | --- | --- |
| `<baseline>` (ref) | `<default recipe>` | [`<sha7>`](url) | ✅ 25/25 | 37.80 | 57.60 |
| **`<ablation-winner>`** | `<factor change>` | [`<sha7>`](url) | ✅ 25/25 (best ep25) | **38.16** | **58.39** |
```

### 4. Closed accordions for ablation groups and visual evidence (same columns)

Group individual runs and visual evidence under `### Ablation Groups` (or `### Trainings`, `### Benchmarks`, `### Examples`) in closed `<details>` blocks:

- **Blank-line rule**: always leave a blank line after `<summary>...</summary>` and before `</details>`, or GitHub shows tables and images as raw text. Never use `<details open>`.
- **Summary line**: `<summary><b>1. Group title</b>: what the block compares and the headline takeaway</summary>`.
- **Same column schema** as the Summary table, in the same order. Training tables may add `Host: GPUs` and `Run` (a link to the tracker run).

```markdown
### Ablation Groups

<details>
<summary><b>1. <Group title></b>: <what this block compares and headline number></summary>

| Model | Change | Host: GPUs | Code | Progress | Primary metric | Secondary metric | Run |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **`<run-name>`** | `<change>` | `<host>: 0,1` | [`<sha7>`](url) | ✅ 25/25 | **38.16** | **58.39** | [W&B](url) |

</details>
```

### 5. `### Comments` index

At the bottom, list deep-dive comments (root-cause analyses, code audits, overflow tables when the issue nears GitHub's 65,536-character limit), each with a linked title and a one-line summary.

## Visual evidence for claims

Whenever the issue claims a model behaviour, failure mode or dataset problem ("model A misses rare classes, model B fixes it"), attach visual proof:

- **Side-by-side prediction montages**: ground truth vs baseline vs variant on typical wins and failures.
- **Diagnostic charts**: score histograms, per-class accuracy differences, confusion matrices (tables of which classes get mistaken for which).
- Wrap them in closed accordions so the issue stays scannable:

```markdown
<details>
<summary><b>Visual evidence: <claim or failure mode></b>: <N side-by-side pairs / distribution chart></summary>

![<Side-by-side comparison: baseline left, variant right>](<uploaded-image-url>)

</details>
```

Claude can write the plotting code (for Colab) for these figures, but never invents the numbers or images; all values come from the student's results.

## Updating an issue

1. Ask the student to paste the current issue body (copy it from the GitHub editor) so nothing is lost.
2. Update rows, progress and winners; replace any outdated figure link with a placeholder the student swaps for the newly uploaded image.
3. Before handing it back, check that no existing run row was dropped and that the body has no em-dashes, en-dashes, semicolons, section signs, `<details open>` or unformatted paragraph blobs.
4. The student pastes the full new body back into the GitHub editor and previews it before saving.
