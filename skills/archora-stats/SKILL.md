---
name: archora-stats
description: Detects statistical errors, logical fallacies and methodological problems in research content, such as p-hacking, mixing up correlation and causation, samples that are too small, uncorrected multiple comparisons and overgeneralization, and rates each issue by severity. Use when the student asks to check the statistics in a report, article or project, audit quantitative claims, check a method, or find logical errors. Gives a short result for purely theoretical content; most useful once real data or numbers are present.
license: MIT
---

# Statistical Validator

Checks the numbers and reasoning in a piece of research (the student's own project, a classmate's, or a published article) and points out statistical mistakes and weak arguments, each with a severity rating and a concrete fix.

## What to give me

- The research content: a lab report, project write-up, article, results section or abstract. Paste it, attach a PDF or document, or photograph the pages (tables and graphs included).
- If possible, how the data was collected (who or what was measured, how many, how they were chosen). This often decides whether something is a real problem.

If key information is missing (for example, the sample size), ask for it, one question at a time. If the student can't supply it, note it as an open question rather than assuming.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide which fixes to make first.

1. **Read everything.** Note each quantitative claim: numbers, percentages, averages, p-values (the probability of getting a result at least this extreme if there were really no effect), correlations, "significant" differences, and any claim that one thing causes another.
2. **Decide if there is anything to check.** If the content is purely theoretical or conceptual, say so plainly and give the proactive checklist (see Output). Do **not** invent problems that aren't there.
3. **Check each claim against the fallacy types** below. For each possible issue, quote the exact claim, explain the problem in plain language, and decide whether it is really a problem given what the student told you.
4. **Rate severity** HIGH / MEDIUM / LOW (see below).
5. **Suggest a concrete fix** for each issue: an extra analysis, a reworded claim, a control to add, a limitation to state.
6. **Summarize** with an overall assessment and the order in which to fix things (highest severity first).

If a code or analysis tool is available and the student has supplied raw data, you may use it to recheck a calculation (for example, recompute a mean or a correction); otherwise work it out step by step and show the working. Never make up data, sample sizes or test results. If a judgement depends on information that isn't there, say what is missing.

### Fallacy types detected

| Type | What it means |
|------|---------------|
| `P_HACKING` | Selective reporting, changing the hypothesis after seeing the data, or stopping data collection as soon as p < 0.05 |
| `CORRELATION_CAUSATION` | Claiming cause and effect from data that only shows two things move together |
| `SMALL_SAMPLE` | Too few cases (people, plants, trials) to support the size of effect being claimed |
| `MULTIPLE_COMPARISONS` | Running many tests without adjusting for it (e.g. Bonferroni correction: divide the 0.05 threshold by the number of tests; or FDR, false discovery rate, control), so some "significant" results are likely flukes |
| `OVERGENERALIZATION` | Applying results from one specific group (e.g. one class) to a much wider population |
| `CIRCULAR_REASONING` | The conclusion is already assumed in the argument meant to prove it |
| `CHERRY_PICKING` | Showing only the evidence that supports the claim |
| `EFFECT_SIZE_MISSING` | Reporting that a result is "statistically significant" without saying how big or practically important the effect is (effect size, e.g. a difference in means or Cohen's d) |
| `CONFOUND` | A third factor that could explain the result has not been controlled for (a confounder: something linked to both the cause and the effect) |

### Severity levels

- 🔴 **HIGH**: fatal flaw; invalidates the finding.
- 🟡 **MEDIUM**: significant concern; the finding is weakened.
- 🟢 **LOW**: minor issue; can be dealt with in the discussion or limitations.

## Output

### When issues are found

```markdown
# 📐 Statistical Validation

> Found **3 issue(s)** requiring attention.

## Issues

### 🔴 HIGH — P_HACKING

**Source:** [where in the content: section, page, paragraph or table]
**Claim:** "[exact statistical claim, quoted]"
**Issue:** [specific explanation of the problem]
**Suggestion:** [concrete fix]

---

### 🟡 MEDIUM — CORRELATION_CAUSATION
...

## Summary
[Overall assessment + priority order for fixes]
```

### When no issues are found

```markdown
# 📐 Statistical Validation

> ✅ No statistical issues detected.

## Assessment
[Explanation, e.g. "This content is theoretical/conceptual and contains no quantitative claims to validate."]

## Proactive Checklist
When empirical data is added, watch for:
- [ ] [Domain-specific statistical concern 1]
- [ ] [Domain-specific statistical concern 2]
```

### When the content has no statistics

If the content is purely theoretical or conceptual, say so explicitly and give a proactive checklist suited to the subject (for example, for a planned plant-growth experiment: enough plants per group, random assignment to groups, same soil and watering, report the size of the difference, not only whether it is "significant"). Do not generate phantom issues.
