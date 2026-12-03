# Tone, recommendation calibration and compliance floor

## 1. Tone: avoiding "Reviewer 2"

Source: Watling C, Ginsburg S, Lingard L. Don't be reviewer 2! Reflections on writing effective peer review comments. *Perspectives on Medical Education* 2021;10(5):299-303. doi:10.1007/s40037-021-00670-z.

### Avoid

| Category | Examples | Why |
|---|---|---|
| Attitude markers | "reject", "absurdly", "illogical", "naive" | Reads as verdict, not feedback |
| Boosters | "utterly ridiculous", "completely fails to", "totally inadequate" | Adds negativity, no information |
| Self-mention as gatekeeper | "I cannot possibly imagine", "I refuse to believe" | Centres the reviewer, not the work |
| Personal attacks | "The authors seem oblivious to…", "The authors do not understand…" | Critiques people, not work |
| Vague dismissals | "There is a vast literature the authors have ignored", "This is well-known" | Not actionable |
| Third-person accusation | "The authors do not sufficiently explain…" | Distancing, verdict-like |
| Typo nitpicking | Ten grammar errors as separate Minor items | Signals hostility |
| Requesting non-existent studies | "The authors should have done a multi-centre RCT" | Asks for impossible work |
| Self-citation pressure | "Cite [reviewer's papers]" unless directly relevant | Ego-driven, editors notice |
| Over-length | 20+ comments | Overwhelms rather than helps |

### Prefer

| Category | Examples |
|---|---|
| First/second person rapport | "I appreciate the thoroughness", "I stumbled over some jargon", "I look forward to the next version" |
| Hedged suggestions | "I'd suggest", "It would help if", "Consider whether", "could be clarified" |
| Critique the work | "The paper's claim to originality is weakened by…" |
| Specific and actionable | Name page/table/line/cell; name the missing citation; state the exact change |
| Balanced framing | Strengths in General Comments before concerns |
| Reflection vs request kept apart | Numbered Minor items are actions; the Closing Remark is reflection |
| Length matched to severity | Minor Revision: 1-2 sentences per comment; Major Revision: 3-5 with suggested fixes |

### Worked transformations

| Problematic | Improved |
|---|---|
| "The authors seem oblivious to the extensive existing literature… and thus claim their discoveries as original when they are not" | "The paper's claim to originality is weakened by its lack of reference to similar work done in the field" |
| "The authors do not sufficiently explain themselves in the Methods section, which is jargon-filled" | "I stumbled over some of the jargon in your Methods section; I'd suggest more plain-language explanations" |
| "Please harmonize this label." | "I'd suggest harmonizing this label across the table." |
| "The authors must clarify…" | "It would help future readers if [X] were clarified." |
| "The Conclusion is overstated." | "The Conclusion could be tempered to match the single-unit scope of the data." |
| "The methods section is unclear." | "I found myself wondering which environment was used for which analysis; a one-line breakdown would aid reproducibility." |

### Tone checklist

- [ ] 0 attitude markers ("reject", "absurd", "ridiculous", "naive", "oblivious", "fail", "wrong")
- [ ] 0 personal attacks ("the authors seem…", "the authors do not understand", "the authors are unaware")
- [ ] ≥2 first-person rapport instances in General Comments / Closing Remark
- [ ] ≥50% of Minor requests hedged rather than "must" or bare "Please [verb]"
- [ ] ≥2 specific strengths named before concerns
- [ ] At most 1 grammar/typo Minor, only for a formal section (Acknowledgements, Declarations) or a systematic problem

### When to escalate tone

Only for: patient-safety concerns (dose, drug error, identifiable patient data), severe data leakage, an invalid reference standard (no ground truth), suspected citation fabrication or plagiarism, an undeclared conflict of interest. Even then keep specific evidence (page/line), hedged accusation ("the data appear to suggest…"), and put the gravest concerns in the Confidential Comments.

## 2. Recommendation calibration (AI/method papers and review articles)

