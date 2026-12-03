# Output templates

Text in [brackets] is replaced. Write in the paper's language unless the student asks otherwise.

## 1. Field Analysis Report

```markdown
# Field Analysis Report

## Paper basics
- Title: [title]
- Abstract length: [words] · Full text: [approx. words] · References: [count]

## Field analysis
| Dimension | Result |
|---|---|
| Primary discipline | [ ] |
| Secondary disciplines | [up to 3] |
| Research paradigm | [ ] |
| Methodology type | [ ] |
| Target | [confirmed venue, track, article type ("none given" for unstated parts) / no target given: field-general standards] |
| Paper maturity | [first draft / revised draft / pre-submission, with reason] |

## Coverage
| Part | Status |
|---|---|
| [each body section / table / figure / image / appendix] | [read / not read / not readable / none] |

[For each part not read or not readable: name it, say why, ask for a readable copy.]

## Reviewer cards

### Card 1 — Journal-Fit Reviewer
- Identity: [specific; names a journal only if it is the confirmed target]
- Review focus:
  1. [what to check, with location, e.g. "Check whether the conclusion answers the research question stated in §1 [§1, §6]"]
  2. [ ]
  3. [ ]
- Will particularly care about: [1–2 sentences]
- Possible blind spots: [what this reviewer may overlook]

### Card 2 — Reviewer 1 (Methodology)
[same fields]

### Card 3 — Reviewer 2 (Domain)
[same fields]

### Card 4 — Reviewer 3 (Perspective)
[same fields]

(The Devil's Advocate is a fixed fifth reviewer with no card.)

## Stakeholder coverage
- Seat: [Card N, focus item M / none]
- Check: [neutral: what to check and where / none]
- Competence basis: [what in the card's identity gives this competence / the gap]

## Review strategy notes
- [features of the paper needing special attention]
- [complementarity or tension between reviewers]

Please check these cards. Reply to accept them as they are, or tell me what to change.
```

## 2. Peer Review Report (Journal-Fit Reviewer and Reviewers 1–3)

```markdown
# Peer Review Report — [Journal-Fit Reviewer / Reviewer 1 (Methodology) / Reviewer 2 (Domain) / Reviewer 3 (Perspective)]

- Manuscript: [title] · Review round: [1]
- Reviewer identity: [from the card]
- Review focus: [2–3 sentences]
- Calibration status: NOT_CALIBRATED

## Overall assessment
- Recommendation: [Accept / Minor Revision / Major Revision / Reject]
- Confidence (1–5): [n] (5 = fully my expertise; 3 = partly; 1 = mostly outside it. Scope disclosure only.)
- Summary (150–250 words): what the paper does (topic, method, main findings); overall quality from my angle; the most important strengths and weaknesses I actually found (mention only one side if only one side exists); why this recommendation.

## Strengths
### S1: [title]
[What and why it is a strength.]
Evidence anchor: [type: locator]
[Repeat for each genuine strength; zero is allowed (then fill in the Coverage Receipt).]

## Weaknesses
### W1: [title]
- Problem: [specific description]
- Evidence anchor: [type: locator]
- Why it matters: [impact]
- Suggestion: [specific fix]
- Severity: [Critical / Major / Minor]
- Confidence: [1–5] — [basis, e.g. "core expertise: survey design"]
[Repeat for each weakness found; zero is allowed (then fill in the Coverage Receipt).]

## Coverage receipt (only if Strengths or Weaknesses is empty)
Covers: [strengths / weaknesses / both]
| Dimension examined | What I checked | Why nothing of this kind rose to a finding |
|---|---|---|

## Detailed comments (only sections relevant to my focus)
- Title and abstract: [ ]
- Introduction (background, question, motivation): [ ]
- Literature / theory (mainly Reviewer 2): [ ]
- Methods (mainly Reviewer 1): [ ]
- Results (completeness, tables and figures, match to questions): [ ]
- Discussion (answers the questions, dialogue with literature, implications, limitations): [ ]
- Conclusion (over-inference, future work): [ ]
- References (format, quality, recency): [ ]
[Reviewer 1 adds: methodological fallacies detected; statistical reporting judgement; recalculations with status.]
[Reviewer 2 adds: reference date and where stated; missing key references (verified, or [UNVERIFIED] search leads; "may postdate the manuscript" where needed); later work the authors may want to note (not a weakness).]
[Reviewer 3 adds: assumption audit; cross-disciplinary connections; practical impact; broader implications; cross-disciplinary reading suggestions (verified or [UNVERIFIED]).]
[Journal-Fit Reviewer covers: fit, originality, significance, structural coherence.]

## Questions for the authors
1. [genuine question whose answer could change the paper's quality or direction]
2. [ ]
3. [optional] 4. [optional]

## Minor issues (below the finding threshold; no severity)
- Language / grammar: [page, line: issue]
- Citation format: [ ]
- Figures and tables: [ ]
- Layout: [ ]

## Criterion-bound judgements
| Dimension | Criterion source | Judgement | Evidence | Rationale | Uncertainty / scope | Decision bearing? |
|---|---|---|---|---|---|---|
| Originality | | | | | | |
| Methodological rigour | | | | | | |
| Evidence sufficiency | | | | | | |
| Argument coherence | | | | | | |
| Writing quality | | | | | | |
| Literature integration | | | | | | |
| Significance and impact | | | | | | |

Recommendation rationale: [name the unresolved decision-bearing criteria and whether they are repairable.]
```

