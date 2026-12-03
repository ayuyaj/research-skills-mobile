# Version comparison and re-review

Use when comparing two or more drafts, review rounds or score changes.

## Two questions, two scorecards

1. **Relative progress**: is the new version better than the old one, under the same rules?
2. **Absolute readiness**: does the new version meet the target venue's current standard?

A paper can improve a lot and still be below the bar. Report confidence and comparability as a third, separate field. Never merge the two scorecards into one number.

### Relative-progress scorecard

For each frozen dimension: historical score, current score, delta, weight, and the issue IDs that explain the delta.

Arithmetic checks (use a code or analysis tool if available; otherwise show the working):
- Every delta = current − historical.
- Weights are non-negative and sum to 1.
- Weighted delta = Σ (weight × delta).
- Classification uses frozen thresholds (default 0 and 0; `regressed_below` ≤ 0 ≤ `improved_above`): below the lower bound = regressed, above the upper = improved, otherwise unchanged.

### Absolute-readiness scorecard

Only the current version, against the stated venue, year, track and paper type. Use generic-7 (rubrics.md) or a verified venue form: per-dimension scores (1–5, `N/A` or `not assessed`, never 0), overall (1–10 or `not assessed`), decision threshold, remaining blocking evidence. If the venue standard changed since the old review, say so here; don't alter the progress scorecard. The two scorecards may use different dimensions; state the mapping.

## Freeze the comparison contract first

Before scoring (and before reading the revision, if possible) record: venue, year, track, paper type; dimensions and anchors; weights and overall mapping; reviewer roles and synthesis rule; decision thresholds; evidence standard; materials available for each version. Use the same contract for both versions. If both versions are already in the chat, don't claim a blind comparison.

## Three phases

1. **Freeze** the contract and inherited issue definitions.
2. **Evidence-only comparison**: read old, new and the differences; score both under the contract before reading the authors' explanations.
3. **Response reconciliation**: use the response letter only to find where changes are. A promise is not evidence and cannot relax a criterion.

For subjective judgments, compare in both orders (old→new and new→old) and settle differences from the text, not by averaging.

## Issue records

| Field | Values |
| --- | --- |
| first_seen_version | version or round where first recorded |
| status | unresolved / partially_resolved / resolved / not_applicable |
| origin | inherited / revision_regression / previously_undetected / newly_revealed_by_evidence / external_standard_change |
| applies_to | historical / current / both |
| affected_dimensions | frozen dimensions it changes |
| evidence | section, paragraph, line, figure, table, result or diff anchor |
| score_effect | per-version dimension or overall delta |

Provenance rules:
- `revision_regression`: the revision introduced a concrete defect; affects current only.
- `previously_undetected`: the weakness was already in the old version; applies to both unless now fixed.
- `newly_revealed_by_evidence`: new experiments expose a contradiction or instability; may lower the current score, citing that evidence.
- `external_standard_change`: belongs only to the new readiness review.

Re-check changed material plus the claims, figures and conclusions that depend on it. A spelling fix doesn't invalidate evidence; a change to the central premise widens the check.

## Score continuity

- If an inherited issue is resolved and nothing new contradicts it, that dimension must not go down.
- Every decrease cites an issue ID, current-version evidence, origin, affected dimension and delta.
- A newly noticed old issue cannot penalise only the new version.
- Never guarantee a higher score after revision.
- Don't change weights, roles, anchors or thresholds mid-comparison; if unavoidable, run a separate review labelled non-comparable.
- If inherited criteria can't be assessed, say numeric comparison is unavailable and give scoped findings; never encode `N/A` as 0.

## Compact output

```text
Comparison contract:
Relative-progress scorecard:
  Historical / current / delta / weight by dimension:
  Weighted progress delta and classification:
Inherited issues resolved / partial / unresolved:
New issue provenance:
Traceable score decreases:
Absolute-readiness scorecard:
  Current dimension scores:
  Overall score or stance and threshold:
  Remaining blocking evidence:
Confidence and comparability:
```

In the detailed report, section 12 uses the subheadings Relative Progress, Absolute Readiness, Confidence And Comparability in that order; issue status goes in section 14.
