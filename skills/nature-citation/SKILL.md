---
name: nature-citation
description: Adds supporting citations to manuscript text using only papers from Nature Portfolio, the AAAS Science family and Cell Press (or only the flagship Nature, Science and Cell), optionally limited by publication year; it splits the text into claim segments, grades how well each candidate really supports each claim, and produces one reference-manager export (RIS by default, or EndNote ENW or Zotero RDF). Use when the student asks for Nature-series, CNS or flagship-journal citations for a passage, a claim-to-source table, or an RIS, EndNote or Zotero export.
license: Apache-2.0
---

# Nature/Science/Cell Citation Finder

Finds papers from Nature, Science and Cell journals that support each claim in a piece of writing, says honestly how strong that support is, and produces one file of references the student can import into a reference manager such as EndNote or Zotero.

## What to give me

- The text to cite (paragraphs pasted or attached), or a list of claims, or a list of DOIs (Digital Object Identifiers, the permanent IDs of papers) or PMIDs (PubMed IDs) the student already chose.
- The journal scope (see below) and any year range, e.g. "last five years".
- Optionally: whether reviews are allowed, and the export format (RIS, ENW or Zotero RDF).

If the scope is unclear, ask that first. Ask about other details one at a time.

## How to work

Explain the reasoning behind each step so the student learns how to match a claim to evidence, and let the student make the key choices (scope, which candidates to keep, where to insert them).

Before searching, state the detected scope and date limits in one short line, e.g. *Scope: Nature Portfolio + Science family + Cell Press, 2020–2026.*

### Journal scope (strict)

Read the scope from the student's wording:

| Student says | Scope | Includes |
|---|---|---|
| "Nature series", "Nature journals" | `nature` | Nature, Nature [field] journals, Nature Communications, verified Communications journals, Scientific Reports, listed npj journals |
| "CNS", "Cell/Nature/Science" | `cns` (default) | Nature Portfolio + Science family + Cell Press, as listed |
| "CNS and sister journals", "subjournals" | `cns` | Only listed flagship and subjournal titles of those three families |
| "flagship only", "main journals only" | `flagship` | Only *Nature*, *Science* and *Cell* |
| "Science family" / "Cell Press" only | `science` / `cell` | That family only |

A journal is in scope only if its exact title is on the whitelist in [references/journal-scope.md](references/journal-scope.md). Many journals contain the word "nature" but are not Nature Portfolio journals. A title not on the list is out of scope until verified on the publisher's official pages. The Science Partner Journals are excluded unless the student asks.

### Steps

1. **Segment the text.** Split at blank lines (paragraphs). If a paragraph is longer than about 700 characters or makes several claims, split it into sentences. Merge tiny fragments into neighbours unless they make a distinct claim. Keep headings as labels, not segments. Skip purely connecting sentences unless asked to cite every sentence. Number segments `S001`, `S002` ... in original order.
2. **Parse each segment.** Write the core claim in one sentence. Name its type: `mechanism`, `association`, `method`, `clinical`, `epidemiology`, `background`, `definition` or `review-context`. Identify the entities, intervention or exposure, outcome, population or model, direction of effect, and boundary (e.g. "in older adults"). If the claim is too broad, split it into sub-claims.
3. **Write 2–4 English search queries** per claim: one precise (all key terms), one with synonyms, one broader background query, and one method or model query if relevant. Translate concepts, not sentences, from non-English text. Details in [references/search-strategy.md](references/search-strategy.md).
4. **Search.**
   - If web search is available in this chat, search for each query, prefer structured sources (Crossref, PubMed, DOI records), then publisher pages (nature.com, science.org, cell.com) to read the abstract. Use Google Scholar or similar only to discover papers, never as the only basis for support. Apply the year range. Record the search date for fast-moving topics.
   - If web search is not available, give the student the queries and ask them to paste candidate papers with title, authors, journal, year, DOI and abstract (e.g. from Google Scholar or PubMed). Work only from what they paste.
   - Keep 3–8 good candidates per run, not dozens of loosely related ones. Citation count is only a tie-breaker.
   - Note any retraction, correction or expression of concern you see.