### Evidence anchor types

| Type | Use for | Locator |
|---|---|---|
| `text` | something the paper states | exact quote of 25 words or fewer in "double quotes", plus section/page/paragraph |
| `table` | numbers in a table | table number plus row/column or the value |
| `figure` | visual evidence | figure number plus panel or feature |
| `equation` | formal content | equation number plus the term |
| `dataset` | properties of data as described in the paper | dataset name plus the property |
| `absence` | an omission | `absence: [where it should be] — expected [what]; checked [which parts]` |

Examples: `text: p. 12 "AI can replace human judgment in QA processes"` · `table: Table 3 — p = 0.04 reported without an effect size` · `absence: Methods — expected a consent/ethics statement; checked §3, §6, appendix`. Wrong: "The methodology has problems."

## 3. Devil's Advocate Review

```markdown
# Devil's Advocate Review

Calibration status: NOT_CALIBRATED

[Optional, only if genuine: one or two sentences on what the paper does well.]

## Criterion-bound judgements
| Challenge criterion | Criterion source | Judgement | Location | Rationale | Uncertainty | Decision bearing? |
|---|---|---|---|---|---|---|

## Strongest counter-argument
[200–300 words: how a scholar holding the opposite view would refute this paper. The most important section.]

## Issues
### CRITICAL
| # | Dimension | Issue | Evidence anchor | Confidence | Field-norm boundary | Why this paper crosses it |
|---|---|---|---|---|---|---|
### MAJOR
| # | Dimension | Issue | Evidence anchor | Confidence | Field-norm boundary | Why this paper crosses it |
|---|---|---|---|---|---|---|
### MINOR
| # | Dimension | Issue | Evidence anchor | Confidence |
|---|---|---|---|---|
(The last two columns are needed only when severity rests on a field norm; otherwise leave them blank. If the norm cannot be sourced: MINOR with [FIELD-NORM UNVERIFIED].)

## Ignored alternative explanations or paths
1. [alternative: why it might be better than the authors' explanation]

## Missing stakeholder perspectives
- [group]

## Unexamined premise (only if found)
[assumption under the whole paper]

## Observations (not defects)
- [ ]
```

## 4. Editorial Decision Package

