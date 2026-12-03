# Result templates

Fill-in tables built from the agreed design. In markdown use `—` for a missing value; in LaTeX use `\emptycell` (define once: `\newcommand{\emptycell}{\textemdash}`). Missing is not zero, failure or "not applicable"; use `N/A` with a reason for the last. Do not write "TBD" in paper prose, compute averages over unknown values, highlight an unknown winner, or write predicted result analysis.

These are examples, not a compulsory package. Include only tests in scope. Planning fields such as expected observations and status are for the student, not for the paper text.

## Claim-evidence matrix

```md
| Claim | Reviewer question | Evidence needed | Dataset/benchmark | Baselines | Metrics | Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  | — | planned / running / done |
```

## Main comparison

```md
| Method | Source | Setting | Metric 1 ↑/↓ | Metric 2 ↑/↓ | Metric 3 ↑/↓ | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Student's method | this work |  | — | — | — |  |
| Baseline A | verified source |  | — | — | — |  |
| Baseline B | verified source |  | — | — | — |  |
```

## Ablation

```md
| Variant | Component changed | Mechanism tested | Metric 1 ↑/↓ | Metric 2 ↑/↓ | Interpretation (after real results) |
| --- | --- | --- | --- | --- | --- |
| Full method | none | full mechanism | — | — |  |
| w/o component A | remove A | is A necessary? | — | — |  |
| generic replacement | replace A | is the specific design needed? | — | — |  |
```

## Robustness / stress test

```md
| Stress condition | Why it matters | Dataset/workload | Metric | Result | Failure threshold | Reviewer concern answered |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  | — |  |  |
```

## Qualitative / case study

```md
| Case | Selection rule | Expected observation | Actual result | What it shows | Failure or limitation |
| --- | --- | --- | --- | --- | --- |
|  | representative / hard / failure |  | — |  |  |
```

## Execution priority

```md
| Priority | Experiment | Claim defended | Cost | Depends on | Main text / appendix | Stop condition |
| --- | --- | --- | --- | --- | --- | --- |
| P0 |  |  | low/medium/high |  | main |  |
```

## LaTeX table skeleton

```latex
\newcommand{\emptycell}{\textemdash}
\begin{table}[t]
  \centering
  \caption{Comparison on [dataset] under [protocol]. [Metric] $\uparrow$: higher is better.}
  \begin{tabular}{lccc}
    \toprule
    Method & Metric 1 $\uparrow$ & Metric 2 $\downarrow$ & Metric 3 $\uparrow$ \\
    \midrule
    Baseline A & \emptycell & \emptycell & \emptycell \\
    Baseline B & \emptycell & \emptycell & \emptycell \\
    Ours       & \emptycell & \emptycell & \emptycell \\
    \bottomrule
  \end{tabular}
\end{table}
```

A caption for a pending table states the quantities and protocol and claims no outcome.
