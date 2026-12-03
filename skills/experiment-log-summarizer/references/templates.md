# Templates

## Experiment summary template

Always use this.

```markdown
# Experiment Summary

## Input coverage
- Logs covered:
- Metrics covered:
- Settings covered:
- Student's notes:

## Goal of this experiment

## What was changed
- Configuration changes:
- Data changes:
- Model changes:
- Training or inference procedure changes (inference: using the trained model to make predictions):

## Result changes
- Main metric changes:
- Secondary metric changes:
- Compared with the previous round:

## Evidence
- Direct evidence 1:
- Direct evidence 2:

## Possible causes (speculation)
- Speculation 1:
- Speculation 2:

## Current best configuration
- Configuration:
- Best result:
- Why it is considered best for now:

## Failed experiments
- What failed:
- How it failed:
- Most likely cause:
- Worth continuing? yes / no, and why

## Next steps
- Actions that can be checked right away:
- Actions that need more time:

## Weekly-update abstract
```

Reminders:
- Do not write the "current best configuration" as a final conclusion.
- If the logs cover only part of the process, say clearly that the conclusions are provisional.

## Error analysis template

Use when failure causes, error patterns or follow-up checks need to be worked out.

```markdown
## Error analysis

### Symptom
- Observed problem:

### Known evidence
- Metrics or logs:
- Conditions under which it happens again:

### Possible causes
- Model level:
- Data level:
- Training level:
- Evaluation level:
- Implementation (code) level:

### Checks still needed
- Smallest experiment that could confirm or rule out the cause:
- Logs or intermediate outputs to inspect:

### Confidence in the current judgement
- High / medium / low
- Reason:
```

Reminders:
- If a cause has no direct evidence, do not state it as certain.
- Propose the smallest verifiable action first, rather than a vague "keep tuning".
