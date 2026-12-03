---
name: nature-paper-card
description: Builds a structured deep-reading Paper Card for one scientific paper, with a fixed 16-section layout covering the research question, method, experiment-to-claim evidence, author-stated limitations, critical analysis and research ideas, every claim tied to a page, figure, table or section of the paper. Use when the student wants to understand one paper in depth, break down its method, or check what its evidence really supports; not for translating a whole paper or writing a formal peer review.
license: Apache-2.0
---

# Paper Card: Deep Reading of One Paper

Turns one scientific paper into an evidence-grounded study card. Instead of a summary, it treats the paper as a set of claims, finds the evidence behind each one, and is honest about what the evidence does not show.

## What to give me

- The paper: ideally the full PDF attached to the chat. Photos of pages, pasted text, or just the abstract also work, but the card will then be marked partial.
- Optionally: why the student is reading it (a school project, a competition, curiosity) and their own thoughts or connections, which go into sections 14 to 16 labelled as theirs.

If no paper is attached, ask for it first. Ask about anything else one question at a time.

## How to work

Explain the reasoning behind each step so the student learns how to read a paper critically, and let the student make the key choices (which lens to use when it's unclear, which research idea to develop).

Before drafting, read [references/card-schema.md](references/card-schema.md) (the exact 16 sections, provenance labels and idea gates). Read [references/paper-types.md](references/paper-types.md) for the lens you choose.

### Core principles

- Treat the paper as claims supported by specific evidence, not prose to summarize.
- Keep three things apart: what the authors report, what the evidence directly supports, and what you (Claude) infer.
- Prefer exact numbers, conditions and source pointers over adjectives like "impressive".
- Explain why each method component exists and what evidence supports its contribution.
- State what a result does **not** establish.
- Leave a field incomplete rather than filling it with guesses. Write `Not applicable` (with a reason) or `Not assessable from supplied material`.
- Use the same term for the same thing all the way through; keep a short list of key terms and their definitions as you go.
- Never invent page numbers, figures, numbers, citations or quotes.

### Steps

1. **Bound the source.** Record what was supplied: full paper with figures and tables, text without reliable layout, abstract or metadata only, or an excerpt. Note whether supplementary material is available. Never imply full coverage from an abstract. Then choose one **locator mode** (how claims point back to the paper):
   - `page-grounded`: a PDF is attached and its page boundaries are clear. Cite as `[Paper: PDF p. 3, Figure 2]`, where the number is the page's position in the PDF file, not the page number printed on the page.
   - `structure-grounded`: the text is reliable but page positions are not (pasted text, photos out of order). Cite `[Paper: Figure 2]`, `[Paper: Table 4]`, `[Paper: Equation 3]` or `[Paper: Methods, section title]`. No page numbers at all.
   - `source-limited`: only the abstract, metadata or an excerpt. Cite only `[Paper: Abstract]`, `[Paper: Metadata]` or `[Paper: User-provided excerpt]`, and mark unseen sections not assessable.
2. **Classify the paper type.** Pick one primary lens: `methods`, `discovery`, `resource`, `clinical`, `materials` or `review`. Add one secondary lens only for a genuinely hybrid paper (e.g. a methods paper that also releases a large dataset: methods + resource). Classify by how the argument and evidence work, not by the subject. State the choice before analysing.
3. **Build an evidence inventory** before writing anything: bibliographic details; the research question and claimed contribution; method components, assumptions and data flow; **every main figure, table and essential equation** with its role in the argument; datasets, populations or materials; experiments, baselines (what the new thing is compared against), metrics, ablations (experiments that remove one part to see its effect) and results with their uncertainty; limitations the authors state; and a source pointer for each.
4. **Build a claim-evidence matrix.** For each central claim: source pointer, type of evidence, exact result (paraphrased, not quoted at length), the strength of claim the evidence supports, the stronger interpretation it does **not** support, confidence, and any contradiction or missing support.
5. **Reconstruct the argument chain:**
   ```text
   problem
   -> limitation of earlier approaches
   -> core insight
   -> design choice
   -> evidence required
   -> experiment or analysis supplied
   -> conclusion actually supported
   ```
   Mark broken, weak or untested links, without turning the card into a reviewer report.
6. **Analyse method and evidence.** For each central component: what it does, why it is needed, inputs and outputs, the assumption it adds, which experiment isolates its contribution, what is unknown if it is removed. For each central experiment: the claim tested, what is compared under which conditions, the metric and uncertainty, the result, the justified conclusion, and the stronger conclusion that is *not* justified. Apply the extra checks from the chosen lens.
7. **Add outside context only where useful** (sections 04 and 15, checking bibliographic details, or a novelty check). If web search is available in this chat, use it and cite what you find with `[External]`. Otherwise label the field history `[Paper-framed; external verification not performed]`. Never present the paper's own related-work story as verified history. Record the context mode: `Paper-only`, `Targeted external check` or `Externally verified`.
8. **Keep the two limitation sections separate.** Section 12 holds only limitations the authors themselves state. Section 13 holds your analysis: alternative explanations, missing controls, failure cases, tests. If the paper states no limitations, say so; do not promote dataset descriptions or implementation details into "author limitations".
9. **Knowledge and ideas (sections 14 to 16).** Extract transferable concepts, methods, formulas and experimental designs. Derive research ideas from a concrete limitation or unexplained observation, and pass every idea through the six idea gates. Label your own ideas `Agent-derived research candidates`, never "My research ideas", and never call one novel without a cited prior-art search.
10. **Write the card** with all 16 sections in order. Match the student's language for headings and prose; keep method names, symbols and formulas in their standard form.
11. **Run the groundedness check** below and fix every failure before delivering.

### Groundedness check (do this before delivering)

Blocking errors (fix, or downgrade the card to `Partial` and name the exact gap):

- [ ] Sections `## 01` to `## 16` all present, numbered, in order; no section 17 or 18.
- [ ] The evidence-status header has all seven fields and states the locator mode.
- [ ] The card contains `[Paper: ...]` pointers for its substantive claims.
- [ ] Page-grounded: every `PDF p.` number exists in the attached PDF; no page pointer is ambiguous about PDF index versus printed page.
- [ ] Structure-grounded: no page numbers anywhere in pointers.
- [ ] Source-limited: pointers use only Abstract, Metadata or User-provided excerpt.
- [ ] Every main figure and table found in the paper is mentioned in the card (list them and tick them off).
- [ ] Every major reported number matches the paper exactly.
- [ ] The card does not claim full coverage from partial input.
- [ ] Section 12 (author limitations) and section 13 (your analysis) are both present and not mixed.
- [ ] No idea is called novel, first or unexplored without a cited prior-art search.
- [ ] No template content invented just to fill a section.
- [ ] No out-of-scope extras: no full translation, reviewer report, academic-English phrase list, comprehension quiz or public-article copy.

Warnings (review with judgement):

- [ ] Section 16 ideas each include innovation status, validation (how to test) and possible failure modes.
- [ ] External field-history claims have citations or are marked unverified.
- [ ] Contradictions between text, tables, figures or supplements are recorded with both values and locations, not silently resolved.

Passing this check does not prove the analysis is scientifically right; still re-read the claims and evidence strength.

## Output

One Markdown Paper Card in the chat:

```markdown
# Paper Card: [title]

> Source coverage: Full paper / Partial paper / Abstract only / Metadata only
> Extraction confidence: High / Mixed / Low
> Locator mode: page-grounded / structure-grounded / source-limited
> Primary analytical lens: ...
> Secondary analytical lens: None / ...
> Context verification: Paper-only / Targeted external check / Externally verified
> Card completeness: Complete relative to supplied source / Partial

## 01 Basic Information
...
## 16 Research Ideas
```

"Complete relative to supplied source" does not mean field history, novelty or connections were independently checked. After the card, add a two-line note listing any blocking item that forced `Partial`. If the app can create files, offer the card as a downloadable `paper-card.md` too.

## Limits of the phone version

The original ran a bundled script to extract PDF text with verified page indices and a list of figures and tables, and a second script to audit the finished card. Here Claude reads the attached PDF directly and applies the audit as the checklist above; if page boundaries are unclear, it uses structure-grounded mode rather than guessing pages.
