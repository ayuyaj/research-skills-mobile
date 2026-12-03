# Evidence design

Use this to design an evidence package without inventing results.

## Evidence principle

Start from the scientific question and the competing explanations, then choose the observation that can tell them apart. Keep the intended ability separate from the convenient metric: a score can improve through a shortcut while the real failure stays. A diagnostic test, a counterexample, a scaling trend or a controlled comparison can tell you more than another module ablation. Each experiment should answer a relevant question such as:

- Does the method solve the stated problem?
- Why does the mechanism work?
- Is the comparison fair and current?
- Does the result generalise across settings?
- What fails, when and why (only when it matters for the claimed scope and is grounded in an observation or plausible mechanism)?
- Can the work be reproduced or checked?
- Does the evidence match the venue's expectations?

## What different areas expect

These are candidate kinds of evidence, not compulsory packages. Pick only what the contribution, the actual claim or a verified venue rule needs.

| Area | Typical evidence |
| --- | --- |
| AI / machine learning | Strong close baselines, simple baselines, ablations, several random seeds and statistics, compute, hyperparameters, robustness, scaling, diagnostic analysis |
| Computer vision / multimedia / graphics | Visual comparisons, qualitative failure cases, per-category or hard-case analysis, fair image/video settings, user or perceptual studies when needed |
| Natural language processing | Data quality, annotator agreement, leakage checks (test data accidentally seen in training), validity of automatic and human evaluation, error categories, ethics, task assumptions |
| Databases / data mining / information retrieval | Realistic workloads, scale, latency, throughput, memory, ranking metrics, indexing or pipeline cost, ablations, deployment limits |
| Systems / networks / architecture / storage | A real bottleneck, implementation detail, end-to-end results, microbenchmarks, sensitivity, overhead, workload variation, operating limits |
| Security / cryptography | Threat model, attacker abilities, adaptive attacks, bypass tests, guarantees, false positives and negatives, disclosure, ethics |
| Human-computer interaction | Research questions, participants, procedure, tasks, measures, statistics, qualitative coding, triangulation, ethics, scope of claims |
| Software engineering / programming languages / formal methods | Tool benchmarks, real programs, formal statements, proof sketches, soundness/completeness trade-offs, threats to validity |
| Theory | Formal model, theorem statement, proof roadmap, examples, how upper and lower bounds relate, known barriers and open problems |

## Baseline matrix

Use for comparative studies (a formal or non-comparative question doesn't need one):

```text
Baseline:
Why included:
Source / citation needed:
Implementation source:
Fairness constraints (same data, budget, tuning effort):
Metric:
Can run? yes / no / unknown
If missing, reason:
```

Baseline types: closest prior method; current strong method; simple sanity baseline; ablated version of the student's method; human, oracle, random, heuristic or classical baseline when meaningful; deployed or default system for systems, HCI and security work.

## Ablation logic

```text
Component or assumption:
Why it matters:
Replacement or removal:
Observation or metric:
How the possible outcomes change the explanation or next decision:
```

Useful ablations: remove a module; replace a specialised part with a generic one; vary a key hyperparameter; change data scale, workload or domain; test hard or failure cases (only when they settle a claim and follow an observed issue or plausible mechanism, or meet a verified venue rule); analyse compute, memory, latency or cost.

## New benchmark or dataset

```text
Task definition:
Data source:
Annotation or generation process:
Splits:
Metrics:
Baseline suite:
Leakage checks:
Difficulty and diversity:
Human or expert validation:
License and ethics:
Maintenance plan:
```

Judge a benchmark paper as a benchmark, not as a method: it is not weak just because it has no new method. Do not invent adoption claims.

## Minimum convincing package

The smallest sufficient package for the actual claims:

1. A fair comparison against relevant close and strong baselines, when the paper makes comparative claims.
2. Mechanism evidence (ablation, analysis or proof), when the claim depends on that mechanism.
3. Robustness, generalisation, stress or failure analysis, only when it settles a specific claim or decision, or meets a verified venue rule.
4. Reproducibility details for the method, protocol or proof.

For each test, say which claim it resolves, why current evidence is not enough, and how different outcomes would change the interpretation. Keep a proposed mechanism, a planned comparison and a completed finding clearly separate.

## Run specification (for iteration mode)

| Item | What it must say |
| --- | --- |
| Scientific question | The competing explanations and the observation that would separate them. A candidate is a hypothesis, not a predicted success. |
| Comparison | Baseline and candidate versions, controlled inputs and resources, metric meaning and direction, constraints, and the rule for deciding whether a difference matters. Include repeats or uncertainty when they could change the decision. |
| Executable specification | Run conditions, command and arguments (from the student's real code), data and split, seed, output location, resource estimate. A missing command or dataset is a dependency, never an excuse to invent results. |
| Evidence | Where the measurements, configurations, logs and failures will be found. |
| Budget and stop | Allowance per run, stopping conditions, remaining resources. Count failed runs and retries too. |
