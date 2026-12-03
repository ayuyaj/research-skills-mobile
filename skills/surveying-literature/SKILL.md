---
name: surveying-literature
description: Finds related work a draft may have missed, checks whether a contribution has already been published, or maps what a research area looks like. Works from what Claude already knows plus eight precise searches (when web search is available), confirms each candidate, and grades it THREAT, RELATED or BACKGROUND by how much it threatens the novelty claim. Use for "what related work did we miss", "has this been done before", "is my idea new", "map this field", "survey the literature on X", or a draft or project report whose related-work section looks thin.
license: MIT
---

# Surveying Literature

Helps you find the papers your draft should cite but doesn't, check whether your idea has already been done, or get an overview of a research area. Every paper I suggest is marked as confirmed or unconfirmed, so you never cite something that doesn't exist.

## What to give me

- **For a gap sweep**: the draft (paste it, or attach the PDF or document), including its reference list. At minimum: title, abstract, the method or main idea, and the references.
- **For a field map**: the topic, in a short technical phrase (e.g. "symbolic regression", "microplastics in river sediment").
- **Optional but powerful**: two or three names (methods, systems, authors or research groups) you would search for yourself. One named query beats four general ones.

Ask for missing items one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (what the contribution is, which candidates to cite, whether to narrow the claim).

What a draft misses is mostly recent, close in topic rather than linked through its citations, and indexed late. Measured on real drafts by the original authors: almost every hard-to-find reference that was found came from a query naming a **specific method, system or author**; queries of general words plus a year found almost nothing; and searches after the eighth found almost nothing. So the work is eight precise queries written from what you already know, then confirming candidates rather than searching again.

### Gap sweep

1. **Know the contribution.** Read the draft. The method section names the technical ingredients, the experiments name the baselines and benchmarks, the related-work section shows what is already cited. Write the contribution in one sentence and list its three to five ingredients. Show this to the student and let them correct it.

