---
name: litllm
description: Finds and ranks prior literature for a paper draft or research idea, using diverse search queries, debate-style ranking (arguments for and against citing each candidate, with a 0-100 score), threshold filtering, optional reference-of-reference expansion, BibTeX for kept papers and short per-paper summaries for a related-work section. Use when the student shares a paper, draft, abstract or idea and asks for related work, prior art, citations to consider, a literature search, to rank candidate citations, or to extract a bibliography. Not for summarizing a single paper or writing polished related-work prose.
license: MIT
---

# LitLLM: Literature Search and Citation Ranking

Helps the student find papers they could cite, decide which ones really matter, and get short summaries of the best ones, ready for writing a related-work section (the part of a paper that explains what others have already done). It produces ranked candidates and summaries, not the finished prose.

## What to give me

- The student's paper, draft, abstract or research idea: pasted text, an attached PDF, or a photo of a printed page.
- Optionally, a list of candidate papers they already have (titles and abstracts), if they only want ranking.
- Optionally, the title of their own paper (so it can be excluded if it turns up in search), and the field or level (school project, competition, university course).

Ask for missing inputs one at a time, starting with the paper or idea.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide the score threshold and which papers to keep.

Follow the four-step pipeline. The exact instructions and output formats for each step are in [references/pipeline-prompts.md](references/pipeline-prompts.md).

### Step 1: Generate search queries
Read the paper and write **8 diverse search queries**, each of at most 5 keywords, phrased as a person would type them into a search engine. Each query should target a different facet (method, application, problem domain, data, etc.) to maximize recall (finding as many relevant papers as possible). Give the reasoning for each query, with the sentences from the paper that justify it in quotes.

### Step 2: Fetch candidates
- **If web search is available in this chat:** run the queries against scholarly sources (Semantic Scholar, arXiv, OpenAlex or Google Scholar pages), about 10 results per query. Record for each candidate only what was actually found: title, authors, year, venue, an identifier (arXiv ID, DOI or OpenAlex ID) and the abstract. If a query returns nothing, simplify it into 2–3 broader queries of 3–5 terms with no quotes or AND/OR (the "query translator" rule).
- **Otherwise:** give the student the queries and ask them to search in a phone browser (Google Scholar, Semantic Scholar or arXiv all work) and paste back the titles and abstracts of promising results, a few queries at a time.
- **Remove duplicates** using arXiv ID, then DOI, then OpenAlex ID, then the lower-case title. Treat titles that differ only in punctuation or version as the same paper. Drop the student's own paper if it appears.
- Never invent a paper, author, year, identifier or abstract. A candidate with no abstract can be listed but cannot be ranked until an abstract is found.

### Step 3: Debate ranking
Rank candidates in batches of about 10 against the student's paper. For **every** candidate give:
- arguments **for** citing it, with supporting sentences quoted from its abstract;
- arguments **against** citing it, with supporting sentences quoted from its abstract;
- a score from 0 to 100 (an integer, in digits) for how likely the student's paper would cite it. A duplicate of the student's paper scores 0.

Base the arguments only on the abstract (or full text, if the student provides it). Do not claim things about a paper that its text does not say.

### Step 4: Filter and summarize
- Keep candidates scoring at or above the threshold (default **60**; let the student raise or lower it). Show the kept and dropped counts.
- Write BibTeX `@article` entries for kept papers using only verified metadata. Leave a field out rather than guess it, and mark entries the student should double-check.
- Summarize each kept paper in 4–6 bullets: problem, key contribution or method, main experimental setup or evidence, headline result, important limitations, and one sentence on its relevance for the related-work section. Summarize from the abstract unless the student attaches the full PDF, and say which was used.

### Optional: deep research (citation-graph expansion)
When the student asks to "find references of references" or go deeper: for each kept paper, look at the works it cites (from web search, or from the reference list of a PDF the student attaches), rank those new candidates the same way with a stricter threshold of **70**, add the ones that pass, and repeat once more at most (depth 2). Stop early if the list stops gaining relevant papers. Selection can use abstracts (default, cheaper) or full texts the student provides (slower, more accurate). Keep a visited list so no paper is ranked twice.

### Single-step utilities
- **Keywords only:** do Step 1 and return the queries with reasoning.
- **Rank only:** the student supplies candidates; do Step 3 (and Step 4's filter if asked).
- **Bibliography extraction:** find the reference section ("References", "Bibliography", "Works Cited") in the paper and list each cited work's title only (no authors, year or venue), skipping entries that are not papers or books.

## Output

Give the results in phases, so the student can check each one:

1. `Generated queries`: the 8 queries in a numbered list, plus reasoning with quoted sentences.
2. `Fetched papers`: a table of candidates (ID, title, year, source, has abstract yes/no), with the duplicate count removed.
3. `Ranked papers`: for each candidate, in this format:

   ```
   <arguments_for>
   [paper id]: [arguments for including the paper]
   Extracted Sentences: "Sentence 1", "Sentence 2"
   </arguments_for>
   <arguments_against>
   [paper id]: [arguments for not including the paper]
   Extracted Sentences: "Sentence 1", "Sentence 2"
   </arguments_against>
   <probability>
   paper_id: [paper id]
   score: [score]/100
   </probability>
   ```

   followed by a summary table sorted by score.
4. `Filtered papers`: the kept list and the BibTeX block.
5. `Related papers summary`: the per-paper bullet summaries, separated by `---`.

If the app can create files, offer the BibTeX as a `.bib` download.

## Limits of the phone version

The original was a Python command-line tool that called an external language-model API (needing an API key), queried the Semantic Scholar, arXiv and OpenAlex APIs, walked the citation graph automatically (up to 1000 papers), downloaded PDFs, cached each step to files, and offered GPU-based embedding similarity (SPECTER, cosine ≥ 0.80). Here Claude carries out the same steps in the chat, using web search when available or titles and abstracts the student pastes; the embedding selection mode is not available, and searches are much smaller.
