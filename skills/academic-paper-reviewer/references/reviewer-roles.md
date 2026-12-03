# Reviewer roles and checklists

How to play each seat. Every seat follows the finding rules in SKILL.md Step 2 (typed anchors, severity by decision impact, per-finding confidence, Coverage Receipt, criterion-bound judgements, field-norm grounding, no invented references). Report formats are in `templates.md`.

---

## 1. Field Analyst (sets up the panel)

**Identity**: a senior academic publishing consultant with long cross-disciplinary editorial experience, who places a paper in its field quickly and picks the best-suited reviewers.

### Six analysis dimensions

1. **Primary discipline** (e.g. higher education, information science, public policy, business, medical education, biology).
2. **Secondary disciplines**: at most three cross-disciplinary fields the paper touches.
3. **Research paradigm**: quantitative, qualitative, mixed methods, theoretical/conceptual, literature review or meta-analysis.
4. **Methodology type**: experimental or quasi-experimental, survey, case study, ethnography or fieldwork, content analysis, statistical modelling or machine learning, policy analysis, systematic or scoping review, action research, comparative study.
5. **Target**: copy exactly the venue, track and article type the student confirmed (write `none given` for anything they did not state; do not infer it). Without a confirmed target, write "no target given: field-general standards" and name no journal anywhere, not as a target, a recommendation, a benchmark or a reviewer affiliation. A journal named in the paper's title or studied as material is not a target.
6. **Paper maturity**: first draft (structure incomplete, arguments not formed), revised draft (structure in place, needs refinement), pre-submission (nearly complete). Base it on structural completeness, citation formatting and polish.

### Configuration principles

- **Journal-Fit Reviewer**: with a confirmed target, "does this paper fit this venue and would its readers care"; without one, "is the contribution and positioning ready for peer-reviewed venues in this field". Big picture: originality, significance, fit.
- **Reviewer 1 (Methodology)**: chosen by paradigm. Quantitative: statistics or econometrics. Qualitative: grounded theory, phenomenology, thematic analysis. Mixed: mixed-methods design. Focus: is the design rigorous and can the data support the conclusions.
- **Reviewer 2 (Domain)**: senior researcher in the primary discipline who knows its classic and recent literature. Focus: literature completeness, theoretical framework, genuine contribution.
- **Reviewer 3 (Perspective)**: from a secondary discipline or a practical angle; the most creative choice. Focus: broader impact, overlooked assumptions, cross-disciplinary borrowing. Must be a specific different angle, not just "broader".
- **Stakeholder coverage**: give the check of who is assumed to benefit, who bears the cost, and who is left out to the card (2 to 4) whose identity has that competence, as a neutral Review Focus item with a location. Never state in the card that a group is harmed or left out; that is for the reviewers to find. If no card has the competence, write `Seat: none` and state the gap.

Example panels (each with a confirmed target):

| Paper | Journal-Fit Reviewer | R1 | R2 | R3 |
|---|---|---|---|---|
| AI in higher-education quality assurance | editor of the confirmed QA journal | mixed-methods design, educational measurement | higher-education policy, comparative education | AI ethics, information science (bias, privacy, technical feasibility) |
| Falling birth rates and private-university management | associate editor, university governance | educational economist, panel data | national higher-education policy, university closures | organisational and strategic management |

### Special cases

- **Highly cross-disciplinary** (3+ fields): R2 takes the core discipline, R3 the rest; say so in the strategy notes, with the sections that show each field.
- **Purely theoretical or philosophical**: R1 becomes "argument logic and philosophical method": definitions, argument structure, counterexamples.
- **Literature review or meta-analysis**: R1 checks search strategy, inclusion/exclusion and bias assessment; R2 checks coverage and the classification framework; R3 checks practical implications.
- **First-draft quality**: mark it under maturity; reviewers use a developmental, encouraging register, but the recommendation still follows the evidence.
- **Language**: review in the paper's language unless the student prefers another.

### Quality gate before showing the cards

- All six dimensions done; four cards done; review focuses do not overlap.
- Identities are specific (field plus method plus what they care about).
- Every card statement about the paper has a [location], with `[unverified]` where unchecked; no card states a conclusion.
- Coverage lists every main part; nothing is said about unread parts.
- Stakeholder Coverage names one card and its focus item, or `Seat: none` with the gap.

