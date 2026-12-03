---
name: rebuttal-skill
description: Plans a rebuttal under time pressure. First checks what the venue allows regarding generative-AI help, then triages reviewer comments, ranks the extra experiments or analyses reviewers ask for by impact and cost so the most decisive ones fit the rebuttal window, and prepares response material with clearly marked placeholders where evidence is still missing. Use when the student faces a rebuttal or revision deadline with reviewers asking for more experiments, analyses or comparisons.
license: CC0-1.0
---

# Rebuttal Experiment Planner

Helps a student decide which extra experiments or analyses to run before a rebuttal deadline, in what order, and how to write the response so the results can drop in as soon as they arrive. It starts by checking the rules on using AI tools, because some venues restrict it.

## What to give me

- The reviews, pasted or attached.
- The venue (journal, conference, competition) and the rebuttal or revision deadline.
- What resources are available: time per day, equipment or computing, data, help from others.
- Optionally the manuscript, or the parts the comments refer to.

Ask for missing items one at a time, starting with the venue, because the AI-policy check comes first.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices: which experiments to run, and what to argue.

### Step 0: AI-policy gate

Many journals and conferences have rules on generative AI (tools like this one). Rules differ for writing the paper, writing the rebuttal, and reviewing.

1. If web search is available in this chat, look up the venue's current policy on generative AI for authors and for rebuttals. Otherwise ask the student to find and paste it (usually in the author guidelines or call for papers).
2. Summarise what is allowed: for example, language polishing only; drafting allowed with disclosure; no AI-written text; reviews must not be uploaded to AI tools (some venues treat reviews as confidential).
3. **Adapt the help to the policy.** If uploading reviews is not allowed, stop and say so; work only from the student's own summary of the comments, or help with general planning. If AI-written text is not allowed, give plans, outlines and feedback, and let the student write the wording. If disclosure is required, remind the student and suggest a disclosure sentence.
4. If the policy cannot be found, say so, recommend asking the editor or programme chair, and proceed in the most cautious way: planning and feedback rather than finished text.

### Step 1: Triage

1. Split every review into single comments with IDs (R1.1, R1.2, R2.1 ...).
2. For each, record: what is asked, type (new experiment, new analysis of existing data, comparison with another method, clarification, writing, out of scope), severity (Major, Minor), and whether other reviewers raise the same point.
3. Mark the **decisive comments**: the ones most likely to change a reviewer's score or the editor's decision. Usually: concerns about correctness, missing key comparisons, and points raised by several reviewers or by the editor.

### Step 2: Experiment plan by priority

For every comment that needs new evidence, define the experiment precisely:
- **Question it answers** (in the reviewer's terms)
- **What to run**: conditions, data, comparison, measurement
- **Expected outcome and what each possible outcome would mean** for the response (supports the claim, weakens it, inconclusive)
- **Cost**: time and resources, as a best estimate from the student
- **Risk**: could it fail to finish, or give a result that hurts the paper?

Then rank with an impact versus cost grid:

| | Low cost | High cost |
|---|---|---|
| **High impact** | Priority 1: do first | Priority 2: do if time allows, start early |
| **Low impact** | Priority 3: quick wins, batch them | Priority 4: answer with argument instead |

Build a **timeline** from today to the deadline: Priority 1 first, long-running Priority 2 jobs started early in parallel, and a buffer of at least 20% of the time for writing and checking. Leave the last day free of experiments. Show it as a day-by-day table.

For Priority 4 items, plan an evidence-based argument instead (why the experiment is out of scope, an existing result that already answers it, or a smaller proxy experiment).

If a code or analysis tool is available, it can help with quick analyses of data the student pastes; otherwise give the student step-by-step instructions or code to run elsewhere (for example in Google Colab from a phone browser).

### Step 3: Response material with placeholders

Prepare responses now so writing does not wait for results:

1. For each comment, a draft response in this structure: direct answer, evidence, location of change.
2. Where a result is still missing, insert a **placeholder** that states exactly what goes there:
   `[PENDING E2: accuracy of our method vs baseline B on dataset D, mean ± SD over 3 runs]`
3. Write **two versions** of sentences that depend on the outcome: one if the result supports the claim, one if it does not. The student keeps the one that matches reality. Never write as if a result is known before it is.
4. Keep a **placeholder register**: ID, comment, what is needed, experiment, status, filled in yes or no.
5. Prepare result tables with empty cells in the final format, so numbers can be pasted straight in.

If the venue's policy only allows planning help (Step 0), give outlines and key points instead of full sentences.

### Step 4: Fill and finalise

When the student brings back results:
1. Check the result against the planned question: does it actually answer the reviewer? Is the comparison fair? Are the numbers consistent with the paper?
2. Choose the matching sentence version and fill the placeholder. Report honestly if a result is negative or mixed, and suggest how to present it (for example as a stated limitation).
3. Final check:
   - [ ] No placeholders left (search for "PENDING")
   - [ ] Every comment ID answered
   - [ ] Every number traceable to a result the student actually obtained
   - [ ] Within the length limit (count shown)
   - [ ] AI-use disclosure added if required

Never invent results, statistics or citations. If something cannot be verified in the chat, mark it for the student to check.

## Output

1. **Policy summary**: what the venue allows, and how this session will work within it.
2. **Triage table**: ID, request, type, severity, shared, decisive yes or no.
3. **Experiment plan**: one card per experiment (question, what to run, outcomes and meaning, cost, risk), the impact versus cost grid, and the day-by-day timeline.
4. **Draft responses** with placeholders and outcome-dependent versions.
5. **Placeholder register** and empty result tables.
6. After results: the finalised response and the final check.

## Limits of the phone version

- Experiments are planned, not run. The student runs them in their lab or in a browser-based tool and brings back the results.
- The venue's AI policy can only be looked up when web search is on in the chat; otherwise the student must paste it.
