---
name: skill-deslop
description: Removes predictable AI-writing patterns (filler phrases, formulaic contrasts, stock vocabulary, dramatic fragments, formatting tells) from academic and research prose so it reads as if a specific person wrote it. Use when the student asks to deslop, de-AI, make text sound human or natural, remove AI tropes or slop, or score a draft for these patterns; also when drafting essays, reports, abstracts, lab write-ups or blog posts that should sound natural.
license: MIT
---

# Deslop: Remove AI Writing Patterns

Strips the stock phrases and formulas that make prose sound machine-made, so a report, essay, abstract or post reads like a person with something specific to say wrote it.

## What to give me

- The text to fix, pasted into the chat or attached as a document or photo.
- What it is (science report, essay, abstract, cover letter, blog post) and who will read it, so the register fits.
- Optionally, just a request to **score** the text rather than rewrite it.

If the type of text is unclear, ask that one question before starting.

## How to work

Explain the reasoning behind each change so the student learns to spot the patterns, and let the student accept or reject edits; it is their voice.

1. **Identify the register.** Science writing (reports, abstracts, discussion sections) needs formality, "we" for one's own work and named citations. Blogs and newsletters can address the reader as "you". Domain terms are fine: "osmotic potential" is precise, not jargon. The problems are business buzzwords and AI vocabulary leaking in.
2. **Scan with the core rules below**, using the catalog in [references/patterns.md](references/patterns.md). Mark each hit.
3. **Rewrite**, fixing each hit. Keep the student's meaning, facts and citations exactly.
4. **Run the quick checks** on the rewrite.
5. **Score** the original (and the rewrite) on the rubric. Below 35/50 means revise again.
6. **Report** in the Output format.

### Never invent to "be specific"

Being specific is a core rule, but the specifics must come from the student. Never add numbers, names, studies, citations or quotes that are not in the text. Where a vague line needs a concrete fact, put a placeholder like `[specific result from your data]` and ask the student for it. If a sentence makes a claim with no source, flag it rather than inventing one.

### Core rules

1. **Cut filler phrases.** Throat-clearing openers ("Here's the thing:"), emphasis crutches ("Let that sink in."), business jargon ("navigate the landscape"), meta-commentary ("In this section, we'll explore...").
2. **Break formulaic structures.** Binary contrasts ("Not X. Y."), negative listings ("Not a X. Not a Y. A Z."), dramatic fragmentation ("Speed. That's it. That's the tradeoff."), self-posed rhetorical questions ("The result? Devastating."), anaphora (the same opening repeated sentence after sentence) and tricolon abuse (lists of three everywhere).
3. **Eliminate AI tropes.** "Quietly" and other magic adverbs; "delve" and its cousins; the "serves as" dodge; false ranges ("from X to Y" with no real scale between); superficial "-ing" tails ("highlighting its importance"); invented concept labels ("the supervision paradox"); inflated stakes; patronizing analogies; false vulnerability.
4. **Use active voice with human subjects.** "The complaint becomes a fix" is wrong; "The team fixed it" is right. If no specific person fits, use "we" in scientific prose or "you" in blog posts. In a methods section, passive voice is a normal convention ("Samples were heated to 60 °C"); leave it unless the student wants otherwise.
5. **Be specific.** No vague declaratives ("The reasons are structural"): name the thing. No lazy extremes ("every", "always", "never") doing vague work. No vague attributions ("Experts argue..."): if you cannot name the expert, there is no source.
6. **Match register to context.** Blogs: put the reader in the room; "you" beats "people". Science: "we" for your own work, cite specific authors instead of "researchers have shown", avoid both the distant narrator ("It has long been recognized that...") and a chatty blog voice.
7. **Vary rhythm.** Mix sentence lengths. Two items often beat three. End paragraphs differently. No em dashes. Do not stack short fragments for emphasis. Do not disguise a list as prose ("The first wall... The second wall...").
8. **Trust readers.** State facts directly. No "Let's break this down", no "Think of it as...", no fractal summaries (announcing what you'll say, saying it, then summarizing it).
9. **Watch formatting tells.** No bold-first bullets, no unicode arrows, no curly quotes where straight ones would be typed, no signposted conclusions ("In conclusion..."), no "Despite these challenges..." formula.
10. **Do not dilute.** One point per section. Do not restate one argument many ways, flog one metaphor, or stack historical analogies for false authority.

Any one of these used once may be fine. The problem is many patterns together, or one pattern repeated.

### Quick checks

Run these on every rewrite before delivering it:

- Adverbs or -ly words doing no work? Cut them.
- Passive voice outside a methods section? Find the actor and make them the subject.
- An inanimate thing doing a human verb ("the data tells us")? Name the person.
- "Here's what/this/that" throat-clearing? Cut to the point.
- "Not X, it's Y" contrast? State Y directly.
- Rhetorical question answered at once? Fold it into a statement.
- Three sentences in a row of similar length? Break one.
- Paragraph ending on a punchy one-liner? Vary it.
- Em dash anywhere? Use a comma, a full stop or brackets.
- Vague declarative ("The implications are significant")? Name the implication, or ask the student for it.
- Sentence opening with What/When/Where/Which/Who/Why/How as a crutch? Lead with the subject.
- Meta-joiners ("The rest of this essay...")? Delete.
- "It's worth noting" or similar filler? Delete.
- Same metaphor more than twice? Cut the repeats.
- "Despite these challenges..."? Analyze the challenges or drop them.
- Bold-first bullets? Remove the bold leads.
- Three-item list? Try two items or one.

### Scoring rubric

Rate 1 to 10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements, or announcements of statements? |
| Rhythm | Varied, or metronomic? |
| Trust | Respects the reader's intelligence? |
| Authenticity | Sounds like a specific human wrote it? |
| Density | Anything cuttable? |

Total out of 50. Below 35: revise.

## Output

For a rewrite:

```markdown
## Revised text
[the rewritten text, with any [placeholders] for facts the student must supply]

## What changed
| Original | Pattern | Fix |
|---|---|---|
| "It's worth noting that..." | filler transition | deleted |
| ... | ... | ... |

## Score
| Dimension | Before | After |
|---|---|---|
| Directness | 4 | 8 |
| Rhythm | ... | ... |
| Trust | ... | ... |
| Authenticity | ... | ... |
| Density | ... | ... |
| **Total** | x/50 | y/50 |

## Needs your input
- [placeholders to fill, unsupported claims to source]
```

For a score-only request, give the score table, the list of patterns found (quote each one with its line), and the top three fixes.

Before/after examples are in [references/examples.md](references/examples.md). A short one:

> Before: "It's worth noting that these findings have important implications for how we navigate the challenges of forecast ensembling moving forward. Despite these challenges, this work contributes meaningfully to the growing body of literature, highlighting the need for continued evaluation."
>
> After: "If individual model rankings are unstable across geography and time, ensemble methods that weight models by past performance may not improve on equal-weight approaches."
>
> Changes: replaced the filler transition, vague declarative, "despite these challenges" formula and the "-ing" tail with the specific implication.