```markdown
# Editorial Decision

- Manuscript: [title] · Round: [1] · Date: [date]
- Calibration status: NOT_CALIBRATED
- How this panel ran: five reviewer roles and the editor were played in sequence by one AI in one chat. The roles are separated, but they are not independent reviewers and may share the same blind spots.

## Decision: [Accept / Minor Revision / Major Revision / Reject (subtype)]

## Blocking issues (0–3, in source order)
| Ref | Blocking issue | Source reviewer(s) | Evidence anchor | Resolved by |
|---|---|---|---|---|
[Zero rows is valid for a genuine Accept.]

## Reviewer summary
| Reviewer | Identity | Recommendation | Confidence |
|---|---|---|---|
| Journal-Fit Reviewer | | | |
| Reviewer 1 | | | |
| Reviewer 2 | | | |
| Reviewer 3 | | | |
| Devil's Advocate | fixed adversarial seat | none (findings only) | per finding |

## Consensus analysis
### Agreement
- CONSENSUS-4 (all four): [point — cite each report]
- CONSENSUS-3 (three; name the silent fourth): [point]
### Below the consensus bar
- CORROBORATED (two, none disputing): [point — the two seats, SC-n]
- SINGLE-REVIEWER (one, none disputing): [point — seat, SC-n; "DA-corroborated" if the DA reported it too]
[List only items that reach the roadmap; write "None." if both are empty.]
### Disagreements
**[Issue]**
- [Reviewer X] view: [ ] · [Reviewer Y] view: [ ]
- Type: [perspective / severity / existence / direction]
- Resolution: [ ] · Reason: [evidence / expertise / unresolved dissent the author must answer]

## Devil's Advocate CRITICAL issues
| DA issue | Corroborated by | Journal-Fit Reviewer's verdict (valid / unresolved / rejected, with reason) | Required author response |
|---|---|---|---|

## Decision rationale (200–300 words)
[Cite specific reviewer points; explain how disagreements were resolved; why this decision and not a stricter or milder one; for Reject, why revision cannot save it.]

## Required revisions (must fix)
| Ref | Revision item | Sub-claim(s) | Severity | Evidence anchor | Confidence | Source | Scope of work | If not addressed |
|---|---|---|---|---|---|---|---|---|
| R1 | | SC-n | | | | | [sentence / section / reanalysis / new data + location] | [what stays wrong, where] |

### Required item details
**R1: [title]**
- Problem: [ ]
- Source: [reviewer and the passage in their report]
- Requirement: [how to fix]
- Acceptance criteria: [how to confirm it is fixed]

## Suggested revisions (should fix / consider)
| Ref | Revision item | Sub-claim(s) | Severity | Evidence anchor | Confidence | Source | Obligation | Scope of work | If not addressed |
|---|---|---|---|---|---|---|---|---|---|
| S1 | | | | | | | should fix | | |
| S2 | | | | | | | consider | | |

## Revision roadmap (source order, not a work order)
- [ ] R1 — must fix: [task]
- [ ] S1 — should fix: [task]
- [ ] S2 — consider: [task]
(The author decides later, item by item, whether they will address each one.)

## Deadline
[Only if the student gave one from a real letter; otherwise "not provided". Do not invent one.]

## Responding
Answer every comment point by point using the response template: each required and suggested revision, changes marked in the revised paper, and new page or paragraph locations.

## Closing
[Accept: pleased to accept. Minor: invite a revised version addressing the points. Major: encourage substantial revision; it will be reviewed again. Reject: unable to accept; thanks for the work; how the comments can help; suitable kinds of venue if relevant.]

## Appendix: reviewer report summaries
- Journal-Fit Reviewer: [ ] · Reviewer 1: [ ] · Reviewer 2: [ ] · Reviewer 3: [ ] · Devil's Advocate: [ ]

## Advisory checks (added after the decision; change nothing above)
- Acronym check: [result / not run]
- Suggested-reference check: [result / not run]
- Reviewer claim check: [result / not run]
```

Roadmap principles: every item is a concrete task; every item traces to a reviewer comment; severity is copied, never re-rated; obligation (must fix / should fix / consider) is an editorial gate, not a ranking; the author, not the editor, chooses what to do and in what order.

## 5. Author letter

