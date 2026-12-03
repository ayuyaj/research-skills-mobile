---
name: dailypaper-daily-papers
description: Runs a daily paper-recommendation routine for keeping up with recent research - finds new papers (arXiv and Hugging Face Daily Papers) for today, the last 3 days or the past week, scores them against the student's interests, writes candid reviews sorted into must read, worth a look and skip, and turns the must-read papers into study notes. Use when the student asks for today's papers, papers from the past few days or week, or a reading list of new research on their topics.
license: Apache-2.0
---

# Daily Paper Recommendations

Finds the newest research papers on the student's topics, picks the most relevant ones, says honestly which are worth reading and why, and writes study notes for the best ones. One request runs the whole routine.

## What to give me

- **Time range**: "today's papers" (default), "past 3 days", "this week" (7 days) or "past two weeks" (14 days).
- **Interests** (first time only, then reused in the conversation): a few topic keywords (e.g. "world models", "dexterous manipulation"), any topics to exclude, and optionally arXiv categories (e.g. `cs.RO` robotics, `cs.CV` computer vision, `cs.LG` machine learning, `q-bio.NC` neuroscience).
- **Source of papers**: if web search is available, I find them. If not, paste a list: copy the arXiv "new submissions" page for a category or the Hugging Face Daily Papers page (titles plus abstracts is enough).
- Optionally, earlier recommendation lists, so papers are not repeated.

I ask for missing items one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (keywords, which papers get full notes). Explain terms like "preprint" (a paper shared before peer review) or "ablation" (an experiment that removes one part to see if it matters) the first time they come up.

Run the stages in order. Move to the next stage only when the previous one produced what it should; if a stage fails, keep the finished work and report which stage failed and why. Do not ask the student to start each stage separately; if they ask for just one stage, run only that one.

### Stage 1: Fetch candidates

1. Work out the date range: today, or the last N days ending today.
2. Collect papers from three kinds of source:
   - **Hugging Face Daily Papers** for each day in the range (community-curated, with upvotes).
   - **Hugging Face trending** papers (popular now, any date).
   - **arXiv** newest submissions in the student's categories, sorted by submission date. In multi-day mode, keep only papers dated within the range. In single-day mode do not filter by date strictly, because an arXiv daily batch spans 2–3 days.
   If web search or browsing is available, use it for these. Otherwise use the list the student pasted. Never invent papers, IDs, authors or upvote counts.
3. For each paper record: title, authors, affiliations (if shown), abstract, arXiv URL and ID, date, category, source (hf-daily / hf-trending / arxiv) and upvotes.

### Stage 2: Score and select

Apply the keyword score in [references/selection-rules.md](references/selection-rules.md) to every candidate: negative keywords reject a paper outright; keyword hits in the title count more than in the abstract; topic-area hits add a boost; trending upvotes add a boost only if the paper is relevant.

Then:
1. **Merge duplicates** by arXiv ID (the same paper from two sources), keeping the higher score.
2. **Remove repeats** (single-day mode only): drop papers already recommended in earlier lists the student gave or earlier in this conversation. Exception at weekends: a trending paper with 5 or more upvotes may be re-recommended, marked "re-recommended (first on <date>)". In multi-day mode, do not remove repeats; the student wants the whole period.
3. **Filter** out papers below the minimum score, sort by score, and keep a candidate pool of about twice the final number.
4. **Final selection**: read the pool's abstracts and choose the best matches to the student's interests, up to 10 per day in the range (e.g. up to 30 for 3 days). Keyword score orders the pool; your judgment of real relevance makes the final pick.
5. **Do not pad a sparse list.** If only 4 papers are truly relevant, recommend 4 and say so. A previously recommended paper may only fill gaps if clearly marked as re-recommended.

Show a short line: candidates found, after scoring, after dedup, selected.

### Stage 3: Enrich

For each selected paper, if web access is available, open its arXiv HTML or abstract page and note:
- Authors and affiliations (from the paper page; if not found, write "not listed", never guess).
- A 2–4 sentence method summary from the method or approach section (or the end of the introduction).
- Method or model names introduced.
- Section headings and figure captions, which hint at what was tested.
- Whether it reports **real-world experiments** (e.g. "real robot", "real-world deployment", "physical experiment") or only simulation.
- A link to the main overview figure, if one exists (follow the arXiv image URL rule in [references/selection-rules.md](references/selection-rules.md)).

Without web access, work from the abstract and mark these fields "from abstract only".

### Stage 4: Review and tier

Write a candid review of each selected paper and sort it into a tier:
- 🔥 **Must read**: directly relevant, with a real idea and convincing evidence.
- 👀 **Worth a look**: relevant or interesting, but evidence or relevance is weaker.
- 🫠 **Skip**: off-topic in practice, incremental, or claims far beyond its evidence. (⚠️ may mark a paper with a specific concern.)

Each review covers:
1. What the method does, in plain words.
2. Why it relates to the student's interests.
3. What the student could reuse or learn.
4. Which claims deserve scrutiny, and why.

Criticism needs evidence. Anything the abstract leaves unclear (missing ablation, baselines, real-world tests) is marked **"check full text"**, not reported as a flaw. Keep the authors' claims separate from your own judgment.

### Stage 5: Notes for must-read papers

For each 🔥 must-read paper (or the ones the student chooses, if there are many), write a full study note using the paper-reading method in [references/priority-note.md](references/priority-note.md): critical verdict first, then method, every figure, equation and table, experiments and concept links. This needs the full text: with web access, read the arXiv HTML or PDF; otherwise ask the student to attach the PDFs, or give a clearly labelled abstract-only note.

If a note for the same paper already exists in the conversation, link to it rather than writing it again.

## Output

1. The **recommendation page**, using the template in [references/selection-rules.md](references/selection-rules.md): date range, interests used, counts, then the papers grouped by tier with reviews.
2. The **priority notes** for must-read papers.
3. A one-line wrap-up: number of papers recommended, number of notes written, and anything that could not be done (e.g. "2 papers had no full text available").

If the app can create files, offer the page as `YYYY-MM-DD-paper-recommendations.md` and each note as `<MethodName>.md`; otherwise everything stays in the chat. The student can paste them into Obsidian or any notes app.

## Limits of the phone version

- The original ran scripts that called the arXiv and Hugging Face APIs, scored and deduplicated papers against a saved history file, scraped affiliations from HTML and PDFs, downloaded figures, and saved pages and notes into an Obsidian vault with refreshed indexes. Here searching depends on web access in the chat (otherwise the student pastes listings), history is the earlier lists the student provides, and results stay in the chat.
- The original could run on a schedule; the phone version runs only when the student asks.
- The optional paid ranking service from the original was dropped; Claude does the final selection itself.
