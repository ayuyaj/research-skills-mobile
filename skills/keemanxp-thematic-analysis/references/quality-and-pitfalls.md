# Quality checklist, pitfalls and thematic map

## 15-point quality checklist (adapted from Braun & Clarke, 2006, Table 2)

Run before the final write-up. State for every item whether it is met; fix the underlying issue for any that is not. This is an internal audit and does not go into the write-up.

**Transcription**
1. Data transcribed to an appropriate level of detail and checked against the recordings. A rigorous verbatim (orthographic) transcript is enough: every word, plus non-verbal sounds where they carry meaning (laughter, sighs, "um", "you know"). Spot-check transcripts made by someone else.

**Coding**
2. Each data item given equal attention (systematic, not just the most vocal participants).
3. Themes not generated from a few vivid examples (anecdotalism); coding thorough, inclusive and comprehensive.
4. All relevant extracts for each theme collated (choosing the most quotable comes later, in Phase 6).
5. Themes checked against each other and back to the original data set (both levels of Phase 5).
6. Themes internally coherent, consistent and distinctive.

**Analysis**
7. Data analysed (interpreted, made sense of) rather than paraphrased or described. Ask of every commentary paragraph: what does this add beyond paraphrase?
8. Analysis and data match: extracts illustrate the claims; extracts suggesting another reading are addressed.
9. The analysis tells a convincing, well-organised story that answers the research question.
10. Good balance between analytic narrative and extracts (too much extract = description; too little = unsupported claims).

**Overall**
11. Enough time given to every phase; nothing done "once-over-lightly". If the deadline is tight, say so honestly instead of producing a weak analysis.

**Written report**
12. Assumptions and approach clearly explained: all four upfront decisions in the Method section.
13. Good fit between the described method and the reported analysis (e.g. "inductive, semantic, realist" findings must not slide into latent ideology critique).
14. Language and concepts consistent with the epistemology (realist: experience, motivation, meaning; constructionist: discourse, construction, positioning).
15. The researcher is positioned as active; themes do not just "emerge". Avoid "themes emerged", "the data revealed", "patterns were discovered". Prefer "I/we identified three themes" or "the analysis produced three themes".

## Five common pitfalls (Braun & Clarke, 2006, pp. 25–26)

Audit the draft against each, one at a time, and mark every place a pitfall appears even partly.

1. **Failure to actually analyse the data.** A string of extracts with little narrative, or commentary that paraphrases. Fix: for each extract, say what it means and what it tells us about the research question. Test: cover the extracts and read only the commentary; it should stand alone as an argument.
2. **Using interview questions as themes.** Themes match the interview schedule one-to-one: sorting, not analysis. Fix: redo Phase 4 so themes cut across questions. If they still mirror the questions, the analyst has probably not yet broken out of the schedule's framing (less likely: the data really are thin).
3. **A weak or unconvincing analysis.** Overlapping themes, incoherent themes, themes resting on one or two extracts, a theme that does not capture most of the data it claims. Fix: redo Phase 5; merge, split, demote or discard. Three solid themes beat six weak ones.
4. **Mismatch between data and claims.** Claims the extracts do not support, or extracts that contradict them. Fix: for each claim ask whether the extract could be read differently, whether you are projecting, and which extracts you are ignoring. Acknowledge variation and contradictions.
5. **Mismatch between theory and claims.** E.g. a "realist, semantic" method followed by constructionist claims about patriarchal discourses, or a "constructionist" method that treats talk as a window onto inner experience. Fix: revise the analysis or the stated position so they match.

**Bonus failure:** not spelling out the method at all: which version of TA, the four decisions, how the six phases were applied, who coded (one analyst or several, how agreement was handled).

Pitfalls 1, 2 and 5 are usually fixed in the analysis (earlier phases), not the prose; 3 and 4 in Phases 5–6. Pitfalls 1 and 5 often occur together.

## Thematic map

Three maps over the analysis: initial (Phase 4, rough, may include themes later discarded), refined (Phase 5), final (Phase 6, polished, goes in the write-up).

The final map shows overarching themes (one shape), sub-themes (a different shape) and, where they exist, labelled relationships between themes (e.g. "in tension with"). It does not show codes, discarded themes, counts or decoration. Keep it readable in greyscale; do not rely on colour; keep labels short.

Mermaid template (renders in many markdown viewers; also readable as text):

```mermaid
flowchart TB
    T1([Deciding in the dark]) --- S1a[Sub-theme 1a]
    T1 --- S1b[Sub-theme 1b]
    T1 --- S1c[Sub-theme 1c]
    T2([Trusting the gut]) --- S2a[Sub-theme 2a]
    T2 --- S2b[Sub-theme 2b]
    T1 <-. in tension with .-> T2
```

Plain-text alternative:

```text
      (Deciding in the dark) <-- in tension with --> (Trusting the gut)
        /        |        \                           /        \
 [Sub 1a]   [Sub 1b]   [Sub 1c]                [Sub 2a]    [Sub 2b]
```

If the student wants an image for a document, Claude can write a short matplotlib script for Google Colab: ellipses for themes (light grey fill), rounded rectangles for sub-themes (white fill), dark edges, serif font, lines from each theme to its sub-themes, optional labelled double arrows between related themes, saved as PNG at 300 DPI on a white background.

Caption example:

> **Figure 1.** Final thematic map showing two overarching themes ("Deciding in the dark" and "Trusting the gut") and the five sub-themes that constitute them. Sub-themes within each overarching theme are presented in no particular order.
