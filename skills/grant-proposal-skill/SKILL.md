---
name: grant-proposal-skill
description: Guides grant proposal architecture - scoring funder fit across seven dimensions from the student's own judgments, checking a proposal's section list and page limits against the funder type, auditing a budget for common errors, and shaping the narrative with funder mental models and the Heilmeier questions. Use when the student is deciding whether to apply to a funder or competition, planning or reviewing a proposal's structure, building or checking a project budget, or writing a funding application for research.
license: LicenseRef-MIT-Commons-Clause
---

# Grant Proposal Planner

Helps a student decide whether a funder (a government agency, foundation, company, competition or crowdfunding platform) is worth applying to, structure the proposal the way that funder expects, and build a budget that reviewers will believe.

## What to give me

- The funder and the specific program or call (the official call text pasted or attached is best).
- The project idea: the problem, the approach, the expected outcomes.
- Who is on the team (the lead applicant, called PI or principal investigator, and helpers or mentors) and any past funding.
- The budget limit and the deadline.
- For a structure check: the list of sections with page counts. For a budget check: the budget lines (tables below).

Ask about the two or three inputs that matter most for the request, one at a time. If the student wants a result straight away, produce it and state the assumptions at the top.

## How to work

Explain the reasoning behind each step so the student learns how funders think, and let the student make the key judgments (the fit ratings are theirs). Background on funder types, proposal sections, narrative and budgets is in [references/grant-background.md](references/grant-background.md).

Each finding **quotes the input**, names the **rule** and gives a **fix**. Thresholds are heuristics and are labelled as such; the funder's current call always overrides the general patterns here. Required inputs are never guessed: if one is missing, list what is missing in one line and ask.

**Never fabricate.** Do not invent funders, calls, deadlines, award sizes, acceptance rates or eligibility rules. If web search is available in this chat, use it to read the funder's current call and award database, and give links; otherwise ask the student to paste the call text. Mark any figure from memory as "check the current call".

For school-level projects (science fair grants, youth research funds, school or community foundations, crowdfunding), use the foundation or generic structure, and mark budget checks that only apply to institutions (fringe, indirect costs, salary caps) as "not applicable" rather than failing them.

### Workflow 1: Score funder fit before committing

