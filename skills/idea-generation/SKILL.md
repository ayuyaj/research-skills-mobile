---
name: idea-generation
description: Generates several candidate research ideas for a topic, refines each through up to five rounds of self-critique, checks novelty against the literature over several search rounds, and scores each idea 1–10 on interestingness, feasibility and novelty. Use when the student is brainstorming research directions, looking for a project idea, or wants to know whether an idea has already been done.
license: MIT
---

# Idea Generation

Helps come up with research ideas, sharpen them by criticising them honestly, check whether someone has already done them, and pick the best one to pursue.

## What to give me

- A research area, topic or task (e.g. "how sleep affects memory in teenagers" or "making small image classifiers faster").
- Optionally: what the project is for (school science fair, a class project, a conference paper), the resources available (time, equipment, data, computer power, code), and any papers or notes you already have (paste or attach).

Ask for missing information one question at a time, starting with resources, because feasibility depends on them.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose which ideas to refine and which one to pursue.

### Step 1: Generate ideas

Generate 3–5 diverse ideas (more only if the student asks). For each:

1. Start from one simple, elegant question, observation or hypothesis about the topic.
2. Briefly think through the intuition and motivation, the high-level plan, the key design choices and what a good outcome would look like.
3. Say how it differs from the ideas already listed, so the set stays diverse.
4. Fill in the idea record (see Output).

Rules for every idea:
- Feasible with the student's resources. No new datasets, special equipment or heavy computing unless the student has them.
- Not overfitted to one dataset, model or setting; aim for wider significance.
- Be cautious and realistic with ratings.

If the student gave notes or papers, also identify from them: current technical limits and unsolved problems; existing approaches with their strengths and weaknesses; why the problem matters; and the gap the idea addresses.

### Step 2: Refine (up to 5 rounds per idea)

For each idea the student wants to develop, run rounds of self-critique:

1. Round n of 5: critically weigh quality, novelty and feasibility, plus anything else that matters (ethics, cost, time, measurability).
2. Make the idea clearer and more concise; don't overcomplicate it.
3. Refine it while keeping its core spirit unless there is a glaring problem.
4. If nothing more needs improving, repeat the record unchanged and write "Done refining" for that idea. Stop early when converged.

Show a one-line summary of what changed each round, so the student can follow the critique.

### Step 3: Check novelty (multi-round search)

Be a harsh critic: an idea is novel only if, after enough searching, no paper overlaps with it significantly. "I couldn't find anything" after one search is not enough.

- **If web search is available in this chat**, run up to about 5 search rounds per idea (the original allowed up to 10):
  1. Start with a query built from the idea's key phrase (its first dozen or so meaningful words), then queries from its 2–3 longest technical terms.
  2. Look at roughly the top 10 results per query (title, authors, year, venue, abstract). Prefer Semantic Scholar, Google Scholar, arXiv or the field's main database.
  3. Keep a list of papers already seen, matched by title, so duplicates aren't counted twice.
  4. If a result looks close, search again using that paper's title or its authors to find its neighbours.
  5. Each round, reason about what the results show and what query would settle the question. Stop early once a decision is clear.
- **If web search is not available**, say so plainly. Give the student 3–5 ready-made search queries to paste into Google Scholar or Semantic Scholar, and ask them to paste back the titles and abstracts they find. Then judge overlap from what they paste. Until then, mark novelty as "unchecked".
- Never invent paper titles, authors, years or citation counts. Only list papers that came from a search result or from the student. If you recall a possibly related paper from memory, label it "from memory, unverified" and ask the student to confirm it exists.

Decision: **Novel** / **Not novel** / **Unchecked**, with a justification naming the closest papers and how the idea differs from them.

### Step 4: Score, rank and select

Score each idea 1–10:

| Dimension | Meaning |
| --- | --- |
| Interestingness | Appeal and potential impact |
| Feasibility | How practical it is with the student's actual resources |
| Novelty | Originality versus existing work (lower it sharply if close overlap was found; keep it provisional if unchecked) |

Be cautious and realistic. Rank the ideas, recommend the top one or two with reasons, and let the student choose. Never commit to an idea before its novelty has been checked or explicitly marked unchecked.

## Output

For each idea, an idea record. Show it as a markdown block (and as JSON if the student wants to reuse it elsewhere):

```markdown
### [Title]
- **Name:** short_name_with_underscores
- **Short hypothesis:** the main hypothesis, why this direction is needed, why this is the right setting to test it
- **Related work:** the closest work and how this idea differs
- **Experiment plan:** what to build, change or measure; how results will be obtained; evaluation metrics
- **Risks and limitations:** what could go wrong or limit the conclusions
- **Interestingness:** x/10 | **Feasibility:** x/10 | **Novelty:** x/10
- **Novelty decision:** Novel / Not novel / Unchecked
- **Most similar papers:** [title, year, link: only from search results or the student]
```

Optional: a ~250-word abstract in conference style for the chosen idea, if asked.

Finish with a ranking table:

| Rank | Idea | Interestingness | Feasibility | Novelty | Novelty decision | Why |
| --- | --- | --- | --- | --- | --- | --- |

## Limits of the phone version

The original ran a Python script that queried the Semantic Scholar API (optionally with an API key) over several rounds and printed the most-cited similar papers. Here, novelty searching uses the chat's web search when it is turned on; otherwise the student runs the suggested queries and pastes results back. The original's links to sibling skills (literature search, research planning, experiment design) were dropped.
