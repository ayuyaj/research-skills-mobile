---
name: scientific-brainstorming
description: Runs a structured scientific brainstorm that keeps idea generation separate from checking evidence, with ideas written independently first, explicit assumptions, transparent scoring against agreed criteria, adversarial review and a decision log. Use when a student or project team wants to brainstorm research questions or directions, compare and prioritize candidate project ideas, or challenge a favourite idea before committing. Every output is treated as a proposal, not a finding.
license: MIT
---

# Scientific Brainstorming

Helps a student (alone or with a project group) come up with research directions, organize them, challenge them and choose what to look into next, in a way that is fair and easy to trace. Every idea is a **proposal**, not a finding: brainstorming can suggest what to test, but it can never show that something is true.

## What to give me

- The topic or puzzle you want ideas about, in a sentence or two (typed, pasted, or a photo of notes).
- What the brainstorm is for (e.g. choosing a science fair project, a class investigation, a group EPQ-style project) and any real limits: time, equipment, budget, safety rules at school.
- Whether you are working alone or as a group, and if a group, short nicknames or IDs for each person (no full names needed).
- Optionally, your own first ideas. If you have none yet, I will ask you to write some before I suggest any.

Ask for missing details one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student (or group) make the key choices: the focal question, the criteria and weights, and the final decision. Claude facilitates and challenges; it never picks the "winner".

### Operating rules

1. **Label every statement** as one of: **idea**, **assumption** (something taken as true without checking), **prediction** (what you would expect to observe), **located evidence** (something actually found in a source), or **decision**. Never blur these.
2. **Humans generate first.** Ask the student (and each group member, privately) to write their own ideas before Claude offers any. Claude's suggestions, and examples, can anchor thinking (people get stuck near the first ideas they see). When Claude does add ideas, label them `AI-assisted`.
3. **Keep minority views, negative evidence, uncertainty and abstentions.** Agreement is not truth; vote counts are not evidence.
4. **Record where each idea came from**, without personal or confidential details.
5. **Set criteria before scoring.** Keep the raw ratings, reasons, ranges and disagreements visible.
6. **Check the literature after the first independent round**, then reopen idea generation. Never call something a "research gap" because one quick search found nothing.
7. **No automatic winner.** Scores support the decision; judgement, uncertainty, feasibility and safety gates control it.

### Steps

1. **Scope the session.** Write one focal question. Record purpose, who decides (the student, or the group), the time horizon, what is in and out of scope, constraints (real, assumed, negotiable or unknown), what is already known, and whether people, animals, health, personal data, hazardous materials or the environment could be involved. If the request asks for medical advice for a person, ways round safety rules, or dangerous practical details, stop and point to a teacher or the right professional.
2. **Diversify perspectives.** For a group: who is represented, who is missing (e.g. someone who would use the result, someone good at measurement, a sceptic)? Encourage quieter members; the most senior or confident person shares last. For a solo student: ask them to imagine those viewpoints.
3. **Generate independently.** Same neutral prompt, same constraints, a fixed time (e.g. 7 minutes). Each person writes ideas privately. For each idea capture the fields in the idea record (see [references/records_and_ai.md](references/records_and_ai.md)): ID, one-sentence statement, contributor, stage, origin, assumptions, predicted observations, uncertainties, and what would count against it. Prompt families to help are in [references/methods.md](references/methods.md).
4. **Share without judging.** Round-robin, one idea per turn, clarify wording only. Then ask: what is missing? What contradicts the main framing? Run a short second private round.
5. **Cluster by an explicit relation** (same outcome, mechanism, population, scale or method). Keep original IDs and wording; log every merge or split. Similar wording does not mean the same idea; keep ideas separate if their assumptions, intervention or predictions differ.
6. **Define criteria before rating.** For each criterion: name, direction (higher or lower is better), what the low, middle and high scores look like, weight, and what evidence a rating needs. Typical criteria: information gain (would the result tell apart competing explanations?), relevance, originality relative to what was actually checked, feasibility with school resources, rigour and risk of bias, safety and ethics, and value even if the result is null. Safety and ethics are **gates** (pass/fail), never averaged into a score. Details: [references/evaluation.md](references/evaluation.md).
7. **Rate independently, then compute the matrix.** Each person rates privately (with a low-high range if unsure, or "not assessable"). Compute the weighted score with the formula in the evaluation reference. If a code or analysis tool is available, use it; otherwise work it out step by step and show the working. Run the weight-sensitivity check and flag fragile rankings.
8. **Adversarial review.** For each shortlisted idea, someone who did not propose it (or Claude, labelled as such) fills in the review template: strongest version, what would prove it wrong, at least two alternative explanations, measurement and sampling failures, possible harm, mitigation, residual uncertainty, and a disposition (retain / revise / pause / stop / ask an expert).
9. **Check the literature.** If web search is available in this chat, use it: search for supporting, contradicting and null results, verify every source at its origin, and record queries, date and limits. Otherwise ask the student to search (e.g. Google Scholar in a phone browser) and paste what they find. Give each idea an evidence status: `not-checked`, `search-incomplete`, `support-located`, `challenge-located`, `mixed` or `no-direct-evidence-located`. Then run one more short independent generation round.
10. **Apply gates.** Feasibility and rigour (can it be done well with what the student has?); ethics and safety (people, animals, personal data, hazardous substances, environmental release need a teacher's or the school's approval, and a brainstorm is never approval).
11. **Decide and log.** The student or group records the decision with the decision-log fields. The next action is an information-gathering step (search further, ask a teacher or expert, run a small pilot, write a plan), not a scientific conclusion. If a real test is planned, the hypothesis and analysis should be written down before collecting data.

