# Memo format, names, index and evidence conventions

Each memo is one markdown document with a structured header. The memo index is a table of contents for the memo bank. Memos are kept separate from any record of what tools did.

## Naming

```
<type>-<slug>-<YYYY-MM-DD>
```

- `<type>`: `definitional` | `comparative` | `reflexive` | `integrative` | `decision`.
- `<slug>`: short lowercase-hyphenated subject: the code, category or comparison (e.g. `causal-coherence`, `agency-vs-control`).
- Date only (memos are day-grained); two memos on the same day get different slugs.

Examples: `definitional-causal-coherence-2026-06-08`, `decision-split-EXTRINSIC_MOTIVATION-2026-06-08`, `reflexive-ai-disagreement-batch3-2026-06-08`.

The name is the memo's **slug**, used in `[[...]]` links. As a file it gets `.md` added.

## Header

```markdown
---
memo_type: definitional | comparative | reflexive | integrative | decision
title: <human title>
date: <YYYY-MM-DD>
codebook: <name> v<version>
concerns:
  codes: [<code ids>]
  categories: [<category names, if any>]
  units: [<unit_ids cited, if any>]
sources:              # evidence the memo is grounded in
  - <e.g. "coded excerpts pasted 2026-06-08, batch 3" / "disagreement list from second coder">
links: [<other memo slugs>]
status: draft | owned   # "owned" once the researcher has edited and accepted it
---

<body: the scaffold for this type from memo-types.md>
```

- `concerns` ties the memo to codes, units and categories, so the bank can be browsed by code.
- `status: draft` means it still contains unedited drafted interpretation. Write `draft`; only the researcher changes it to `owned`.

## Linking

- Link related memos with `[[memo-slug]]` in the body and in `links:`. A link to a memo not yet written is fine: it marks a memo worth writing. Link generously; memos build on memos.
- Write code labels in backticks (`` `causal_coherence` ``) and cite units by `unit_id`, so the memo can be checked against the codings.

## Memo index

One row per memo; the index holds only pointers, never memo content.

```markdown
# Memo index

| Date | Type | Title | Concerns | Status |
|---|---|---|---|---|
| 2026-06-08 | definitional | Causal coherence boundary | `causal_coherence` | owned |
| 2026-06-08 | decision | Split EXTRINSIC_MOTIVATION | `EXTRINSIC_MOTIVATION` → `EXTRINSIC`, `PRESTIGE` | draft |
```

Longer banks may be grouped by type or by code.

## Marking drafted interpretation

```markdown
> [DRAFT — yours to own, edit, or delete] The split seems driven less by the
> data than by my discomfort with lumping prestige under extrinsic reward.
```

Verbatim quotes, codings, comparison tables and links are not marked. The `status: draft` header plus these markers make clear which sentences came from the assistant. The researcher removes the markers as they take ownership.

## Reading coded evidence

When the student pastes coded data, these conventions help pick memo-worthy cases:

- Typical columns: `unit_id`, `content` (the text), one column per code (`1` applies, `0` does not), `confidence` (0–1), `rationale`, `flagged_for_review`, `flag_reason`, `coder_id` (e.g. `human_lead`, `llm_<model>`).
- **Confidence** is the coder's estimated chance the coding is right. Default threshold **0.6**: below it, the unit is low-confidence. Under a constructivist frame, read low confidence as "where the coder hesitated", not as a defect.
- **Borderline** unit (genuinely uncertain or ambiguous): confidence below 0.6, or flagged for low confidence, contradiction (an inclusion and an exclusion rule both fired), a failed cross-check, or a rationale that argues for a different code; or a secondary code with mid-range confidence (0.5–0.7); or coder notes like "could also be", "ambiguous", "uncertain". Borderline units are good seeds for definitional and comparative memos.
- **Not borderline**: processing failures (unparseable output, invalid value, a quoted anchor not found in the text), and **negative cases** (fits no code). Negative cases that contradict a proposed relationship are seeds for integrative memos.
- **Quotes must be verbatim.** Before quoting, check the quote appears in the unit's text (ignoring differences in curly vs straight quotes, dashes and extra spaces). If a quoted anchor is not in the text, flag it rather than using it.
- Quotes stay in the original language of the data unless the student chooses to translate; mark translated quotes `[translated]`.