Input (the student's own judgments):

| Field | Allowed values |
|---|---|
| Funder (required), program, project | text |
| Topic in the funder's scope (required) | true / false |
| Topic named in an active call | true / false / not stated |
| Mechanism alignment (the kind of work funded: research, services, scale-up) (required) | high / medium / low / none |
| Stage alignment (early, mid, scale-up) (required) | high / medium / low / none |
| Geographic alignment (required) | high / medium / low / none |
| Team profile alignment (required) | high / medium / low / none |
| Budget envelope match (request vs typical award) (required) | high / medium / low / none |
| Estimated acceptance rate % (required) | 0–100 |
| PI track record | strong / moderate / weak / none / not stated |
| Prior funding from this funder | true / false |

Scoring (maximum 100):

| Dimension | Max | Points |
|---|---|---|
| Topic | 20 | Out of scope → 0. In scope and in an active call → 20. In scope, not in an active call or not stated → 12 |
| Mechanism | 15 | high 15, medium 10, low 4, none 0 |
| Stage | 15 | high 15, medium 10, low 4, none 0 |
| Geography | 10 | high 10, medium 7, low 3, none 0 |
| Team | 20 | team profile high 15, medium 10, low 4, none 0; plus PI track record strong +10, moderate +5; plus prior funding from this funder +5; capped at 20 |
| Budget envelope | 15 | high 15, medium 10, low 4, none 0 |
| Competition | 5 | acceptance ≥ 30% → 5 (favourable); ≥ 15% → 3 (typical); ≥ 8% → 2 (competitive); below 8% → 1 (very competitive) |

Findings and fixes:
- Topic out of scope → skip this funder or reframe into a topic the program lists.
- Not in an active call → wait for a call naming the topic, or ask the program officer (the funder's contact person) whether unsolicited applications are accepted. Not stated → check the current call and decide.
- Mechanism low/none → read what kinds of work the program funds; pick another program or reframe the aims.
- Stage low/none → compare with the funder's last three awards; adjust scope or pick a program for your stage.
- Geography low/none → check eligibility for your region; add an eligible lead partner or drop the funder.
- Team low/none → add a co-investigator, mentor or partner matching the funder's applicant profile.
- PI track record weak/none → add a co-PI or mentor with funded work in this area, or apply to a smaller early-career scheme first.
- Budget low/none → resize toward the typical award or split the scope.
- Acceptance below 8% → plan a resubmission and a backup funder; confirm the rate in published statistics.

Recommendation: topic out of scope → **SKIP**; ≥ 80% → **STRONG FIT** (proceed with high priority); ≥ 65% → **GOOD FIT** (proceed; fix the weakest dimensions); ≥ 50% → **MARGINAL FIT** (consider another funder first); below 50% → **POOR FIT** (find a better-aligned funder). Verdict PASS only if ≥ 65% and in scope, otherwise FIX. Next actions: the three dimensions with the lowest score ÷ max that are below max. Remind the student that the score summarises their own judgments and is not checked against the funder.

### Workflow 2: Check proposal structure against the funder type

Input: funder type (NIH, NSF, SBIR, foundation, DARPA or generic) and the section list (name, pages, drafted yes/no).

| Funder type | Required sections | Recommended | General page limits |
|---|---|---|---|
| NIH | Specific Aims; Research Strategy; Bibliography; Biosketches; Budget; Budget Justification | Resources / Environment; Letters of Support | Specific Aims 1; Research Strategy 12 (R01; R21/R03 6); Biosketches 5 |
| NSF | Project Summary; Project Description; References Cited; Biographical Sketches; Budget; Budget Justification; Current and Pending Support; Data Management Plan | Facilities, Equipment, and Other Resources; Postdoc Mentoring Plan | Project Summary 1; Project Description 15; Biographical Sketches 3; Data Management Plan 2; Postdoc Mentoring Plan 1 |
| SBIR/STTR | Cover Sheet; Project Summary; Technical Narrative; Commercialization Plan; Key Personnel; Budget; Budget Justification | Facilities; Letters of Support | Technical Narrative 12; Commercialization Plan 12 |
| Foundation | Cover Letter; Executive Summary; Problem Statement; Project Description; Goals and Measurable Outcomes; Timeline; Team; Budget | Sustainability Plan; Logic Model / Theory of Change; Letters of Support | Executive Summary 1 |
| DARPA | Title Page; Executive Summary; Heilmeier Catechism; Technical Approach; Schedule + Milestones; Personnel + Capabilities; Budget; Budget Justification | Statement of Work; Risk Assessment | Executive Summary 2 |
| Generic | Summary; Problem; Approach; Team; Budget; Timeline | Outcomes; Risks; References | none |

Match section names ignoring case, extra spaces and "/". Findings:
- **fail:** a required section is missing (fix: add it); a section is over its page limit (fix: cut the excess pages; "general limit, check the call").
- **warn:** a recommended section is missing (add it or confirm the call does not want it); a limited section has no page count (declare it); a section is listed twice (merge or rename).
- **info:** sections not yet drafted (list up to five).

Add the funder-type notes: NIH — Specific Aims is the most important page; a public project summary is needed separately. NSF — the Project Summary needs Overview, Intellectual Merit and Broader Impacts, and the Project Description must address both; a Postdoc Mentoring Plan is required if postdocs are budgeted. SBIR — the commercialization plan is judged alongside technical merit; check phase budget and duration limits. Foundation — measurable outcomes and sustainability matter; indirect costs are often capped at 10–15%. DARPA — answer all seven Heilmeier questions explicitly; incremental work is the wrong funder. Verdict: PASS if no fail or warn, else FIX with counts.

### Workflow 3: Audit the budget

Input: project title, duration in years, indirect (overhead) rate %, optional salary cap; personnel lines (name, role, annual salary, effort % for each year, fringe % = benefits on top of salary, justification written yes/no); non-personnel amounts per year for equipment, supplies, travel, publications, computing, subawards, other.

Checks:

| Severity | Check | Fix |
|---|---|---|
| fail | No personnel line with role "PI" | Add the PI with their effort |
| fail | A person's effort list does not have one value per year | Give exactly one value per year |
| fail | Any effort below 0% or above 100% | Correct it; total effort across all sources cannot exceed 100% |
| fail | PI effort averages under 10% (heuristic: too thin to lead) | Raise to at least 10–15% or name a co-PI who leads day to day |
| warn | PI effort averages 10–15% (heuristic: invites reviewer doubt) | Justify it explicitly or raise it |
| warn | PI effort averages over 70% (heuristic) | Confirm total effort across all awards is at most 100% |
| warn | A personnel line has no justification | Write role, effort and tasks in the justification |
| warn | Fringe 0% | Enter the institution's rate (not applicable for unpaid student roles) |
| info | Fringe above 50% (heuristic: unusual) | Confirm with the grants office |
| warn | Salary above the cap supplied | Budget at the cap; the institution covers the rest |
| fail | A non-personnel category does not have one amount per year, or has a negative amount | Fix the list |
| warn | Equipment above $100K in any year (heuristic) | Argue why shared equipment cannot be used, or lease |
| info | Travel is zero in every year | Add dissemination travel or say why none is needed |
| warn | Travel above $30K in any year (heuristic) | List trips, travellers and unit costs |
| info | Subawards above 0 | Collect each partner's budget, justification and signed commitment |
| warn | Indirect rate 0% | Enter the negotiated rate, or cite the funder's no-indirect policy |
| info | Indirect rate above 75% (heuristic: unusual) | Confirm the rate agreement |

Totals (show the working, or use a code tool if available): direct = Σ over people and years of salary × effort% × (1 + fringe%) + Σ of all non-personnel amounts; indirect = direct × rate (applied to all direct costs, with no base exclusions, which overstates it when equipment or large subawards are excluded in reality); total = direct + indirect. Sort findings fail, warn, info; next actions are the first three non-info fixes. Verdict: PASS if no fail or warn, else FIX with counts.

Also check the red flags in the reference (all-trainee team, equipment dominating year 1, flat multi-year budgets, unexplained supply jumps, travel not matching the scope).

### Narrative and review

- Write to the funder's mental model, not a generic "good grant" (NIH five criteria; NSF intellectual merit plus broader impacts; DARPA Heilmeier; SBIR commercial path; foundations mission fit and measurable outcomes; corporate relevance to the sponsor; crowdfunding story and community appeal).
- Test the idea with the **Heilmeier catechism**: what are you trying to do; how is it done today and what are the limits; what is new and why will it succeed; who cares and what difference will success make; what are the risks and mitigations; how much will it cost and how long will it take; what are the mid-term and final outcomes. A proposal that cannot answer all seven crisply is not ready.
- For "audit my draft": check fit assumptions, structure, narrative (compelling problem, novel approach), budget, team credentials, and read for jargon, vague claims and unjustified assumptions.
- For "choose between two calls": score both; if close, prefer the earlier deadline or smaller effort; avoid submitting the same work to both in one year unless the funders are independent.
- Anti-patterns: applying without fit; one generic proposal for several funders; budget not matching scope; vague significance; no risk discussion; team lacking key skills; submitting at the last minute.

## Output

```markdown
# Funder fit: <funder> <program>
Project: ...
Score: 72/100 (72%), from your own judgments

| Dimension | Score | Max | Basis |
|---|---|---|---|
| topic alignment | 12 | 20 | in scope but not in an active call |
| ... |

Findings:
- topic alignment [topic_in_active_rfp: false] -> Wait for a call naming the topic, or ask the program officer ...

Next actions:
1. Raise topic alignment (12/20): ...

FIX: GOOD FIT: proceed; address weakest dimensions
```

Structure check: `# Structure check (<type>): <title>`, sections read, then lines like `- [fail] Research Strategy: pages: 17 (general limit 12 page(s); check the solicitation) -> Cut 5 page(s) from Research Strategy.`, and `FIX: fail n, warn n, info n`.
Budget audit: title, personnel lines read, duration and rate, direct / indirect / total with the note on how they were computed, findings as `- [severity] line: input (rule) -> fix`, next actions, and the verdict line.

## Limits of the phone version

The original runs three Python tools (funder fit scorer, structure validator, budget checker) on JSON files. Here Claude applies the same scores, section lists, page limits, thresholds and messages to tables the student fills in, and computes budget totals in the chat. Funder calls are read only if web search is on or the student pastes them.