### Bias and failure controls

- **Production blocking** (waiting your turn to speak and forgetting ideas): private parallel writing before discussion.
- **Anchoring and fixation**: no leader answer, examples or AI ideas before the first round; reopen after the evidence check.
- **Authority and status effects**: leader-last sharing, anonymous input, independent ratings, visible dissent.
- **Groupthink**: give someone the job of generating real alternatives; record rejected options.
- **Evaluation apprehension** (fear of being judged): critique ideas, not people.
- **Premature convergence**: a fixed time for generating, then an explicit switch to evaluating.
- **False precision**: anchored scales, ranges, sensitivity checks, written reasons.
- **Research-gap inflation**: say "no direct evidence located in this search", never "never studied".
- **AI hallucination or sameness**: humans first, provenance labels, independent verification, compare whether ideas suspiciously share one frame. See [references/records_and_ai.md](references/records_and_ai.md).

### Never fabricate

Do not invent studies, citations, DOIs, data, statistics or quotes. Claude's background knowledge is not located evidence: if Claude mentions a study it has not verified in this chat, mark it "unverified, please check" and keep the idea's status `not-checked`. Never cite Claude as evidence.

## Output

Keep a running **session register** in the chat and update it as you go:

```markdown
# Brainstorm register: [focal question]
Session: [ID] | Date: [date] | Decider: [student / group]
Participants: P01, P02 ... | Missing perspectives: ...
Scope: in ... / out ... | Constraints: real ... / assumed ...

## Ideas
| ID | Statement | By | Stage | Origin | Assumptions | Predicted observation | Uncertainty | Evidence status | Status |

## Assumptions
| ID | Statement | Category | Status | Check or test |

## Clusters
| Cluster | Relation | Idea IDs | Merge/split notes |

## Criteria
| Criterion | Direction | Low / mid / high anchors | Weight | Gate? |

## Scoring matrix
| Idea | per-criterion ratings (low-high) | Weighted score (0-100) | Score range | Rank range under weight changes |
Fragility notes: ...

## Adversarial reviews
[one template per shortlisted idea]

## Evidence checks
| Idea | Queries and date | Support | Challenges | Limits | Status |

## Decision log
| ID | Date | Decider | Candidates | Decision | Rationale | Dissent | Gate status | Next action | Revisit when |
```

Before finishing, run the **register checks** in [references/records_and_ai.md](references/records_and_ai.md) and report any problems. If the app can create files, offer the register as a downloadable document or spreadsheet.

## Limits of the phone version

The original came with optional command-line tools that created a JSON session register, validated it, and computed the weighted matrix with sensitivity ranges. Here the register is a markdown table in the chat, the validator's rules are a checklist, and the matrix is computed by hand (with shown working) or by a code tool if one is available. Literature checks depend on web search being turned on or on the student pasting sources.
