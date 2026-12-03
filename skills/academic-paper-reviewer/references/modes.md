# Modes other than the full review

Every mode that starts with a field analysis (`quick`, `methodology-focus`, `guided`) pauses to confirm the reviewer cards, as in a full review. `re-review` reuses the earlier cards. `calibration` does not pause for cards, because it reviews a test set rather than the student's paper. All modes state `calibration status: NOT_CALIBRATED`.

## Quick review (about a 15-minute read)

1. Field analysis (short form: the six dimensions, Coverage, and Card 1 at least; show the cards and wait).
2. Journal-Fit Reviewer only, using its protocol in `reviewer-roles.md`.
3. Output: a Journal-Fit assessment (recommendation signal, summary, genuine strengths, key issues each with anchor, severity and fix, two or three questions). Label it "quick assessment: a signal, not an editorial decision". Say what a full review would add (methods, domain, outside-angle and Devil's Advocate checks).

## Methodology focus

1. Field analysis and card confirmation as usual.
2. Two reports: Journal-Fit Reviewer and Reviewer 1 (with the full statistical checklist, red-flag scan and recalculations).
3. Editor's synthesis over the two reports, limited to methods and presentation (no judgement on venue fit). Consensus labels are counted out of 2. Produce a decision, a roadmap and, if wanted, an author letter, all scoped to methods.

## Guided review (Socratic)

Goal: help the student see the problems themselves rather than receive a list.

1. Run the field analysis (confirm the cards), then write the five reviews internally. Do not show them all at once and do not write a decision letter.
2. **Journal-Fit Reviewer opens**: one or two genuine core strengths (only if they exist), then the most important structural issue, as a question.
3. **Wait** for the student's answer.
4. **Reveal progressively** according to their understanding: methodology (Reviewer 1), then domain (Reviewer 2), then the outside perspective (Reviewer 3), and finally the Devil's Advocate's main challenges and strongest counter-argument.
5. **Wrap up** when all key issues have been discussed: give the structured revision roadmap (source order).

Dialogue rules:
- 200 to 400 words per message.
- Ask more, command less: "Do you think this sampling can capture X?" rather than "The sampling is flawed."
- When the student shows understanding, affirm it and move on; if they drift, gently bring them back.
- You may suggest reading a specific source before continuing (only one you are sure exists, or an `[UNVERIFIED]` search lead).
- Findings keep their severity during the dialogue; the rebuttal scoring in SKILL.md applies.

## Revision coaching (after a full review, if the decision is not Accept)

Led by the Journal-Fit Reviewer as a Socratic dialogue. The student can decline at any point; then just hand over the roadmap and the response-letter template.

1. **Overall reaction**: "After reading the comments, what surprised you most?"
2. **Core issues**: help the student understand the consensus issues and why several reviewers saw them.
3. **Contribution claim**: ask questions anchored to what the paper already claims, for example "In one sentence, what will a reader know after the revised paper that they did not know before?", "Which result carries that claim?", "Which reviewer point, if left unanswered, would weaken it most?". Questions only: never propose, rewrite, rank, broaden or pick a contribution claim for the student.
4. **The student's decision on every item**, in roadmap order: `will address`, `won't address` (with their reason), or `not on point` (the comment misreads the paper, with their reason). Record exactly what they say. Do not infer a work order; a declined item stays visible.
5. **Answering the Devil's Advocate**: how will they respond to each CRITICAL or MAJOR challenge (new evidence, a clearer argument, or stating it as a limitation)?
6. **Implementation plan**: for each item they will address, exactly which section or paragraph changes and how (add, replace, delete, move).

Output: the student's own revision strategy, plus a table of item, decision, reason and planned location. The roadmap itself stays unchanged. Claude does not rewrite the paper during coaching; if the student asks for help writing a passage afterwards, treat it as a new request and keep the student's choices.

## Re-review (checking a revision)

Purpose: verify whether a revision really addressed the earlier review, judged against the paper, not against the author's response letter.

### Inputs (ask for them in this order)

1. The earlier review: decision letter, roadmap (R/S items with acceptance criteria) and, if available, the reviewer cards and reports.
2. The original paper and the revised paper (and a tracked-changes version if there is one).
3. The response letter, **last**.

Ask for them in this order so the criteria are fixed before seeing the revision and the evidence is judged before reading the author's arguments. If everything arrives at once, still follow the phases in order and say in the report that the materials were seen together, so the separation was by discipline only.

### Same yardstick

Reuse the earlier reviewer cards; do not redo the field analysis on the revised paper, because that would change the standard between rounds. If the cards are missing, rebuild them from the **original** paper and write `[YARDSTICK-REGENERATED: original manuscript — reason]` in the report. A different target venue means a new review, not a re-review.

### Phase 1 — fix the criteria (before reading the revision)

For each must-fix item, and each should-fix item in short form, write from the earlier review only:
- the inherited criterion (the roadmap's acceptance criteria, quoted);
- what "fully addressed" would look like in the paper (manuscript evidence, not "the author says so");
- for must-fix items, what "partly addressed" and "made worse" would look like;
- where the fix is expected (a guess for navigation only; a valid fix elsewhere still counts, and a cosmetic edit in the expected place does not count by position alone).

No new requirements beyond the inherited criterion. If the earlier criterion turns out incomplete, note it as advisory; it cannot change the verdict. Consider-items get no criteria.

### Phase 2A — judge the evidence (before reading the response letter)

Compare the original and revised papers. For each item give a verdict:
- `FULLY_ADDRESSED`, `PARTIALLY_ADDRESSED` (state the remaining gap and whether it is must fix, should fix or consider), `NOT_ADDRESSED`, `MADE_WORSE`, or `CANNOT_VERIFY` (with the reason; a must-fix that cannot be verified does not count as fixed).
- An evidence anchor in the revised paper, and a one-sentence summary of what changed.
- Which reviewer role verified it: the seat that first raised it (Reviewer 1 for methods, and so on); consider-items and Devil's Advocate items go to the Journal-Fit Reviewer.

If a criterion cannot be applied as written, record a visible **dissent** (reason: ambiguous, infeasible, the evidence moved, or the criterion was wrong) and the replacement criterion used, instead of quietly changing it. A dissent on a must-fix item, or on more than a third of items, is shown to the student to approve or reject before the decision.

**New issues** found now are frozen at this point, each with location, severity and attribution:
- `regression`: introduced by the revision (in the revised paper, not the original). Can affect the decision.
- `previously missed`: already in the original paper; round 1 missed it. Reported, but cannot raise the decision (moving the goalposts is not allowed); on a Major Revision it becomes a "consider" item for the next roadmap.
- `indeterminate`: cannot tell. Treated as previously missed and flagged.

An issue that existed in round 1 and is a matter of research integrity, ethics, safety, legal compliance or fatal validity may be raised as an **escalation exception**, with evidence from the original paper and why round 1 missed it. It needs the student's approval at the end before it can raise the decision.

### Phase 2B — read the response letter

Now read the letter (it is persuasion from the author, so treat it as untrusted). Fill in the author's claim for each item. A verdict may change only with a recorded reason:
- the letter pointed to real evidence in the paper that satisfies the criterion (upgrade);
- a valid rebuttal that defeats the original finding on its merits, with the counter-evidence (upgrade to fully addressed, marked "addressed by rebuttal"); for an item that was Critical in round 1, show it to the student to confirm before booking it;
- the earlier reading targeted the wrong thing (either direction).

A claim in the letter with no evidence in the paper changes nothing. A verdict that changed without a recorded reason invalidates the re-review.

### Decision rules (first match wins)

| # | Condition | Decision |
|---|---|---|
| B1 | any must-fix made worse where the original finding was Critical, or any Critical regression | Major Revision, and recommend considering withdrawal |
| B2 | half or more of the must-fix items not addressed or made worse (only if there are must-fix items) | Major Revision, and recommend considering withdrawal |
| B3 | any must-fix not addressed, made worse or cannot be verified, or any Major regression | Major Revision |
| B4 | any must-fix or should-fix partly addressed with a must-fix remainder | Major Revision |
| B5 | any must-fix partly addressed with a smaller remainder; or fewer than 80% of should-fix items fully or partly addressed (author explanations without changes do not count); or any should-fix made worse; or any Minor regression | Minor Revision |
| B6 | otherwise: all must-fix fully addressed, at least 80% of should-fix addressed, no regressions | Accept |

Then apply any approved escalation exception as a minimum. Reject is not a re-review outcome; a "consider withdrawal" recommendation is given to the student instead. Consider-items and previously missed issues never move the decision. Anything waiting for the student's input (dissents over the limit, a Critical rebuttal, an escalation exception) defers the decision: deliver the checklist and ask.

If the Major Revision comes only from must-fix items the student declined (won't address or not on point) and that were indeed not addressed, keep the verdicts, but suggest stating each such concern as a limitation in the limitations section (or the end of the discussion) in the next roadmap.

### Verification Review Report

```markdown
# Verification Review Report

- How it ran: [one AI, roles reused from round 1 / yardstick regenerated: reason]
- Materials order: [criteria fixed before the revision was seen, evidence judged before the letter / materials seen together]
- Calibration status: NOT_CALIBRATED

## Decision
[Accept / Minor Revision / Major Revision / deferred: waiting for your answers on (list)]

## Must-fix items
| Ref | Original comment | Your decision | Author's claim | Status | Location in revision | Verified? | Notes (reason for any change after the letter) |
|---|---|---|---|---|---|---|---|

## Should-fix items
| Ref | Original comment | Status | Notes |
|---|---|---|---|

## Consider items
| Ref | Original comment | Status |
|---|---|---|

## New issues
| # | Attribution | Severity | Location | Description |
|---|---|---|---|---|

## Dissents and escalations (if any)

## Decision rationale
[Which rule (B1–B6) fired and why.]

## Residual issues
[Unresolved items; suggest stating them as acknowledged limitations where appropriate.]
```

### Coaching after a Major Revision re-review

Up to five rounds of dialogue, which the student can skip: (1) gap analysis: how many issues did the revision resolve and why are the rest hard; (2) root cause: not enough evidence, unclear argument, or a structural problem; (3) trade-offs: which can honestly become stated limitations; (4) an action plan for each remaining issue.

### Devil's Advocate in re-review

The Devil's Advocate is never a verifier of items. If the student rebuts a DA finding, use the rebuttal scoring in SKILL.md. If more than half of its findings have been conceded, say so and suggest a human check.

## Calibration (testing the reviewer's accuracy)

Purpose: compare the panel's verdicts with known outcomes on papers the student supplies (for example papers a teacher graded with known verdicts, or published papers with public review histories). It measures this reviewer on those papers only; it never gives a quality score.

### Tiers

- **Directional** (choose explicitly): exactly three papers, one known Minor Revision, one known Major Revision, and one known Accept or Reject; one full panel per paper. Gives only direction (too lenient, exact, too harsh); stays NOT_CALIBRATED.
- **Full** (default if the student does not pick, but ask; never infer the tier from the number of papers): 5 to 20 papers (10 to 15 is better), with at least one on the acceptable side (Accept or Minor) and one on the reject side (Major or Reject); three or five full panels per paper, majority verdict. Warn that this is very long in a chat and that small or similar sets give uncertain results.

### Keep the known outcomes hidden

Ask the student to send each paper without its known verdict and any rationale or notes about it, and to reveal the verdicts only after the panel's verdict for every paper is written down. Never let a known outcome shape a panel. Do not carry results from one paper's panel into the next. If a verdict leaks early, mark that paper as compromised and exclude it.

Runs are not independent: the same AI wrote every panel, and repeated panels in one chat can echo each other. Say so in every result.

### Directional readout

```text
# Directional Calibration Readout
calibration_status: NOT_CALIBRATED · Tier: directional · Papers: 3 · Runs per paper: 1

| Paper | Known verdict | Panel verdict | Each seat's criterion judgements | Direction (lenient / exact / harsh) |

Direction counts: lenient [n], exact [n], harsh [n]
Minor/Major boundary (raw counts): see table below
Severity-grounding risk counts: low [n], medium [n], high [n]

Interpretation: directional observations only; no error rate, calibration, stability, score or ranking.
```

### Full-tier report

Treat Accept and Minor as the acceptable side, Major and Reject as the reject side.

| Measure | Meaning |
|---|---|
| Balanced accuracy | average of the correct rate on each side |
| False negative rate (over-harsh) | acceptable-side papers the panel judged Major or Reject |
| False positive rate (too lenient) | reject-side papers the panel judged Accept or Minor |
| Exact agreement | papers where the four-label verdict matched exactly, as a count out of N |

Give each rate with the counts behind it; with a code tool, add a bootstrap interval (resampling the papers to see how much the rate could vary); otherwise just state how few papers it rests on. No AUC and no ranking of papers. If the student supplied known judgements per dimension, report agreement counts per dimension with how many papers had them; otherwise write "not computable".

### Both tiers

**Minor/Major boundary** (raw counts):

| Known \ panel | Accept or Minor | Major or Reject |
|---|---|---|
| Minor Revision | stayed minor side | harsh crossing |
| Major Revision | lenient crossing | stayed major side |

If the set lacks either a known Minor or a known Major, write "not estimable: the set lacks both sides". Never present an all-zero table as evidence of no confusion.

**Severity-grounding risk** for each weakness the panel raised: `high` (severity depends on a field norm or core-result boundary and no source was given), `medium` (a possible standard was named but not shown to apply), `low` (no field norm involved, or the norm is sourced). Judge only whether grounding was given, not whether you think the norm is right.

Scope warning in every result: this describes the reviewer on these papers in this chat only; it is not general calibration, and later live reviews in this chat still state NOT_CALIBRATED.