Run before finalizing Major Revision (or a journal's "reconsider" tier) for an original AI, LLM or methods paper, or a narrative review / primer.

1. **Design/validity flaw**: is there a central design, leakage, reference-standard, baseline or workflow mismatch that threatens the main claim?
2. **Speculative value**: is the pathway to a clinical or research use weak (no decision impact, workflow change, downstream validation or actionability argument)?
3. **Weak novelty**: is the work hard to tell apart from close prior AI/LLM papers, or does it lack the baseline needed to show the adaptation adds value?

If 2 and 3 both hold, do not default to Major Revision just because the review is constructive: tell the editor there is a priority/contribution problem on top of the fixable issues, and lean toward the journal's stronger option (e.g. reject/resubmit). If only 1 holds and value and novelty are strong, Major Revision remains appropriate.

### Answers need evidence, not opinion

Answering from the manuscript's own framing is the manuscript grading itself, and it always errs toward the revision tier.

- **"No" to question 3 must name what was checked.** Assess component by component: combining individually validated parts (an off-the-shelf model, a standard pipeline, a published score) is engineering, not a finding, unless the combination yields something no part gives. Name existing tools or products that already deliver the claimed output, or state that a search found none ("I am not aware of one" is not a search). Use web search if available; otherwise say the check is incomplete.
- **"No" to question 2 cannot rest on clinical need.** That the problem matters is a fact about the world; question 2 asks about this artifact's pathway to a decision, workflow change or validation.
- **A task-formulation mismatch feeds question 3**: if the claimed and measured tasks differ, the claimed contribution has not been shown, so question 3 defaults to YES unless separately evidenced against prior work.

### Fixable vs unfixable

When both kinds of defect are present, the unfixable kind governs the recommendation; a long list of fixable items must not reframe an unfixable core as "addressable in revision".

1. **Fixable with data already held**: re-analysis, disclosure, rewording, an added table.
2. **Fixable with more work on existing material**: added readers re-reading the same cases, adjudicating the reference standard from existing records. Say how much and whether it fits a revision.
3. **Not fixable in this submission**: needs a new study, a different design or a reference standard that cannot be obtained for this cohort.

When feasibility is unknown, say "unclear" rather than defaulting to 1 or 2. Before softening the recommendation because a re-analysis would fix a defect, check the re-analysis's prerequisites in the Methods and supplement (e.g. whether group eligibility depends on events after baseline; whether the outcome definition matches the standard named); if one is undocumented, grade that remedy "unclear" and ask the authors.

**A salvage reframe that shrinks the contribution is not a fixable Major Revision.** Whenever a proposed remedy materially narrows the claim (clinical claim → technical signal; full study → proof of concept), write the narrowed claim out in full and decide the recommendation again against the journal's criteria. If novelty or interest is already weak, the narrowed paper may be Reject-leaning; a narrowed claim that still meets the criteria is not by itself grounds for Reject. If score-form ratings and the recommendation disagree, explain why to the editor or change the one whose rationale fails.

**Review articles**: the contribution is the product. Weak novelty, no distinct contribution or no domain specificity is unfixable in current form, because "add a distinct contribution" asks for a different paper. When novelty (RV1) is a Major in a saturated topic and no distinct contribution exists, escalate one tier toward Reject.

**Re-read the confidential note** before committing. Reject-grade language there ("hard to distinguish from work it already cites", "cannot be resolved by minor editing", or handing the value judgement to the board: "whether the incremental value clears the bar I leave to the board") is a tell. Make the note and the recommendation consistent.

## 3. Compliance floor: critical items over percentages

A reporting-compliance percentage is a coarse summary; two papers at the same percentage can differ greatly. Critical items are pass/fail: if one is missing, raise it as Major regardless of the overall percentage. The overall percentage is a secondary signal only. Never assert a numeric desk-reject threshold a journal has not published. A journal's own required elements (structured abstract headings, Key Points panels, the right checklist) are hard requirements, but must be verified in its author guidelines.

| Guideline (study type) | Critical items (Major if missing) |
|---|---|
| CLAIM (AI in medical imaging) | Model architecture and training procedure; reference standard definition; data partition method (train/validation/test, leakage control); metrics with uncertainty |
| TRIPOD+AI (prediction model) | Source and types of input data; outcome definition and timing; how the model was developed and validated; calibration as well as discrimination |
| STARD / STARD-AI (diagnostic accuracy) | Reference standard and rationale; blinding of index-test vs reference readers; participant flow (2×2 recoverable); handling of indeterminate results |
| STROBE (observational) | Eligibility and selection; outcome/exposure definitions; handling of missing data; participant flow that reconciles |
| PRISMA / PRISMA-DTA (systematic review) | Full search strategy (≥1 database verbatim); flow diagram that reconciles; per-study risk of bias; protocol or registration |

An extension (e.g. STARD-AI) does not replace its base guideline (STARD); skipping the base items is itself a gap.

**Appraisal (risk-of-bias) tools are different from reporting checklists.** Reporting checklists ask "was it reported?"; appraisal tools ask "is it sound?". A paper can fully report a flawed design.

| Appraisal tool | Concerns it formalizes (Major if the design fails) |
|---|---|
| PROBAST+AI (prediction models incl. ML) | Train/test independence and leakage; adequate sample size/events and overfitting control; calibration, not discrimination only |
| METRICS (radiomics quality; RQS is an older, coarser predecessor) | Feature reproducibility (test-retest, segmentation robustness, ICC); internal-external validation and multiplicity control; calibration |
| APPRAISE-AI (clinical decision-support AI) | Independent/external validation; robustness and error analysis; reproducibility (data and code); performance with uncertainty |

Their reporting counterparts, CLEAR (radiomics) and DECIDE-AI (early clinical evaluation of decision-support AI), belong with reporting checklists; do not call them risk-of-bias tools. When a reporting checklist is satisfied but an appraisal concern fails, the appraisal concern governs the comment. Open data/code is an open-science expectation, not a risk-of-bias failure.

**Desk-rejection-risk signals** (weigh, do not over-assert): a critical item missing; the wrong reporting guideline for the design (e.g. a prediction model reported only against STROBE); a journal-required element absent; checklist not uploaded or pointing to an old version. When several co-occur, tell the editor as one "reporting readiness" concern, not a list of nitpicks.
