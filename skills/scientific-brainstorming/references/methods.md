# Brainstorming and elicitation methods

Methods are process choices, not creativity guarantees. The best-supported finding from classic laboratory studies is narrow: face-to-face groups often produce fewer distinct ideas than the same number of people working alone and pooling their lists, mainly because of turn-taking (production blocking). That does not mean working alone is always better for learning, combining knowledge, commitment or choosing. More ideas do not automatically lead to better choices: in one experiment, groups that worked separately produced more and more original ideas, but the ideas they selected were no better than those of interacting groups.

## Choose by purpose

| Need | Suitable pattern | Main caution |
|---|---|---|
| Broad first pool of ideas | Independent generation, then structured sharing | A bigger pool is not automatically a better decision |
| Equal say and same-day prioritizing | Nominal group technique (NGT) | Votes show the group's preference, not scientific truth |
| Repeated judgement from people in different places | Delphi | Agreement can settle around a shared bias |
| Uncertain numbers for a model | Structured expert elicitation | Expert opinion does not replace data |
| Explore many combinations | Morphological analysis | Some combinations are impossible or meaningless |
| Reframe an existing idea | SCAMPER or assumption reversal | Prompting tricks work differently in different contexts |
| Stress-test a shortlist | Red team, premortem, alternative explanations | Each criticism needs a response and an owner |

State why the chosen process fits the question, who is included, what people see beforehand, and how uncertainty and dissent will be kept.

## Independent-then-interactive generation (default)

1. Same neutral question, constraints and time for everyone.
2. Everyone writes ideas privately and in parallel.
3. Capture each idea before anyone sees anyone else's.
4. Pool ideas with stable IDs; optionally hide who wrote what.
5. Clarify in a round robin, without arguing for or scoring ideas.
6. A second private round after seeing the pool.
7. Cluster by a declared relation, keeping original wording.
8. Move to a separately announced evaluation phase.

## Nominal group technique (NGT)

1. **Silent generation**: everyone answers one precise question alone.
2. **Round-robin recording**: one item per person per turn until all are recorded.
3. **Clarification**: discuss meaning, not merit; merge only with the originators' agreement and keep a merge log.
4. **Independent rating or ranking** by private vote using rules set in advance.

Report the exact question, group size, how items were merged or removed, the rating rule, ties and abstentions, and the full distribution, not just the top items. Do not call a ranked list "validated", do not drop low-ranked safety concerns, and describe any changes to the standard procedure.

## Delphi

Repeated, usually anonymous rounds with controlled feedback between them. Useful when people are spread out or when status differences would dominate a live meeting. A minimal defensible design: say why Delphi fits; define who counts as an expert; pilot the questions; fix in advance the number of rounds or stopping rule, the feedback given, the consensus rule and how missing answers are handled; collect round 1 independently; feed back the distribution and anonymous reasons (not just an average); let people revise and explain; report drop-outs, disagreement and items without consensus. Consensus means this panel converged under this protocol; it does not show something is correct.

## Structured expert elicitation

For when a decision needs numbers or probability ranges, not just ideas: define the quantity and its units precisely; review the evidence first; choose experts for complementary knowledge and record conflicts; ask for plausible bounds and reasons **before** a central estimate (and do not offer an anchor); elicit individually before combining; record assumptions and what would change the estimate; combine with a declared method; test sensitivity; keep expert judgement clearly separate from data.

## Divergence and convergence

**Divergence** (widening): hold back judgement for a fixed time; vary scale, population, mechanism, measurement, time horizon and level of intervention; ask for alternatives that predict different observations; include "nothing is going on" and "measure first" options; capture assumptions while generating.

**Transition**: the facilitator explicitly closes generation, freezes the register and introduces the criteria.

**Convergence** (narrowing): clarify and cluster without erasing differences; define originality and usefulness for this decision; rate independently before discussing; show score distributions and reasons; run adversarial, evidence, feasibility and ethics reviews; revisit when criteria or evidence change. People often choose poorly from their own pools, and explicit criteria improve choices on the named dimension at some cost elsewhere, so keep several criteria and show the trade-offs.