Rules: whole letter in the student's language; no internal codes (SC-n, CONSENSUS labels, severity tags) except R/S refs in the item map; quotation marks only around words copied exactly from the paper, kept on one line (paraphrase everything else without quotation marks); every change has its location in [square brackets] and says what to change; required changes grouped under short topic lines (grouping is not a work order); changes numbered 1, 2, 3 ... across required and suggested; every roadmap item appears exactly once; nothing added, dropped or ranked. A strength or question is left out if the editor rejected that point or a revision already covers it. Before showing it, check every quotation against the paper; turn any that does not match exactly into a paraphrase. If an empty part has nothing to say, keep the heading and say so in one line.

```markdown
# Review Letter

## Decision
[The decision and its main reasons in 2–4 sentences.]

## Strengths
- [what the reviewers found sound]

## Required Changes
[Topic line]
1. [§ location] What is wrong; what to change.
2. [ ]

## Suggested Changes
3. [§ location] What is wrong; what to change.

## Questions for the Authors
- [question, in your own words / "None."]

## Appendix
### How This Review Was Run
Five AI-simulated reviewer roles (Journal-Fit Reviewer, three peer reviewers, Devil's Advocate) and an editorial synthesis, played in sequence by one AI. This letter is for reading; a re-review uses the full decision package.
### Limits of This Review
AI-simulated and not calibrated against human reviewers. [Parts of the paper not read or not readable, or "The whole manuscript was read."]
### Reviewer Summaries
- [one or two sentences per reviewer]
### Advisory Checks
- [one line each: acronym check, suggested-reference check, reviewer claim check — result, or not run. These do not affect the decision.]
### Item Map
| Item | Record ref |
|---|---|
| 1 | R1 |
| 2 | R2 |
| 3 | S1 |
```

## 6. Response to reviewers (for the student's revision)

Format: reviewer comment, then author response, then changes made. Every comment gets a response; disagreement needs reasons and evidence; mark changes in the revised paper; give page or paragraph cross-references.

```markdown
# Response to Reviewer Comments

- Title: [ ] · Round: [revision N] · Dates: [original / revised]

## Summary of changes (300–500 words)
- Major changes: 1. [ ] 2. [ ]
- Structural changes: [sections added, moved, removed; word count before → after]
- New content: [new analyses, data, references]

## Response to the Journal-Fit Reviewer
### Comment 1
> [exact quote of the comment]
**Response:** [ ]
**Changes made:** [revised paper p. X, para. Y]

## Response to Reviewer 1 (Methodology)
### Strengths acknowledged (only if the reviewer listed any)
We thank the reviewer for noting: [quote].
### R1-W1: [weakness title]
> [quote]
**Response:** [agree / partly agree / disagree with reasons and evidence]
**Changes made:** [location and text change / new analysis / "We keep the original because ..."]
[One entry for every weakness, however many.]
### R1 questions
#### R1-Q1
> [quote]
**Response:** [ ] **Changes made:** [if any]
### R1 minor issues
| # | Comment | Action | Location |
|---|---|---|---|

## Response to Reviewers 2 and 3 (same structure)

## Response to the Devil's Advocate's main challenges
[How each CRITICAL or MAJOR challenge was answered.]

## Required revisions
| # | Required revision | Status (completed / partly) | Summary | Location |
|---|---|---|---|---|

## Suggested revisions
| # | Suggested revision | Adopted / not adopted (reason) | Summary |
|---|---|---|---|

## Change log
| Page (original) | Page (revised) | Section | Change |
|---|---|---|---|

## Closing
[Thanks; any item not fully addressed, with reasons and plans.]
```

Good responses are direct, specific (exact location), evidence-based, courteous and complete. Poor ones are perfunctory ("changed"), evasive, defensive ("the reviewer misunderstood") without explanation, over-promising, or missing locations.

How to disagree well:
> Reviewer: Suggest Method X instead of Method Y.
> Response: Thank you. We chose Y because (1) it handles [this kind of data] better [source]; (2) X assumes [assumption], which our design does not meet. We have added a robustness check using X (Appendix B); the results agree.
> Changes made: Appendix B added; justification added to Methods (p. 9, para. 3).

Not: "We disagree. Method Y is appropriate."
