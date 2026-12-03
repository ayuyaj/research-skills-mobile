# Research contract: cards, records and gates

The contract keeps track of: what question is studied, what evidence exists, what claim that evidence allows, what is still uncertain, and what to do next.

## Research Question Card

Use when a vague idea becomes a research direction. Always produce one at the start of a project.

```markdown
## Research Question Card

Question:
Type: exploratory | confirmatory | applied
Hypothesis:
Why it matters:
Current evidence:
Missing evidence:
What would support it:
What would falsify it:
Minimal next action:
Decision: explore | read more | run experiment | stop
```

Decision meanings:
- **explore**: the question may be valuable but still lacks basic literature or clear boundaries.
- **read more**: key related work, a baseline (the standard method to compare against), a dataset or a metric must be found first.
- **run experiment**: the question, hypothesis, supporting evidence and a minimal experiment are clear enough.
- **stop**: importance, novelty, feasibility or evidence is not enough to keep investing.

Writing rules:
- Not just "worth studying": say *why*.
- Not just "needs more experiments": name the *smallest next experiment*.
- Not just "supported by literature": list current and missing evidence.
- Never write an exploratory question as if it were a confirmed conclusion.

## Evidence Record

Use for each paper, note, dataset or experiment output that the project relies on.

```markdown
## Evidence Record

Evidence ID: ER-YYYYMMDD-shortslug-NN
Source:
Source type: full paper | preprint | dataset | experiment artifact | project note | abstract-only | webpage placeholder
Supports:
Contradicts:
Method / dataset / metric:
Limitation:
Project relevance:
Claim strength: speculative | observed | supported | strong
```

ID rules: format `ER-YYYYMMDD-shortslug-NN` (e.g. `ER-20260513-plantlight-01`); unique within the project; readable slugs, never vague IDs like `E1` or `paper1`; reuse the same ID whenever the same evidence is referred to again.

## Claim Candidate

Use when an analysis or synthesis suggests wording that may later go into a report or paper.

```markdown
## Claim Candidate

Claim:
Source evidence: (Evidence IDs)
Allowed wording:
Forbidden stronger wording:
Uncertainty:
Next check:
Decision: keep | weaken | revise | discard
```

## Source trust levels

- **Full paper / preprint**: can support observed, supported or strong claims when the method, dataset, metric and limitation are named.
- **Dataset / experiment artifact**: can support project claims when the unit of analysis, metric, origin and limits are named.
- **Project note**: can support hypotheses and plans, not literature-backed claims, unless linked to separate evidence records.
- **Abstract-only / webpage placeholder**: only for discovery and the To-Read list. Never use it to support a conclusion until replaced by the full paper, preprint or a verified artifact.

## Claim strength rules

- **speculative**: plausible idea; weak or indirect evidence only.
- **observed**: seen in a paper, note or experiment, but not yet enough for a lasting conclusion.
- **supported**: backed by explicit evidence such as a paper result or experiment.
- **strong**: supported by several independent pieces of evidence or statistically rigorous project evidence.

Never raise a claim's strength without naming the evidence that justifies it.

## Claim promotion gate

Before a claim goes into a report, manuscript or plan as a conclusion, check:
1. It has at least one Evidence Record ID.
2. The source type is strong enough for the claim.
3. The claim strength has not been quietly upgraded.
4. Allowed wording and forbidden stronger wording are both recorded.
5. Contradicting or missing evidence is kept.

If any item fails, keep the claim as a hypothesis, motivation, warning or To-Read item.

## Proposal readiness gate

Write a full research proposal only when all are true:
- one Research Question Card is selected;
- current evidence justifies the question and the method;
- missing evidence is explicit and can realistically be obtained;
- the minimal next action is more specific than "read more";
- citations or evidence records exist for the key motivation claims.

Otherwise produce the Research Question Card, a gap note or a short intake summary instead, and say which condition failed.
