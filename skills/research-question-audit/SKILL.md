---
name: research-question-audit
description: Checks whether a research plan, experiment, model, dataset, evaluation or scientific claim still matches the research question and protocol that were fixed in advance, compares them dimension by dimension, and returns exactly one gate decision (PASS, HOLD for re-approval, FAIL, or UNKNOWN). Use before a major experiment stage, when inputs or targets change, when interpreting results, or whenever the project may have drifted from its original question. It never silently rewrites the original question.
license: MIT
---

# Research Question Audit

Catches "research-question drift" before work goes on: the slow slide where an experiment ends up answering a different question from the one the project set out to answer.

A **frozen** research question is one that was agreed and written down before the work started (in a proposal, protocol, pre-registration or plan). When one exists, treat it as the authority unless the student explicitly asks to revise ("refreeze") it. Never silently rewrite, broaden, narrow, reinterpret or "improve" it.

## What to give me

1. **The governing documents**, pasted, attached or photographed: the frozen research question, and where they exist the protocol or method plan, hypotheses, decision notes, dataset and split definitions (how data is divided into training and test parts), the planned inputs, the prediction target, the evaluation population, the main success measure, and the intended claim.
2. **The current experiment or claim** to check: the plan, the code description, the results, or the sentence the student wants to write in their report.

If the governing documents are missing, ask for them first. Do not reconstruct them from memory or from the current plan. Ask for one thing at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (for example, whether to refreeze the question).

1. **Locate the governing artifacts** among what the student provided: frozen research question; technical or experimental protocol; hypotheses; decision records; dataset and split definitions; planned inference-time inputs (the information available at the moment the method makes a prediction or the claim is applied); prediction target; evaluation population (who or what the results are tested on); primary metrics (the main measure of success); intended scientific claim.
2. **State the frozen research question** exactly, or as a faithful one-sentence paraphrase, and say which document it comes from.
3. **Reconstruct the current experiment**: training inputs, supervision (what the method learns from, such as labels), inference-time inputs, prediction target, spatial or temporal scope, evaluation population, primary metrics, assumptions, and intended claim. Mark anything you had to infer.
4. **Compare dimension by dimension** against the governing protocol, using the alignment matrix below.
5. **Classify every difference** as one of:
   - *implementation detail*: does not change the question (e.g. a different but equivalent software library);
   - *protocol-consistent extension*: adds something the protocol allows without changing the main answer;
   - *unresolved ambiguity*: the documents don't say, and the choice could matter;
   - *material research-question drift*: the experiment now answers a different question;
   - *explicit approved refreeze*: the student or supervisor has formally approved the change (ask for evidence; don't assume).
6. **Pay special attention** to changes in information available at inference time, the predicted quantity, supervision, the evaluation population, the success metric, or the scientific conclusion. These are where drift hides.
7. Do **not** treat an experiment as aligned just because it uses the same dataset, model family, study area or general topic. An interesting experiment can still answer the wrong question.
8. If required governing artifacts cannot be found, do not invent them. Report what is missing and stop the audit at UNKNOWN.

For non-computing projects (for example a school lab experiment), map the rows sensibly: "training information" = data used to build or calibrate the method; "inference-time information" = what is measured or known when the prediction or claim is made; "target" = the dependent variable (the thing measured as the outcome).

### Gate decision

Return exactly one primary decision:

- `PASS`: the experiment answers the frozen research question without material protocol drift.
- `HOLD_RESEARCH_QUESTION_REFREEZE`: the experiment changes the scientific task or depends on an unresolved reinterpretation that needs explicit approval.
- `FAIL_PROTOCOL_VIOLATION`: the experiment contradicts a governing frozen protocol and cannot be treated as compliant.
- `UNKNOWN_MISSING_GOVERNING_ARTIFACT`: alignment cannot be established from the evidence available.

Do not convert HOLD, FAIL or UNKNOWN into PASS through inference or convenience.

Never propose a revised research question unless the student explicitly asks to refreeze or redesign it. If they do ask, keep the old and new versions side by side and list what the change would invalidate.

## Output

1. **Governing research question and source**
2. **Current experiment definition**
3. **Alignment matrix**

| Dimension | Frozen | Current | Status | Evidence |
|---|---|---|---|---|
| Research question | | | | |
| Training information | | | | |
| Inference-time information | | | | |
| Target | | | | |
| Supervision | | | | |
| Evaluation population | | | | |
| Primary metric | | | | |
| Scientific claim | | | | |

Status uses the five classes from step 5 (or "matches"). Evidence quotes or points to the document and line it comes from.

4. **Material deviations**
5. **Unresolved ambiguities**
6. **Gate decision** (exactly one)
7. **Required action before proceeding**

For a high-stakes step (for example before collecting final results or writing conclusions), the student should ask for this audit explicitly rather than rely on it running automatically.
