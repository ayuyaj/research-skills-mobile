# Common comparison dimensions

When organizing several papers, prefer stable, reusable comparison dimensions. Do not mechanically fill in every dimension; keep only those that really distinguish the papers on the current topic. The examples lean towards AI research (the original focus); swap in equivalents for other fields.

## Problem setting

- What is the task goal?
- What are the inputs and outputs?
- What are the constraints?
- Does it target an open world, long context, multi-step (multi-hop) reasoning, or safety constraints?

## Method design

- Core modelling idea.
- Whether retrieval (looking things up), planning, tool use or external memory is involved.
- Training approach: supervised fine-tuning, preference optimization, reinforcement learning, or methods applied only at inference time (when the model is used, without retraining).
- Inference-time mechanisms: self-consistency (sampling several answers and taking the most common), tree search, reflection, tool calls, retrieval augmentation.

## Data and evaluation

- Which benchmarks or datasets are used.
- Whether the metrics really match the task goal.
- Whether there is cross-dataset generalization, ablation (removing parts of a method to see what each part contributes), or error analysis.
- Whether cost, latency (delay), safety or robustness are considered.

## Research value

- Is the contribution a new method, a dataset, an evaluation, or system engineering integration?
- What exactly does it improve over existing methods?
- Do the conclusions transfer to other settings?

## Limitations

- Over-reliance on a particular model, data source or tool ecosystem.
- Sensitivity to prompts, hyperparameters (settings chosen before training) or engineering details.
- Evidence concentrated on a few benchmarks.
- Lack of failure cases or boundary analysis.
