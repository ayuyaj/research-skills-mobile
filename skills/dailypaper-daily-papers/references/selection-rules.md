# Selection rules and recommendation page

## Interest profile

Ask the student for these once and reuse them. Show the profile back before scoring.

| Setting | Meaning | Example |
|---|---|---|
| Keywords | Topics that make a paper relevant | world model, JEPA, dexterous manipulation, reinforcement learning |
| Negative keywords | Topics that rule a paper out | medical imaging, recommendation system |
| Domain-boost keywords | Broader field words that add a little | robot, embodied, simulation |
| arXiv categories | Where to look on arXiv | cs.RO, cs.LG, cs.CV, cs.AI |
| Minimum score | Lowest score kept (this version's default: 2) | 2 |
| Papers per day | Final list length per day (default 10) | 10 |

The original's default interests were LLM reinforcement learning, RL infrastructure, world models/JEPA, dexterous manipulation and physics simulation; use these only if the student says they share them.

## Keyword score (per paper)

Text = title + abstract, lower-case. A short alphanumeric keyword must match a whole word (`rl` does not match "control"); multi-word or non-ASCII keywords match as substrings.

1. **Negative keyword anywhere** → reject (score −999).
2. **Each positive keyword**: +3 if in the title; otherwise +1 if in the abstract.
3. **Domain boost**: +2 if two or more domain-boost keywords appear; +1 if exactly one.
4. **Trending boost** (Hugging Face trending papers only):
   - If the paper has at least one keyword or domain hit: +3 for ≥ 10 upvotes, +2 for ≥ 5, +1 for ≥ 2.
   - If it has no relevance hit: +1 only for ≥ 20 upvotes (so popular but off-topic papers rarely get in).

Show the score breakdown for the selected papers in a compact table if the student wants to see why something was picked.

## Merge, dedup and selection

1. Merge by arXiv ID (format `YYMM.NNNNN`); keep the higher-scoring copy.
2. **Single-day mode**: drop papers already recommended before (earlier lists the student pasted, or earlier in this chat). Weekend exception: a trending paper with ≥ 5 upvotes may come back, marked "re-recommended (first recommended on <date>)".
3. **Multi-day mode**: no history dedup.
4. Keep papers with score ≥ minimum; sort by score; keep a pool of about 2 × the final count.
5. Choose the final list by reading the abstracts against the interests: up to papers-per-day × number of days.
6. If the relevant pool is thin, recommend fewer. In single-day mode, already-recommended papers may fill up to 20 places only if marked as re-recommended. Never invent filler.

## arXiv figure URL rule

In arXiv HTML pages, an image `src` often already contains the versioned ID (e.g. `2607.04988v1/x1.png`).

| src value | Correct URL |
|---|---|
| `2607.04988v1/x1.png` | `https://arxiv.org/html/` + src |
| `figures/fig1.png` | `https://arxiv.org/html/2607.04988v1/` + src |

Never output a URL with the ID twice in a row (`…/2607.04988v1/2607.04988v1/x1.png`). Image numbers (`x1`, `x2`) do not always match figure numbers; match by caption.

## Recommendation page template

```markdown
# Paper recommendations: YYYY-MM-DD  (range: <today | last N days>)

**Interests:** <keywords>   **Excluded:** <negative keywords>
**Sources:** <HF daily, HF trending, arXiv cs.RO/cs.LG … | pasted list>
**Counts:** <found> found → <scored> after scoring → <deduped> after removing repeats → <N> recommended

## 🔥 Must read

### 1. <Title>
- **Authors / affiliations:** <…> (or "not listed")
- **Link:** <arXiv abs URL>   **Date:** <YYYY-MM-DD>   **Source:** <hf-daily | hf-trending | arxiv>  (<upvotes> upvotes)
- **Real-world experiments:** yes / simulation only / unclear (check full text)
- **What it does:** <plain-language method summary>
- **Why it matters to you:** <link to the student's interests>
- **What to reuse:** <idea, dataset, trick, code>
- **Scrutinize:** <claims that need checking, with reasons; unclear items marked "check full text">
- **Note:** <[[MethodName]] if a priority note was written>

## 👀 Worth a look
### …

## 🫠 Skip
- <Title> — <one-line reason>

## Re-recommended
- <Title> — first recommended on <date>; back because <trending, ≥ 5 upvotes>
```
