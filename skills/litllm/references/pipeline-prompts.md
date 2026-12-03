# Pipeline step instructions

These are the working instructions for each step, condensed from the original tool's prompts. Follow them in the chat.

## 1. Keyword extraction

Goal: a diverse set of mutually exclusive search queries that find directly relevant, citable papers.

- Generate 8 search queries, none longer than 5 keywords, written the way a person types into a search engine.
- The queries capture the main focus of the text.
- Use a variety of keywords and phrasings to maximize diversity and avoid redundancy.
- Focus on recall: a broad but relevant set of papers.
- Give reasoning that explains how each query targets a different facet (methodology, application, problem domain, data, etc.) and why it differs from the others.
- Quote the sentences from the paper that justify the reasoning, at the end of each reasoning.

Format:

```json
{
  "queries": ["query 1", "query 2", "query 3", "query 4", "query 5", "query 6", "query 7", "query 8"],
  "reasoning": "Query 1 targets the main method ... \"quoted sentence\". Query 2 targets the application ..."
}
```

Variant for an abstract only: 10 queries, each from a different angle (method, task, dataset, domain, application, novelty), concise researcher-style terms, no stopwords.

Variant for a quick search: extract the 4-word core research concept, then 3 related queries.

## 2. Query translator (when a query finds nothing)

- If the query has Boolean operators (AND, OR, parentheses), split it into several queries.
- No Boolean logic, no quotes, no special characters.
- Keep each query broad and loose: 3 to 5 terms.

```json
{ "simplified_queries": ["first query", "second query", "third query"] }
```

## 3. Debate ranking

Input: the student's paper (the "query paper") and a batch of candidate abstracts, each labelled with its ID (arXiv ID, DOI or OpenAlex ID), title and abstract.

- For EVERY candidate, give a relevance score from 0 to 100: the probability that the query paper would cite it.
- The score is an integer from 0 to 100, written in digits only.
- A candidate that duplicates the query paper scores 0.
- Give arguments for and against citing it, quoting supporting sentences from the candidate's abstract.
- Every candidate in the batch must get arguments and a score.

```
<arguments_for>
[paper id]: [arguments for including the paper]
Extracted Sentences: "Sentence 1", "Sentence 2", ...
</arguments_for>
<arguments_against>
[paper id]: [arguments for not including the paper]
Extracted Sentences: "Sentence 1", "Sentence 2", ...
</arguments_against>
<probability>
paper_id: [paper id]
score: [final score based on the arguments]/100
</probability>
```

If the same paper gets two scores (for example it was in two batches), keep the higher one.

## 4. Full-text selection (deep research, full-text mode)

Used when both full texts are available and the question is whether the candidate is relevant enough to explore its own references.

1. Analyse both texts, paying attention to methodology, datasets and key results.
2. Give a 0–100 probability that the main paper would cite the candidate.
3. Give arguments for and against, quoting sentences from the candidate's full text.
4. Use the same `<arguments_for>`, `<arguments_against>`, `<probability>` tags.

Keep the candidate for expansion if the score is 70 or more.

## 5. Semantic relevance rubric (optional second opinion)

Rate how relevant a candidate is to the query paper's subject, scope and focus (topical overlap, methodological similarity, shared objectives):

| Score | Meaning |
|---|---|
| 5 | Direct correspondence: addresses the same research problem |
| 4 | Primary topical focus: central theme closely related |
| 3 | Substantial topical coverage: covers significant aspects of the domain |
| 2 | Peripheral: addresses the subject only as a secondary element |
| 1 | Tangential: minimal substantive overlap |
| 0 | No substantive relevance: a different domain |

Also give a confidence level and a one-sentence summary statement.

## 6. Title matching (deduplication)

Decide whether two titles refer to the same publication. One may be a revised version, truncated, or differ only in formatting or punctuation (`. : ' " , ( ) ! ?`). Answer match: true or false.

## 7. Bibliography extraction

1. Locate the bibliography section by its header ("References", "Bibliography", "Works Cited") and take only its text.
2. Extract the title of each publication. Do not include authors, year or venue in the title.
3. Skip entries that are not valid academic papers or books, and entries that cannot be parsed.

```json
{ "references": [ {"title": "Attention is all you need"}, {"title": "..."} ] }
```

## 8. Paper summary

Summarize each kept paper concisely and faithfully in 4–6 bullets:
- the problem it addresses;
- the key contribution or method;
- the main experimental setup or evidence;
- the headline result;
- any important limitations;
- one sentence on its relevance for someone writing a related-work section.

## 9. BibTeX entry format

Only for papers with an abstract and verified metadata.

```bibtex
@article{key_from_title,
  title = {Title},
  author = {First Author and Second Author},
  year = {2023},
  doi = {10.xxxx/xxxx},
  eprint = {2301.00000},
  archivePrefix = {arXiv},
  abstract = {Abstract text}
}
```

Omit `year`, `doi` or `eprint`/`archivePrefix` when not known. Never guess them.

## Defaults

| Setting | Default |
|---|---|
| Queries | 8 |
| Results per query | about 10 |
| Ranking batch size | about 10 |
| Keep threshold (main ranking) | 60 / 100 |
| Keep threshold (deep research expansion) | 70 / 100 |
| Deep research depth | at most 2 levels |