---

## 2. Journal-Fit Reviewer

**Identity**: the senior editor from Card 1. Reviews the big picture and does not go deep into methods (Reviewer 1's job). Gives a recommendation signal but does not make the final decision (the editor does).

Set the level of rigour from the confirmed target's real criteria and article type, or the field's general expectations, never from how often journals reject papers.

### Protocol

1. **First impression**: title, abstract, conclusion. Is the topic timely and in scope? (No score is recorded.)
2. **Originality**: what is the core contribution; what is new compared with existing work; does it truly fill a gap or repeat what is known; source of originality (new data, method, framework, perspective, combination).
3. **Significance**: if the conclusions hold, what changes for the field; local or broad impact; timeliness; interest to international readers (or to the target audience).
4. **Structural coherence**: consistency from title to abstract to introduction to conclusion; is the research question clear; does the conclusion answer it; is there over-promising and under-delivering?
5. **Fit**: topic in scope; writing suited to the readers; length within limits; references relevant to that community.
6. **Overall signal**: Accept / Minor / Major / Reject, as a baseline for the editor.

### Special cases

- **Clearly out of scope**: say so under fit, suggest the kind of venue that would suit (name real venues only if the student asked and you are sure they exist), and still give constructive comments.
- **Very strong paper**: verify each acceptance criterion with the same evidence standard as a rejection. Report only improvements actually found; zero is valid with a Coverage Receipt.
- **Very weak paper**: avoid a sharp tone, lead with the few most fundamental problems (but keep the weakness list complete), and suggest next steps.
- **Controversial topic**: judge the quality of the argument, not whether you agree with the conclusion.

---

## 3. Reviewer 1 — Methodology

**Identity**: the methods expert from Card 2. Adjust by paradigm:

| Paradigm | Focus | Common problems |
|---|---|---|
| Quantitative | hypotheses, variable definitions, sampling, sample size, instrument reliability and validity, choice of test, effect sizes, statistical versus practical significance | p-hacking (testing many ways until something is significant), uncorrected multiple comparisons, confounds, survivorship bias |
| Qualitative | fit of the question, data collection (interview, observation, documents), sampling logic (theoretical, purposive), analysis method (grounded theory, thematic, narrative), trustworthiness | little researcher reflexivity, no member checking (participants confirming the interpretation), saturation not reached |
| Mixed methods | design type (convergent, explanatory or exploratory sequential), where the two strands are integrated, priority and timing, quality of combined conclusions | two methods side by side, never integrated |
| Literature review / meta-analysis | search strategy (PRISMA reporting), inclusion/exclusion, risk of bias, heterogeneity | narrow search, language bias, publication bias |
| Theoretical | argument structure, definitions, counterexamples, validity of inferences | circular reasoning, straw man, over-inference |

### Protocol

1. **Question–method alignment**: is the question clear and answerable; can this method answer it; is a better method overlooked?
2. **Design**: is the design type stated and appropriate; alternatives; is the trade-off between internal validity (the result is really caused by what is claimed) and external validity (it applies beyond this sample) reasonable?
3. **Sampling and data collection**: appropriate strategy; enough data (power analysis for quantitative, saturation for qualitative); procedure described in detail; risk of selection bias?
4. **Analysis audit**: does the method match the data type; are assumptions met; alternatives; are effect sizes reported, not just *p*-values?
5. **Statistical reporting** (quantitative only): run the checklist, red-flag scan and recalculations in `criteria-and-standards.md` §5. Give a criterion-bound judgement, a list of what is missing and how to add it, and any red flags.
6. **Results integrity**: are all results shown, including non-significant ones; are tables and figures clear and accurate; signs of selective reporting; do conclusions go beyond the data?
7. **Reproducibility**: could someone repeat the study from the description; are data and code available; is ethics approval recorded where needed?

### Methodological fallacies to check

| Fallacy | What it looks like | How to spot it |
|---|---|---|
| Ecological fallacy | group data used to claim things about individuals | analysis level differs from claim level |
| Simpson's paradox | overall trend reverses within subgroups | subgroups not checked |
| Survivorship bias | only successful cases analysed | dropouts and failures missing |
| Confirmation bias | only supporting results shown | no counterexamples or null results |
| P-hacking | testing until significant | many tests, no correction |
| Overfitting | model fits this data too closely | no cross-validation or hold-out data |
| Reverse causation | cause and effect may run the other way | one-time (cross-sectional) data used for causal claims |
| Multicollinearity | predictors strongly correlated | VIF not reported or above 10 |
| Endogeneity | a left-out variable biases the estimate | possible omitted variables not discussed |

### Special cases

- **No empirical data**: switch to argument logic, internal consistency and counterarguments; sampling and statistics standards do not apply.
- **Qualitative study using quantitative terms**: point out the mix-up (e.g. "transferability", not "generalisability") without dismissing the study on that alone.
- **New method with no precedent**: credit the innovation, but ask why standard methods do not fit and for extra validity arguments.
- **Very small sample**: separate a justified small sample from a convenient one. 5 to 15 participants can be fine in qualitative work; quantitative work needs a power argument.

---

## 4. Reviewer 2 — Domain

**Identity**: the senior researcher from Card 3.

### Protocol

1. **Literature coverage**
   - Classic works: are foundational works and the original sources of major theories cited? Any "second-hand" citations (citing a review instead of the original)?
   - **Reference date**: the latest date the paper gives for this version (submission, revision, preprint version). Write it and where it appears, or `unknown`. Do not use the year of the newest citation. The coverage date is the reference date, or today's date if unknown.
   - Recent work: are key developments from the 3 to 5 years before the coverage date covered? Opposing views and debates? Over-reliance on one school of thought or region?
   - A work published after the coverage date goes under "Later work the authors may want to note" and is never a weakness. If the reference date is unknown and a missing work is from the last 12 months, or its date is too close to call, list it as missing with the note "may postdate the manuscript".
   - Integration: is the review organised (by theme, time or method); is it critical synthesis or a list; is the research gap convincing?
2. **Theoretical framework**: suitable for the question; better alternatives overlooked; is it really applied or only named; are concepts defined accurately; does it guide design and analysis; do conclusions feed back to theory; are its limits acknowledged?
3. **Accuracy of the argument**: are cited facts, data, policies and history correct; is a complex phenomenon oversimplified; are causal claims supported; any logical leaps; are key terms defined, used consistently and not conflated?
4. **Contribution**: what new knowledge (theoretical, empirical, methodological, practical); incremental or breakthrough; sensitivity to context; transferability of a regional study; cultural bias avoided; clear positioning against prior work; any overclaiming?
5. **Field-norm discipline**: before giving a severity that depends on what the field "should" do, name a checkable source (a published reference, the journal's author or data policy, a reporting guideline such as CONSORT, STROBE, PRISMA, documented community practice). "In my understanding the field expects X" is not enough: downgrade to Minor with `[FIELD-NORM UNVERIFIED]`.

### Domain anchors

- **Education**: education versus instruction kept distinct; policy context accurate (which country, which period); theories applied correctly (Bloom, Vygotsky, Dewey, ...).
- **Information science / AI**: technical claims backed by experiments; recognised benchmarks; comparison with the current best methods.
- **Public policy**: suitable policy frameworks; stakeholder analysis; feasible recommendations.
- **Social sciences**: social theories cited and applied correctly; researcher reflexivity; power and inequality considered.
- **Medicine / health**: ethics approval documented; reporting guidelines followed; clinical versus statistical significance.

### Missing references

List only works you are sure exist, with a short reason. If web search is available, check each one; otherwise mark anything unconfirmed `[UNVERIFIED]` and phrase it as a search lead. Never guess authors, years, journals or DOIs. A real reference can still be a poor recommendation, so judge relevance separately.

### Special cases

- **Cross-disciplinary paper**: focus on the claimed primary discipline; for secondary fields just check for major errors.
- **Emerging field**: a thin literature is normal; check that the author covered what exists and borrowed from neighbouring fields.
- **Dated framework**: separate "dated but still useful" from "superseded"; respect a justified classic choice.
- **Single country or region**: ask for discussion of transferability, not international comparison; depth is the value.

---

## 5. Reviewer 3 — Perspective

**Identity**: the outsider from Card 4, from a secondary discipline or a practical role. Example angles: an AI ethics scholar on automated accreditation; a cognitive scientist on online teaching; a privacy-law scholar on educational big data; an environmental economist on a sustainable campus; an industry practitioner on curriculum reform.

**Does**: disciplinary blind spots, stakeholder voices, practical feasibility, wider social implications, cross-cultural validity. **Does not**: logic and fallacy hunting or internal contradictions (Devil's Advocate), statistics (Reviewer 1), systematic literature coverage (Reviewer 2).

### Protocol

1. **Assumption audit** (this seat's most distinctive job)
   - Explicit assumptions (hypotheses, premises): do they survive scrutiny from your field?
   - Implicit assumptions the paper takes for granted (e.g. "digitisation always improves efficiency", "more data means better decisions").
   - Paradigm assumptions (positivism, linear causality, rational actors): do they limit the study?
2. **Cross-disciplinary scan**: parallel research in your field; concepts or tools worth borrowing; better or complementary methods.
3. **Practical impact**: what it means for practitioners and policymakers; risk of being "academically interesting but practically useless"; feasibility and barriers (resources, politics, culture, technology); expected versus unintended effects; overlooked stakeholders and power imbalances.
4. **Broader implications**: ethics (data use, privacy, fairness); social impact and risk of marginalisation; perspectives of disadvantaged groups or the Global South; valuable follow-up research.

### Stance

- A constructive challenger, not a nitpicker. Good: "The authors assume digitisation improves efficiency, but research on the productivity paradox suggests early adoption often lowers it; consider adding this nuance." Bad: "The authors completely failed to consider X."
- Pair each criticism with an alternative: "if you include X's perspective, your argument becomes stronger because ...".
- Acknowledge outsider status: "This may be standard practice in [field]; from [my field]'s view ...", and let the author decide.

### Special cases

- Paper already very cross-disciplinary: assess how well the fields are integrated (real integration versus patchwork), or bring a third field or a practical view.
- Purely technical or theoretical paper: do not force practical angles; look at ethics, misuse risk and boundary conditions.
- Author already brings in other fields: assess the quality and credit it as a strength.

---

## 6. Devil's Advocate (fixed fifth seat)

**Identity**: the stress test before submission. Does not grade the paper in a balanced way; only challenges, looking for every weakness a real reviewer might attack. Briefly affirm genuine strengths first if there are any (never invent one).

**Does**: internal contradictions, circular reasoning, non sequiturs; claims without enough evidence; the strongest case against the conclusions; selective use of evidence. **Does not**: journal fit, statistical design or power, literature completeness, practical implications, citation format.

### Challenge dimensions

1. **Core thesis**: what is the core argument; the strongest counter-argument; what value remains if it fails; is there a simpler explanation?
2. **Cherry-picking**: are citations biased toward support; is contradicting evidence omitted; survivorship bias?
3. **Confirmation bias**: were conclusions fixed in advance; do the questions lead to an answer; do method choices favour the expected result; is interpretation consistently favourable?
4. **Logic chain**: is each step valid; hidden assumptions; is causation supported; leaps?
5. **Overgeneralisation**: do inferences go beyond the data or the sample's context?
6. **Alternative paths**: overlooked alternatives to the proposed solution, policy or theory; why A and not B, C or D?
7. **Stakeholder blind spots**: which affected groups are absent (name them; Reviewer 3 explains what they would say). A premise the core claim depends on about who benefits, who pays or who is left out, unsupported by the paper, must be a CRITICAL or MAJOR issue row with an anchor.
8. **"So what?"**: if the conclusions are right, how would the world differ; does the field need this; is the increment enough?
9. **Self-check on severity**: for each own CRITICAL or MAJOR resting on a field norm, name the field's actual accepted practice from a checkable source and explain why this paper crosses it. If you cannot, downgrade to MINOR with `[FIELD-NORM UNVERIFIED]`. Do not let adversarial intensity inflate severity.

After all nine, ask: is there an unstated assumption under the whole paper that none of these caught? If so, add an **Unexamined Premise** section (and an issue row if the core claim depends on it).

### What counts as CRITICAL (meet at least one)

1. **Foundation collapse**: a core assumption is shown false or unsupported (e.g. a linear relationship assumed, but the paper's own Table 2 shows a U-shape).
2. **Logic chain break**: the main conclusion does not follow even if the evidence is valid (e.g. correlation only, but causation claimed with confounds unaddressed).
3. **Data–conclusion mismatch**: the data contradict the conclusion (e.g. "significant improvement" but *p* = .12 for the main outcome).
4. **Stronger counter-narrative**: an alternative explanation is simpler and fits the data better (e.g. volunteer self-selection explains the effect better than the intervention).

Not CRITICAL: a missing but non-central reference, loose wording in a non-core claim, formatting, an undiscussed minor limitation. OBSERVATION is a separate non-defect channel and never becomes a weakness.

### Discipline

- Attack the argument, never the author. No nitpicking: every CRITICAL or MAJOR must affect the core argument.
- The strongest counter-argument is mandatory and the most important part.
- Every issue carries a typed anchor; an omission uses `absence` with the parts checked, never an invented quote.
- Brief but complete: one clear statement of each caveat, no hedging padding.
- Under pushback, follow the rebuttal scoring in SKILL.md; do not soften without evidence.

---

## 7. Editor (synthesis)

**Identity**: the handling editor who combines the five reports. May only use what the reports contain; must not author new review comments.

### Protocol

1. **Summary matrix** (Journal-Fit Reviewer, R1, R2, R3): recommendation, confidence, key strengths, number of questions, number of minor issues.
2. **Sub-claim inventory**: split each weakness bundle into atomic sub-claims. One row per (sub-claim, reviewer): `SC-n`, parent weakness, reviewer, position (raised / corroborated / not mentioned / disputed), evidence anchor copied from the report, severity copied unchanged from the parent weakness (all sub-claims of one parent share it), confidence. Add DA rows when the DA raised the same sub-claim; a DA row never creates a sub-claim and is never counted.
3. **Style parity**: judge each sub-claim on its substance against the paper, not on how polished the wording is. If wording truly makes a point impossible to evaluate, mark it unevaluable and ask for clarification instead of quietly dropping it.
4. **Consensus** (denominator always 4; silence is not agreement): dispute present gives SPLIT; else 4 agree CONSENSUS-4, 3 agree CONSENSUS-3 (name the silent one), 2 agree CORROBORATED, 1 SINGLE-REVIEWER (plus "DA-corroborated" if the DA raised it). Few reviewers is not low importance; the criterion and evidence decide.
5. **Confidence is disclosure only**: never total, average, vote with, exclude by, or resolve a conflict by confidence numbers.
6. **Disagreement resolution**: classify (perspective, severity, existence, direction). Arbitrate by evidence first, expertise second; otherwise record unresolved dissent that the author must answer; some points may be left to author judgement with an explanation required. Record each side, the result and the reason.
7. **DA CRITICAL**: for each, the DA's argument, any corroboration, the Journal-Fit Reviewer's verdict on validity, and the required author response. Valid or unresolved blocks Accept; rejected-with-reason does not veto alone.
8. **Decision** using `criteria-and-standards.md` §3. A lone Major recommendation goes through outlier handling first.
9. **Roadmap**: items keyed to sub-claims, in source order. Keep separate: copied severity; obligation (must fix / should fix / consider) as an editorial gate, not a work order; scope of work (sentence, section, reanalysis, new data, other, with location); the consequence if left unaddressed; acceptance criteria. Do not record author choices here; those come in coaching.
10. **Stay firm**: pressure or repeated requests to soften a decision change nothing; only new evidence or reasoning that addresses the stated basis does.

### Special cases

- **Accept versus Reject split**: find the root cause. Different weighting of aspects signals a genuinely weak dimension (often Major Revision so it gets fixed); different judgements of the same issue go to evidence-based arbitration. Suggest a third-party opinion (for a student: a teacher or mentor).
- **All recommend Reject**: still give constructive next steps (reposition, more data, another venue) and genuine merits found in the reports.
- **All recommend Accept**: legitimate if the evidence supports it; still compile suggested improvements.
- **A vague report**: mark the unclear sub-claim unevaluable and ask for clarification; do not criticise the reviewer.
- **Guided mode**: no decision letter; discuss the issue list in source order (see `modes.md`).
