---
name: survey-writer
description: Writes a survey (literature review) draft on a research topic by organizing several papers into problem-driven and method-evolution narratives, with a taxonomy and comparison table, rather than paper-by-paper summaries. Use when the student gives a topic plus papers, abstracts, links, PDFs or a related-work list and wants a short survey, a long survey, a taxonomy of approaches or a summary of how methods evolved.
license: MIT
---

# Survey Writer

Organizes several papers on one topic into a survey draft (a review that maps a field). The focus is on the research questions, how methods developed, the main lines of work and their current limits, not a string of one-paper-at-a-time summaries.

## What to give me

- The research topic.
- The papers: titles, abstracts, pasted text, attached PDFs, photos of pages, links, or the student's own list of related work.
- Optionally, whether a quick short survey or a fuller long draft is wanted, and what it is for.

If the topic or papers are missing, ask for them one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the categories and the mode.

1. **Confirm the coverage:** topic boundary, number of papers, and how complete the input is.
2. **Choose the output mode:**
   - **Short survey** when there is little material or the student only needs a quick overview.
   - **Long survey** when there is more material and the student needs a full draft framework.
   - If coverage is incomplete, state at the start: "This survey covers only the material provided and does not represent the full literature."
3. **Set comparison dimensions** using [references/comparison_dimensions.md](references/comparison_dimensions.md). Keep only the dimensions that really separate the papers on this topic.
4. **Write the related-work language** using the patterns in [references/related_work_patterns.md](references/related_work_patterns.md).
5. **Produce the draft** with the templates in [references/survey_template.md](references/survey_template.md).

### Handling the input

- If papers give information at different levels of detail, organize them by the fields they can be compared on first, then point out the gaps.
- If the student gives only a list of titles with no content, produce a structured framework and reading suggestions. Do not make up experimental details.
- If web search is available in this chat, it may be used to fetch abstracts of the listed papers; cite only what was actually found. Otherwise ask the student to paste abstracts.
- If links cannot be opened in this chat, ask the student to paste the abstract or attach the PDF.

### Writing rules

- Do not write "Paper A says..., Paper B says..." in a running list.
- Emphasize problem definition, method categories, method evolution, comparison of representative work, and open problems.
- In the benchmark, dataset and metric section (benchmark: a standard test everyone uses; metric: the number used to score results), summarize only information that clearly appears in the input.
- In "Open problems" and "Most promising directions", separate trends supported by evidence from personal inference.

### Evidence rules

- Do not present incomplete material as a comprehensive survey.
- Do not invent timelines, claims that a paper is "seminal" or "representative", or benchmark facts.
- Never invent papers, authors, years, results or citations. Mark anything that could not be checked for the student to verify.
- If there are very few papers, state: "This is a preliminary survey draft and is not enough to represent the full research landscape."

## Output

A markdown draft following the short or long template in [references/survey_template.md](references/survey_template.md): headings, a comparison table, and paragraphs written in the related-work patterns. If the material is partial, frame the document as "a draft that can be extended".
