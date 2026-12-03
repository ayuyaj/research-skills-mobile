---
name: qinyan-citation
description: Formats academic references in GB/T 7714 (the Chinese national standard), IEEE, APA 7, MLA 9, Chicago, Harvard and Vancouver styles from real bibliographic details, found with web search when available or supplied by the student. Never makes up volume, issue, page, DOI or publisher details; anything that could not be found is marked as missing for the student to check. Use when the student asks for a citation, a reference list, a bibliography entry, or to convert references between citation styles.
license: MIT
---

# Citation Formatter

Turns the details of a paper, book or web page into a correctly formatted reference in the style the student needs, and clearly marks anything that is missing instead of guessing it.

## What to give me

- What to cite: a title, author and year, a DOI (a permanent ID like `10.1038/...`), a link, or several of these for a whole reference list.
- The style: GB/T 7714, IEEE, APA, MLA, Chicago, Harvard or Vancouver. If you don't know, tell me the subject or who set the task and I'll suggest one.
- If web search isn't available, the details themselves: paste them from the article's first page or the journal's web page, attach the PDF, or send a photo of the title page (for a book, also the copyright page).

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which style, which version of a source to cite).

**Academic integrity rule (most important):**
- Every detail in a reference must come from a real record of that work: a search result, the publisher's or journal's page, the DOI record, or what the student supplied.
- **Never invent or guess any detail**: not the volume, issue, pages, DOI, publisher, conference name, place or date.
- If a field cannot be found, keep it as `...` or a bracketed note such as `[volume missing]`, and tell the student which fields to check.
- Always suggest that the student checks the final reference against the original paper or the publisher's site.

### Step 1: Find the bibliographic record

If web search is available in this chat, search for the work using the title plus first author. Prefer these sources by type:
- Chinese-language literature: Wanfang or CNKI (the two main Chinese academic databases);
- English-language literature: Google Scholar, then the publisher's page;
- medicine and biomedicine: PubMed (search in English);
- computer science, physics, maths and engineering: arXiv (search in English);
- for any DOI: the DOI record itself (doi.org) or Crossref.

Open the best match and confirm it is the same work (title, authors, year). If several versions exist (preprint and published article), ask the student which one they read; cite the published version when they read it.

If web search is not available, ask the student to paste or photograph the details. Do not fill gaps from memory: even for famous papers, mark anything not confirmed in this chat for checking.

### Step 2: Extract the fields

Collect, as far as the record shows:
- authors (all, in order)
- title
- journal or conference name (container)
- year (and month/date for web pages and some styles)
- volume
- issue (number)
- pages (first–last) or article number
- DOI
- URL
- publisher (and place of publication for books and GB/T 7714 conference proceedings)

Show the extracted fields in a small table, marking each **found** (with where) or **missing**.

### Step 3: Format in the requested style

Use the patterns in [references/styles.md](references/styles.md). Apply the style's rules for author names, capitalisation, italics, punctuation and the "et al." cut-off. Keep missing fields marked, following the missing-information rules below.

### Missing-information rules

| Missing field | How to handle it |
|---------------|------------------|
| Volume | `...` or `[volume missing]` |
| Issue | `...` or `[issue missing]` |
| Pages | `...` or `[pages missing]` |
| DOI | Note "DOI missing" or leave the DOI element out |
| Publisher | `...` or `[publisher missing]` |
| Month of publication | Leave out, or note as missing |

Example (GB/T 7714, volume and pages missing):
```
[1] Smith J, Brown A. Application of deep learning in NLP[J]. Nature Machine Intelligence, 2023, ...: ...
```

Never allowed:
- making up a volume, issue or page range;
- guessing a DOI;
- inventing a publisher or a conference name.

## Output

```markdown
## References ([style name])

[1] ...
[2] ...

---

**Notes:**
- The [field] for reference [n] could not be found in the record and is marked "...". Please check and complete it.
- Please check each reference against the original paper or the publisher's website.
```

For APA, MLA, Chicago and Harvard, order the list alphabetically by first author's surname; for GB/T 7714 (numbered system), IEEE and Vancouver, number in order of first citation in the text. Mark italics with markdown `*...*`. If the app can create files, a .docx or .txt version of the list may be offered; the chat version always comes first.

### Example

Request: "GB/T 7714 citation for *Attention Is All You Need*."

1. Search for "Attention Is All You Need Vaswani".
2. From the record: title *Attention Is All You Need*; authors Vaswani A, Shazeer N, Parmar N, and others; conference: Advances in Neural Information Processing Systems; year 2017; pages 5998–6008 (as given in the proceedings record).
3. Format:
```
[1] Vaswani A, Shazeer N, Parmar N, et al. Attention is all you need[C]//Advances in Neural Information Processing Systems. 2017: 5998-6008.
```
Place and publisher of the proceedings were not in the record, so they are omitted and flagged for the student to check.

## Limits of the phone version

The original searched Google Scholar, Wanfang, PubMed and arXiv through a paid literature-search API that needs an API key and command-line tools. This version uses the app's web search if it is turned on, and otherwise works from details the student pastes, attaches or photographs.
