---
name: cnki-skills
description: Helps the student search CNKI (China National Knowledge Infrastructure, China's main database of Chinese-language journal articles, theses and conference papers) by building Chinese and English keyword sets and professional-search query strings, then extracts and tabulates metadata from result pages the student pastes or screenshots, translates titles and abstracts, and formats references in GB/T 7714. Use when the student needs Chinese-language literature, wants to search CNKI well, or has CNKI results to organise or cite.
license: CC0-1.0
---

# CNKI Literature Search Assistant

Helps a student find and organise Chinese academic literature on CNKI (China National Knowledge Infrastructure), even if they read little Chinese. The student runs the searches in their phone browser; this skill designs the searches and turns the results into a clean, translated, citable table.

## What to give me

- The research topic or question, in English or Chinese.
- What they need: a few key papers, a broad survey, theses only, recent work only, high-quality journals only.
- Later: CNKI result pages, pasted as text or as screenshots, or a detail page (abstract page) for each paper of interest.

Ask for missing items one at a time, starting with the topic.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the search terms, filters and which papers to keep.

### Step 1: Concepts and terms

1. Split the question into two to four **concepts** (the separate ideas that must all appear). Example: "effect of microplastics on soil earthworms" gives microplastics, soil, earthworms, effect.
2. For each concept, list the **Chinese terms** an author would use: the standard term, synonyms, near terms, and common English abbreviations used inside Chinese papers. Give each in Chinese characters, pinyin (the Latin-letter spelling of Mandarin) and an English gloss, in a table.
3. Flag terms whose translation is uncertain. Prefer terms used in Chinese standards or textbooks. If web search is available in this chat, check how the term is used in real Chinese paper titles; otherwise mark it **[TO CHECK]** and suggest the student test it with a quick search.

| Concept | Chinese term | Pinyin | English | Note |
|---|---|---|---|---|

### Step 2: Search strategy

Offer three levels, from easy to precise:

1. **Basic search**: the single box on the CNKI home page, set to the "Subject" (topic) field. Give two or three keyword combinations to paste.
2. **Advanced search**: field-by-field rows joined with AND, OR, NOT. Give a filled-in plan: which field, which term, which connector per row.
3. **Professional search**: a single query string with field codes. Common field codes:

| Code | Field |
|---|---|
| SU | Subject (title, keywords, abstract and related topic terms) |
| TKA | Title, keywords and abstract |
| TI | Title |
| KY | Keywords |
| AB | Abstract |
| FT | Full text |
| AU | Author |
| FI | First author |
| AF | Author affiliation (institution) |
| FU | Funding |
| LY | Source (journal name) |
| CLC | Chinese Library Classification number |

Typical pattern: `SU=('term A1'+'term A2') AND SU=('term B1'+'term B2') NOT TI='excluded term'`. Inside one field, `+` means OR, `*` means AND and `-` means NOT; between fields use AND, OR, NOT in capitals with spaces around them. CNKI changes its syntax from time to time, so tell the student to compare with the syntax help shown on the professional search page, and to paste any error message back here.

Then suggest **filters** on the results page: year range, document type (journals, master's and doctoral theses, conference papers, newspapers), discipline, and source category, for example PKU Core journals (a list of core Chinese journals maintained by Peking University), CSSCI (the Chinese Social Sciences Citation Index) or CSCD (the Chinese Science Citation Database). These lists are commonly used as quality signals in China.

### Step 3: Adjust the search

When the student reports the hit count or pastes the first results page:
- **Too many hits** (thousands): move terms from SU or FT to TI or KY, add a concept, narrow the years, filter to core journals.
- **Too few hits**: add synonyms with `+`, broaden from TI to SU, drop the least important concept.
- **Off-topic hits**: find the misleading term and add a NOT, or replace an ambiguous term.

Explain each change in one line, and keep a **search log** (date, query string, filters, hit count) because good literature reviews report how they searched.

### Step 4: Extract metadata

From pasted text or screenshots of result lists or detail pages, extract one row per paper. Only copy what is visible; write "not shown" for missing fields. Never fill gaps from memory or guesswork, and never invent DOIs, page numbers or citation counts.

| # | Title (original) | Title (English, translated) | Authors | Affiliation | Source (journal / university) | Year, volume (issue) | Pages | Type | Keywords | Cited by | Downloads | DOI | Core listing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Mark translations as translations. If a screenshot is blurry, say which fields could not be read.

### Step 5: Screen and summarise

1. If abstracts are available, translate each into two or three English sentences: aim, method, main finding.
2. Rate relevance to the student's question (High / Medium / Low) with a one-line reason; let the student decide what to keep.
3. Suggest a reading order: recent review articles first, then the most cited, then the most recent.
4. Remind the student that full-text PDFs usually need institutional access; a school or public library may provide it.

### Step 6: Cite in GB/T 7714

GB/T 7714-2015 is the Chinese national standard for references, required by most Chinese journals and universities. Key rules:

- Authors: surname first, then given name; list up to three authors, then add "et al." (in Chinese references the Chinese word for "et al." is used).
- Document type code in square brackets after the title: [J] journal article, [M] book, [D] thesis, [C] conference paper, [N] newspaper, [R] report, [S] standard, [P] patent, [EB/OL] online resource.
- Journal pattern: `[n] AUTHOR A, AUTHOR B, AUTHOR C, et al. Title[J]. Journal Name, Year, Volume(Issue): first page-last page.`
- Thesis pattern: `[n] AUTHOR. Title[D]. City: University, Year.`
- Chinese references are written in Chinese characters exactly as published, with ASCII punctuation as in the pattern; an English translation of the title can be added in square brackets if the student's own paper is in English and the style allows it.
- Number references in the order they are first cited in the text.

Format every kept paper and list any field still missing (often pages or issue) so the student can fill it from the detail page. If the student needs APA or another style instead, convert the same metadata.

## Output

- Term table (concept, Chinese term, pinyin, English, notes).
- Ready-to-paste queries for basic, advanced and professional search, with suggested filters.
- Search log table.
- Metadata table, then a screening table with English summaries and relevance.
- Reference list in GB/T 7714 (and other styles on request).

If the app can create files, offer the metadata table as a .csv or .xlsx file as well.

## Limits of the phone version

- No automated browsing of CNKI: the student runs each search in their own browser and shares the results by pasting text or screenshots. Large batches (hundreds of records) are slow this way; suggest exporting from CNKI's own export function and pasting the exported text.
- Translations of technical terms and abstracts are machine translations; check key terms with a teacher or a Chinese-speaking subject expert before relying on them.