2. **List what you know, before any search.** Write the titles of the closest prior work you can name, at least ten: methods, systems, papers by authors or groups you associate with the problem, cited or not. This **memory list** is the raw material for the queries, and any title on it that the draft does not cite is already a candidate. (Measured: a model's own memory finds key references that searches later crowd out.) Write the titles as you recall them and do not invent details you are unsure of; they are confirmed in step 5.

3. **Write 8 queries.** Every query has one of three shapes, and the set has at least two of each:

   | Shape | Example |
   |---|---|
   | A method, system or acronym you know + the problem | `NASWOT MeCo zero-cost proxy ensemble neural architecture search` |
   | An author or group you associate with the problem + the ingredient | `Sutton Whitley Howe mutation rates (1+1)-EA pseudo-boolean` |
   | A technical ingredient + the problem as the community names it | `determinantal point process client selection federated learning` |

   The specific name is what makes a query find something; the problem words keep it on topic.

4. **Run the queries.**
   - If web search is available in this chat, run the eight queries (several at a time if possible). Read the titles and collect every plausible candidate as the results show it. Do not run more than eight topic searches; extra searches rarely help.
   - If web search is not available, give the student the eight queries to paste into Google Scholar, Semantic Scholar or arXiv on their phone browser, and ask them to paste back the titles, authors and years of the top results for each.
   - Optionally, for the two or three most important cited papers, ask the student to check their "Cited by" list (forward path) and their reference list (backward path) in Google Scholar or Semantic Scholar.

5. **Confirm every candidate.** For each distinct title (from memory, search, or both), establish: exact title, first author, year, venue, and DOI or arXiv id.
   - If web search is available, confirm with one exact-title search per candidate (for example against Crossref, arXiv, DBLP, Semantic Scholar or the publisher page). Do not start new topic searches here.
   - Mark each one **FOUND** (with the identifiers seen) or **NOT FOUND**, and tag its source: **[M]** memory, **[S]** search, **[M+S]** both.
   - Without web search, everything is **unconfirmed**: say so plainly and list exactly what the student should check.
   - Then check the draft's reference list for each FOUND title: a cited one is not a gap.
   - Never fill in a DOI, venue, year or author you have not seen in a source. Never present an unconfirmed title as real.

6. **Grade and rank.** Grade each uncited candidate:

   | Grade | Rule | What the student does |
   |---|---|---|
   | **THREAT** | On the contribution (shares the problem and a core ingredient) **and** reached from more than one direction (e.g. memory and search, or search and a citation path) | Respond in the paper: cite and distinguish, or narrow the claim |
   | **RELATED** | On the contribution, **or** reached from several directions | A one-line citation |
   | **BACKGROUND** | Reached once, no overlap with the contribution | Usually noise |

   Sort by grade first (a much-cited survey that is only RELATED must never bury the paper that anticipated the contribution), then by closeness to the contribution: same problem and same method family, then same problem with a different method, then shared ingredients. Within that, prefer more discovery paths, more citations **per year** (not raw counts: 20 citations since last year beats 40 since 2010), and recent work (last 3 years). An unknown citation count is not zero. FOUND candidates come before NOT FOUND ones; NOT FOUND stay in the list, marked unconfirmed, with the author and year the search showed. Uncited **[M]** titles stay in the answer by default: if a length limit forces cuts, rank them with the search finds and cut from the bottom; never drop a remembered title just because a search found something else.

7. **Report**, using the format under Output. What each grade obliges the student to do, and how to read an empty or noisy report, is in [references/reading-a-gap-report.md](references/reading-a-gap-report.md).

### Field map (from a topic, not a draft)

1. Agree the topic phrase with the student (about three technical words; two words return the whole field).
2. Build the candidate set as in steps 2–5 above, with queries about the topic instead of a contribution.
3. **Cluster into lines of work.** The original groups papers that cite the same earlier works (bibliographic coupling: two papers sharing at least 3 references are doing related things, whether or not they cite each other). In the chat, group by shared foundational references where known, otherwise by shared core method and problem; say which basis was used.
4. **Order clusters by their median year**, oldest lineage first, so the map reads as a chronology. Within each cluster, list papers by year.
5. Add the reading note: clusters are lines of work, not quality judgements. A cluster with no recent entries is either settled or abandoned; a cluster that is all recent is where the area is moving; what no cluster covers is the gap worth naming.

### Limits to state honestly

- A gap sweep finds topically adjacent work. It **cannot judge whether a paper actually threatens the claim**: that is the reviewer's (or teacher's) job. The advice is "cite and distinguish, or narrow the claim", never "you were scooped".
- Recall is limited by what can be named. Classics outside Claude's memory and preprints a few weeks old are the usual misses. Ask the student for names they know.
- Anonymous and poorly indexed work (workshop papers, preprints outside arXiv, school-level reports) is often invisible.

## Output

**Gap sweep:**

```markdown
# Related work the draft may have missed

**Paper:** <title>
**Contribution:** <one sentence>; ingredients: <3–5>
**Searched:** <8 queries, listed> | <memory list size> remembered titles | web search: used / not available

## THREAT (<n>)
On the contribution and reached from more than one direction. Each needs a response in the paper: cite and distinguish, or narrow the claim.

| Paper | First author | Year | Venue | Why it surfaced | Status | DOI / arXiv |
|---|---|---|---|---|---|---|
| … | … | … | … | [M+S] memory, topical | FOUND | … |

**Suggested response:** <one sentence per THREAT: the difference to state, or how to narrow the claim>

## RELATED (<n>)
<same table>

## BACKGROUND (<n>)
<titles only, or "omitted: n items">

## Coverage
- Unconfirmed (NOT FOUND or not checked): <list, with what to check>
- Already cited (removed): <count>
- Queries not run / paths not explored: <list>
- Unknown citation counts shown as "n/r" (not zero).

A gap sweep finds topically adjacent work. It cannot judge whether a paper actually threatens the claim; that is the reviewer's call.
```

**Field map:** a heading `# Field map: <topic>`, then one section per cluster, `## Cluster <n> (<year span>, <k> papers)` with a table `| Paper | Year | Venue | Status |`, oldest cluster first, then the reading note.

## Limits of the phone version

The original confirms candidates with a bundled script that queries Crossref and arXiv, and offers an optional script that crawls the citation graph backward and forward across Semantic Scholar, OpenAlex, arXiv, Crossref and DBLP and clusters field maps by shared references. Here, confirmation and searching use the chat's web search when available; otherwise the student runs the provided queries in a browser and pastes results back, and every candidate stays marked unconfirmed until checked. Citation-graph crawling is reduced to optional "Cited by" and reference-list checks the student does for the key papers.
