---
name: drclaw-biorxiv
description: Searches the bioRxiv preprint server for life-science papers by keyword, author, date range, subject category or DOI, and returns a structured list with titles, authors, dates, abstracts and PDF links. Use when the student wants recent biology preprints on a topic, papers by a particular researcher, details of one preprint, a simple trend count over time, or a starting list for a literature review.
license: AGPL-3.0
---

# bioRxiv Preprint Search

Helps find and organise life-science preprints (papers posted publicly before peer review) from bioRxiv, and turns the results into a clear, checkable list.

## What to give me

- What to search for: keywords, an author's surname, or a DOI (the paper's permanent ID, like `10.1101/2024.01.15.123456`).
- Optionally: a date range (default: the last 12 months for keywords, the last 3 years for an author), a subject category from the list below, and which fields to match (title, abstract, authors; default title and abstract).
- If web search is not available in this chat: results the student copies from bioRxiv in their phone browser (see step 3), pasted into the chat.

Ask for one missing thing at a time. Start with the topic.

## How to work

Explain the reasoning behind each step so the student learns how a database search works, and let the student choose the keywords, dates and which papers to keep.

1. **Turn the request into a search plan.** Write it as a small table: keywords (with synonyms, e.g. "CRISPR", "gene editing", "Cas9"), date range (start and end in YYYY-MM-DD), category, fields to match. Explain that a keyword matches if it appears anywhere (not case-sensitive) in the chosen fields, and that a paper is kept if *any* keyword matches. Suggest narrowing with a category or shorter dates when the topic is broad.

2. **Check the category.** It must be one of the 27 bioRxiv subject categories:
   animal behavior and cognition, biochemistry, bioengineering, bioinformatics, biophysics, cancer biology, cell biology, clinical trials, developmental biology, ecology, epidemiology, evolutionary biology, genetics, genomics, immunology, microbiology, molecular biology, neuroscience, paleontology, pathology, pharmacology and toxicology, physiology, plant biology, scientific communication and education, synthetic biology, systems biology, zoology.
   If the student's subject is not on the list (e.g. chemistry, physics), say bioRxiv will not cover it well and suggest a better server (medRxiv for health, chemRxiv for chemistry, arXiv for physics and computing).

3. **Search.**
   - **If web search is available in this chat**, use it to search bioRxiv (biorxiv.org) for the keywords, author or DOI, and to open the paper pages it finds. Search in smaller date windows when the period is long.
   - **Otherwise**, give the student links to open in their phone browser and ask them to paste back what they see:
     - The search box at biorxiv.org (use "Advanced Search" to set dates and subject).
     - The free bioRxiv data service, which shows results as text. It returns up to 100 papers per page; change the last number (0, 100, 200…) to see the next page:
       ```text
       https://api.biorxiv.org/details/biorxiv/2024-01-01/2024-01-31/0
       https://api.biorxiv.org/details/biorxiv/2024-01-01/2024-01-31/0?category=genomics
       https://api.biorxiv.org/details/biorxiv/10.1101/2024.01.15.123456
       ```
       (Categories with spaces are written with underscores, e.g. `cell_biology`. If a link gives an error, say so and try the search box instead.)
   - **For large searches** (hundreds of papers over months), offer a short Python program the student can paste into Google Colab (a free notebook that runs in the phone's browser) that fetches every page for the date range, keeps papers matching the keywords or author, and prints a table. Write it in full in the chat, using only the `requests` library, a pause of at least 0.5 seconds between requests, and paging until no more results come back. Then read and interpret the output the student pastes back.

4. **Filter and clean.** From the raw results:
   - Keep papers where a keyword appears in the chosen fields (or the author's name appears in the author list).
   - Preprints can have several versions. Keep the latest version of each DOI and note the version number.
   - Note the `published` field: if it names a journal, the paper has since been peer-reviewed and published; tell the student to cite the journal version.
   - Apply any limit the student asked for (e.g. the 20 most recent).

5. **Build links.** For each paper:
   - Page: `https://www.biorxiv.org/content/<DOI>v<version>`
   - PDF: `https://www.biorxiv.org/content/<DOI>v<version>.full.pdf`
   The student can open these in the browser to read or save the PDF.

6. **Never fabricate.** Only list papers that came from a real search result or text the student pasted. Do not invent titles, authors, DOIs, dates or abstracts. If a detail is missing, leave it blank and say so. If nothing matched, say so and suggest wider dates, synonyms or another category.

7. **Optional follow-ups** the original supports:
   - **Trend count:** count matching papers per month or year and show a small table (and a text bar chart). Say clearly that counts only cover what was retrieved.
   - **Author tracking:** repeat the author search for several names and list papers per author.
   - **Reading list:** help the student pick which papers to read first (most relevant title/abstract, most recent, already published in a journal).

## Output

First a one-line summary of the query, then the results.

```markdown
**Query:** keywords "CRISPR", "gene editing" · 2024-01-01 to 2024-12-31 · category genomics · fields title+abstract
**Results:** 42 papers (showing 10, newest first)

| # | Title | Authors (first 3) | Date | Version | Category | Published in | DOI |
|---|---|---|---|---|---|---|---|
| 1 | ... | Smith J, Doe J, Johnson A | 2024-01-15 | 1 | genomics | — | 10.1101/2024.01.15.123456 |

### 1. <Title>
- **Authors:** ... (corresponding: ..., <institution>)
- **Posted:** 2024-01-15, version 1, type: new results, licence: cc_by
- **Abstract:** <from the source, not rewritten; or a 2–3 sentence summary, labelled as a summary>
- **Read:** https://www.biorxiv.org/content/10.1101/2024.01.15.123456v1
- **PDF:** https://www.biorxiv.org/content/10.1101/2024.01.15.123456v1.full.pdf
```

If the app can create files, offer the same table as a downloadable .csv (columns: doi, title, authors, author_corresponding, author_corresponding_institution, date, version, type, license, category, published, abstract, pdf_url, html_url). Remind the student that preprints are not yet peer-reviewed.

## Limits of the phone version

The original runs a Python script that calls the bioRxiv API directly, filters every paper in the date range, writes JSON files and downloads PDFs to disk. Here Claude searches only if web search is turned on; otherwise the student opens the provided bioRxiv links and pastes results back, or runs a Python program Claude writes in Google Colab for large searches. PDFs are opened from links rather than downloaded automatically.
