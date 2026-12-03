---
name: experiment-log-summarizer
description: Summarizes experiment logs, results, parameter changes and notes (especially machine learning training runs) into a structured research record that separates evidence from speculation, with error analysis, a best-configuration recap and a short weekly-update abstract. Use when the student pastes or attaches training logs, evaluation results, settings tables, lab notes or results from several runs and wants a grounded summary.
license: MIT
---

# Experiment Log Summarizer

Turns scattered experiment logs, setting changes, results and failure notes into a clear research record that the student can look back on. The key habit it teaches: keep what the evidence shows apart from guesses about why.

## What to give me

- Logs or results: pasted text, a screenshot or photo of a terminal, notebook or table, or an attached file.
- What was changed between runs (settings, data, model, procedure), if it is not obvious from the logs.
- Optionally, the student's own notes and what the experiment was meant to show.

It works for machine learning training runs (the original focus) and also for other experiments with several runs and recorded results, such as a science lab. If the goal of the experiment is unclear, ask about that first, one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide what to try next.

1. **Split the input.** Break it into experiment rounds (runs), configuration (the settings used), results and notes. A small table of run / what changed / key result helps.
2. **Summarize the main findings** using the experiment summary template in [references/templates.md](references/templates.md).
3. **Analyze failures** with the error analysis template in the same file whenever a run failed, a metric dropped unexpectedly, or the student asks why something happened.
4. **Write the full summary, then the weekly-update abstract** (a short paragraph the student could send to a teacher or supervisor).

### Handling the input

- **Incomplete logs:** organize the facts that can be confirmed first, then list what is missing.
- **Repeated runs of the same setup:** summarize the stable trend. Do not be misled by a single run's random fluctuation (noise).
- **Calculations:** if a code or analysis tool is available, use it for averages, differences or spreads across runs; otherwise work them out step by step and show the working. Never invent a number that is not in the input.

### Evidence rules

- Clearly separate:
  - **Evidence:** logs, metrics, settings tables, things the student stated explicitly.
  - **Speculation:** explanations of why results went up or down, suspected bugs, guesses about overfitting (a model memorizing its training data instead of learning a general pattern).
- "Result changes" only include changes backed by numbers, logs or explicit records.
- "Possible causes" must be labelled as speculation, never dressed up as verified conclusions.
- Do not dismiss a failed experiment as simply "didn't work". Say whether it failed because the hypothesis was wrong, the implementation had a problem, the data had a problem, or the evaluation had a problem.
- If a cause has no direct evidence, do not state it as certain.
- Prefer the smallest action that could verify a suspicion over vague advice like "keep tuning the settings".
- Do not present the "current best configuration" as a final conclusion. If the logs cover only part of the process, say the conclusions are provisional.

## Output

The full summary follows the experiment summary template in [references/templates.md](references/templates.md):

```markdown
# Experiment Summary

## Input coverage
## Goal of this experiment
## What was changed
## Result changes
## Evidence
## Possible causes (speculation)
## Current best configuration
## Failed experiments
## Next steps
## Weekly-update abstract
```

Add the error analysis section (also in the references file) after "Failed experiments" when failures need diagnosing. Keep the weekly-update abstract to 3–5 sentences: goal, what changed, the key evidenced result, the main open question, and the next step.