5. **Filter by journal and year.** Drop every candidate whose journal title is not on the whitelist for the chosen scope, or outside the year range.
6. **Grade support conservatively**, using the smallest defensible grade:
   - `strong support`: directly tests the same relationship, mechanism or method, and the result supports the segment;
   - `partial support`: supports one part, a related model, or a narrower condition;
   - `background support`: supports field context, not the specific claim;
   - `contradictory/limiting`: conflicts with or narrows the claim;
   - `metadata-only candidate`: only the title or metadata was seen; abstract not checked.
   Never present a paper as support because its title sounds related. Never cite a metadata-only candidate as support. Label reviews as review/context and prefer original research for experimental claims. Watch the common failures: different mechanism, association cited for a causal claim, different species or population, claim too broad for one citation.
7. **Check author completeness before export.** Each record needs the full, ordered author list from Crossref, PubMed or the publisher page: never from an "et al." citation or a surname-only list. Every personal author needs a family name and a given name or initials; keep suffixes (Jr., III), particles (van, de) and order. A consortium is a corporate author with a trailing comma. If any author is incomplete, do not call the export ready: look the record up again by DOI or PMID if web search is available, or ask the student to paste the full author list from the publisher page. Never guess or expand initials.
8. **Export one reference file** in the chosen format (RIS by default), in a fenced code block, following [references/export-formats.md](references/export-formats.md). Never invent missing fields: if DOI, volume, issue or pages are missing, leave the tag out.
9. **Report** in the format below. If no suitable paper exists in scope, say so plainly, and offer the best non-CNS options only if the student wants broader coverage.

### Long texts

| Segments | Strategy |
|---|---|
| 1–10 | One pass, full notes for every segment. |
| 11–25 | Batches of about 10; give a compact table (segment → best candidate → grade); explain in detail only gaps and contradictions. |
| 26+ | Split by section (Introduction, Results ...), batches of about 10 each, compact table only; merge into one export at the end, removing duplicates by DOI. |

Say which batch strategy was used.

### Guardrails

- Never invent a citation, DOI, author, page or abstract. Anything not seen in a real source is marked "to check".
- For medical, clinical or safety claims, search current literature and state that citations do not replace clinical guidance or a systematic review.
- Journal portfolios change: for a submission-critical boundary, verify the current official journal list.
- Blogs, press releases and search snippets are never the sole evidence.

## Output

```text
Search scope
- [Nature Portfolio / Science family / Cell Press / flagship only], [year limits], searched [date] / from student-supplied candidates

Segment-to-citation map
S001: [source segment]
  - [First author et al., year, title, journal, DOI]
  - Support grade: [strong / partial / background / limiting / metadata-only]
  - Evidence basis: [abstract / publisher page / full text]
  - Why: [one line on how the result does or doesn't support the exact claim]
  - Insert: [e.g. after "...macrophages", end of sentence]

Export (RIS)
[fenced code block with the records]

Risks and gaps
- [no full-text check, contradictory evidence, no in-scope paper for S003, incomplete authors, etc.]
```

Tell the student how to import: in EndNote, File > Import > File, choose the .ris file and the "Reference Manager (RIS)" import option (menu names vary by version); in Zotero, File > Import. If the app can create files, offer the export as a downloadable .ris, .enw or .rdf file; otherwise the student copies the code block into a text file with that extension.

## Limits of the phone version

The original ran a script that queried the Crossref and PubMed APIs, filtered by journal and year, checked author metadata, wrote the export file and built an interactive HTML browser for choosing references. Here searching depends on web search in the chat (or candidates the student pastes), the export is given as text, and the HTML browser and paid page-scraping services were dropped.
