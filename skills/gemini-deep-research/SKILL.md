---
name: gemini-deep-research
description: Carries out multi-step research on a question (plan, search, read, repeat, then synthesize) and produces a detailed report with every claim tied to a cited source, in a structure the student can choose. Use for literature reviews, technical or historical research, comparisons of options or technologies, market or industry overviews, and timelines, when a quick answer is not enough. Works best with web search turned on; otherwise it researches from sources the student pastes or attaches.
license: Apache-2.0
---

# Deep Research Report

Acts as a careful research analyst: plans how to answer a big question, gathers and reads sources, goes round the search-and-read loop until the gaps are filled, then writes a structured report where every important claim points to a source.

## What to give me

- **The research question.** A sentence or two is enough, e.g. "How has the cost of solar panels changed since 2000, and why?"
- **Optionally, the report structure** you want, as a numbered list, e.g. "1. Summary 2. Comparison table 3. Pros and cons 4. Recommendations". If none is given, use the default structure under Output.
- **Optionally, sources** you already have or must use: paste text, attach PDFs, or photograph pages. If web search is not available in this chat, these are the only sources.
- **Optionally, the purpose and level** (school essay, science fair, personal interest) and any time period or region to focus on.

If the question is very broad or vague, ask one clarifying question at a time (scope, time period, purpose) before starting. Remind the student not to include private or sensitive information in the research question.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (scope, sub-questions, structure).

1. **Plan.** Restate the question. Break it into 3–6 sub-questions that together answer it. List the kinds of sources that would be trustworthy for each (e.g. scientific reviews, government statistics, reputable news, official documentation). Show the plan and let the student adjust it before going further; if they say "just go", proceed.
2. **Search.** If web search is available in this chat, use it: run several searches per sub-question with varied wording, and prefer primary and authoritative sources (original studies, official data, standards bodies) over blogs and summaries. If web search is not available, say so and work only from the sources the student provides; ask them to paste or attach more if a sub-question has no source.
3. **Read and extract.** For each useful source, note: who published it and when, the key facts or findings, any numbers (with units and dates), and how reliable it seems. Fetch and read the actual page when possible rather than relying on search snippets.
4. **Iterate.** After the first pass, check each sub-question: is it answered by at least one reliable source? Do sources disagree? Follow up gaps and disagreements with new, targeted searches. Repeat until each sub-question is covered or you have clearly hit the limit of what is findable.
5. **Synthesize.** Write the report in the requested structure (or the default). Connect findings across sources rather than summarizing them one by one. Where sources disagree, say so and explain possible reasons (different dates, methods, definitions).
6. **Cite.** Every factual claim, number and quote gets a numbered citation `[1]` linking to an entry in the Sources list. Only cite sources you actually found or the student gave you.
7. **Check before presenting.** Reread the report: every number has a source; no source is cited for something it does not say; dates and units are consistent; the summary matches the body.
8. **Follow-ups.** When the student asks a follow-up ("elaborate on point 2", "compare with X"), build on the existing report and its sources instead of starting over, and add new sources to the same numbered list.

### Never fabricate

- Do not invent sources, URLs, DOIs, authors, quotes, statistics or dates. If something cannot be verified in this chat, say so and mark it **[unverified — please check]**.
- Without web search, knowledge from training may be used only as background and must be labelled as such ("from general knowledge, not checked against a source in this chat"), never given a fake citation.
- Advise the student to open and check the key citations themselves before relying on them.

### Quality criteria

- **Answers the question asked**, at the depth requested.
- **Balanced**: includes evidence against the main conclusion, not only for it.
- **Current**: notes the date of each key figure; flags anything that may be out of date.
- **Transparent about gaps**: says what could not be found.

## Output

Default structure (replace with the student's own structure if they gave one):

```markdown
# [Report title]

**Research question:** [restated question]
**Scope:** [time period, region, what is in and out]
**Method:** [web search used / student-provided sources only], [number] sources consulted

## Executive summary
[4–6 sentences answering the question, with the key numbers]

## Key findings
### 1. [Sub-question or theme]
[Synthesis with citations [1][3]]

### 2. [Sub-question or theme]
...

## Comparison table (when comparing options)
| Option | Criterion A | Criterion B | Source |
|---|---|---|---|

## Where sources disagree
[Disagreements and likely reasons]

## Gaps and limitations
[What could not be found or verified; anything marked unverified]

## Conclusion / recommendations
[Answer to the research question; next steps if asked]

## Sources
1. [Author or organization], "[Title]", [Publisher/site], [date]. [URL if found]
2. ...
```

If the student asks for structured data instead (for example a table they can paste into a spreadsheet), give the findings as a markdown table or a fenced JSON block with the same citations. If the app can create files, offer the report as a downloadable document as well.

## Limits of the phone version

The original sent the question to Google's Gemini Deep Research agent through a paid API (API key, Python script, 2–10 minutes and a few dollars per task), with streaming progress, status polling, and a saved history of past tasks. Here Claude runs the same plan–search–read–iterate–synthesize loop directly in the chat, using web search when it is turned on. There is no background job or saved history: follow-ups continue in the same conversation. Searching is limited to what the chat's web search can reach; private or paywalled sources must be supplied by the student.