## Prompt families (scaffolds, not validated methods)

**Assumption inventory and reversal.** List descriptive, causal, measurement, practical and value assumptions; mark each as evidenced, conventional, required or uncertain; reverse or remove one; ask what observation would follow and whether the reversal makes sense. A provocative reversal is not a plausible hypothesis.

**Scale and boundary shifts.** Vary the level (cell, organism, class, school, city), time scale and delay, population or setting, dose or intensity, and unit of measurement. Which mechanisms stay the same and which predictions change?

**Cross-domain analogy.** Write the mapping out: source system, target system, relation transferred, known mismatches, a testable implication, and the evidence needed before the transfer is believable. An analogy generates a question; it is not evidence. Check units, time scales, conserved quantities and whether things are observable; shared words alone are not a structural match.

**Morphological analysis.** Define independent dimensions of the problem (e.g. organism x stressor x measurement); list bounded options for each; generate combinations systematically; remove ones that break constraints (record why); sample the rest transparently if there are too many. An unlisted combination is not automatically novel.

**SCAMPER.** For an existing method: Substitute, Combine, Adapt, Modify, Put to another use, Eliminate, Reverse or rearrange. For each output add a mechanism, an expected observation and a way it could fail.

**Constraint ladder.** Three rounds: current real constraints; one negotiable constraint removed; one stricter constraint added (safety, cost, time, accessibility). Compare which ideas survive.

**Premortem and alternatives.** Imagine the favourite idea produced a confusing or harmful result. List causes across theory, measurement, sampling, doing the work, analysis and misuse. Then name at least two other mechanisms that would produce the same apparent success, and turn each into a check.

## Useful combinations

- Independent generation, then NGT clarification and rating, then adversarial review.
- Morphological analysis, then independent rating, then a feasibility gate.
- Human-first round, then disclosed AI counterexamples, then a second human-only round.
- Literature check, then assumption reversal, then an updated scoring matrix.

Never stack methods just to look rigorous; each stage needs a purpose, an output and a stop rule.

## Timed formats

**30-minute solo or pair session**
- 0 to 5 min, scope: one question, one decision it informs; real versus assumed constraints; any safety or ethics issue that needs a different process.
- 5 to 12 min, independent generation: silent writing, one idea per record, each with at least one assumption and one uncertainty. No searching and no AI in this round.
- 12 to 17 min, share and expand: read without ranking, clarify, then a 2-minute private round for additions and contradictions.
- 17 to 23 min, cluster and criteria: cluster by one declared relation; 3 to 5 criteria with directions and anchors; mark safety and ethics gates.
- 23 to 28 min, challenge: for each leading idea, one disconfirming observation and one alternative explanation; literature stays `not-checked` unless a real search was done.
- 28 to 30 min, log: choose the next information-gathering action, the owner and when to revisit.

**60 to 90-minute group session**: opening (purpose, limits, sequence; leaders hold back preferences), independent round (10 to 15 min), round robin plus second private round (15 to 20 min), clustering with a merge log (10 to 15 min), private ratings revealed as distributions (10 min), challenge and gates (15 min), close with dispositions, dissent, tasks and a revisit date.

**Asynchronous (group chat or shared doc)**: freeze the prompt and deadline; collect entries without showing the pool; release the anonymized pool to everyone at once; collect clarifications and second-round ideas; publish the merge log and let originators contest merges; collect ratings and reasons privately; return distributions and dissent; one revision round.

**Literature-aware reopening**: freeze the human-first set; search for each shortlisted idea; separate located evidence, interpretation and unknowns; record limits and null findings; give everyone the same evidence summary; run a new private round for revisions and alternatives; link new ideas to their parent IDs without overwriting the originals.

## Stop conditions

Pause or end when: the question cannot be scoped without confidential details; a perspective essential to safety or interpretation is missing; a health, ethics, safety, legal or school-rules gate is triggered; people cannot disagree safely; criteria or weights are being changed to favour a known option; the literature check is too thin to support a novelty claim; or the person who decides is absent.
