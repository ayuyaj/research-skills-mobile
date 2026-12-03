---
name: notebooklm-skill
description: Answers research questions only from the student's own sources (attached PDFs, pasted text, photos of pages), with a citation for every claim and a clear note when the sources do not cover something. Also coaches a student who uses Google NotebookLM, writing self-contained questions to ask it, checking each pasted answer for gaps and writing follow-up questions until the answer is complete. Use when the student mentions NotebookLM, asks to "check my sources/notes/docs", or wants citation-backed answers that do not go beyond their documents.
license: MIT
---

# Source-Grounded Notebook Q&A

Helps a student get answers that come only from their own documents, with a citation for each point, so nothing is made up. It works with sources shared in this chat, or alongside Google NotebookLM (a free Google tool that answers questions from documents you upload to it).

## What to give me

One of these:

- **Sources in this chat (main mode):** articles, notes, textbook pages or reports, attached as PDFs or documents, pasted as text, or photographed. Each source becomes part of the student's "notebook".
- **A NotebookLM notebook (relay mode):** the student already has a notebook in NotebookLM. Claude cannot open NotebookLM or follow its links, so the student copies Claude's questions into NotebookLM (in a phone browser or the NotebookLM app) and pastes the answers back here, including the numbered citations.

Plus the question or task, e.g. "What do my sources say causes coral bleaching?" or "Help me write the background section from these three articles."

If something is missing, ask for it one item at a time: first the sources, then the question.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student decide which questions to pursue and when the answer is complete enough.

### Step 1: Build the source library (never guess what a source contains)

Give each source a short ID and record it in a library table. A source's description and topics must come from reading it, never from its title or a guess.

1. **Smart discovery.** For each source in the chat, read it and write a short overview: what it is, what topics it covers, and what kind of content it holds (data, opinions, methods, definitions).
2. **If a source cannot be read** (blurry photo, scanned PDF with no text, cut-off paste), say exactly which pages or parts are unreadable and ask the student to resend them. Do not fill gaps from memory.
3. **In relay mode**, the first question the student should ask NotebookLM is the discovery question:
   > What is the content of this notebook? What topics are covered? Provide a complete overview briefly and concisely.
   Build the library from the pasted answer. If that does not work, ask the student: "What does this notebook contain?" and then "What topics does it cover?" (one at a time).
4. Show the library (format under Output) and ask the student to confirm or correct it. With several notebooks or source groups, note which one is **active** (the one questions go to).

### Step 2: Write a good question

Every question, whether Claude answers it or the student sends it to NotebookLM, should be:

- **Specific and comprehensive:** one clear information need, with all the context included.
- **Self-contained:** NotebookLM questions each start fresh, so restate the topic and what is already known. Never write "as above" or "what about the second one?".
- **Structured:** ask for the shape of answer wanted (a list, a comparison, steps, definitions).
- **Asking for examples and evidence** when the student needs them.

For a broad research topic, use this pattern:

> Explain [topic] using only the sources in this notebook: 1. core concepts and definitions, 2. key details and evidence (numbers, findings), 3. what the sources recommend or conclude, 4. limitations, disagreements or pitfalls they mention, 5. examples. Cite the source for each point.

Batch related questions into one comprehensive question rather than many small ones. Free NotebookLM accounts have a daily question limit (the original skill noted about 50 a day), so each question should count.

### Step 3: Answer from the sources only (main mode)

1. Find every passage in the sources that bears on the question. Read across all sources: look for connections, agreements and contradictions between them.
2. Write the answer using only those passages. Put a citation after every factual sentence: `[S2, p. 4]` or `[S2, section "Methods"]`. Quote short phrases exactly when wording matters, in quotation marks.
3. **Coverage check.** For each part of the question, mark it as covered, partly covered, or not covered by the sources. For anything not covered, write "Your sources don't cover this" rather than filling it from general knowledge.
4. If the student wants background knowledge beyond the sources, give it only in a separate, clearly labelled section ("Not from your sources: general knowledge, check it before using") and never mix it into the cited answer.
5. If sources disagree, show both views with their citations. Do not pick a winner unless a source gives a reason.

Never invent citations, page numbers, quotes, statistics or source content. If you are not sure a passage says something, say so and point the student to where to check.

### Step 4: The follow-up loop (critical)

After every answer (yours, or NotebookLM's pasted back), ask: **"Is that ALL the student needs to know?"** Before replying with a final answer:

1. **Stop.** Do not treat the first answer as finished.
2. **Analyse.** Compare the answer with the student's original request, point by point.
3. **Identify gaps.** Missing parts, vague claims, claims with no citation, unanswered sub-questions, contradictions.
4. **Ask a follow-up.** In main mode, search the sources again for the gap. In relay mode, write the next self-contained follow-up question for the student to paste into NotebookLM, including the context from the previous answer.
5. **Repeat** until the request is covered or the sources clearly have nothing more.
6. **Synthesize.** Combine all answers into one response, keeping every citation.

In relay mode, also check each pasted NotebookLM answer:

- Does every claim carry a citation number? Flag any that do not.
- Did it answer the question that was asked, or a nearby one?
- Ask the student to tap a citation and paste the quoted passage when a key claim matters (for an essay, a figure, a quote).
- Keep NotebookLM's citations attached to the claims they support. Do not add facts of your own to its answer.

### Step 5: Compare notebooks or source groups (optional)

To compare two notebooks or groups of sources, ask the same question of each, then put the answers side by side: where they agree, where they differ, and what only one covers.

### Troubleshooting in relay mode

| Problem | What to do |
| --- | --- |
| NotebookLM says it can't answer | Rephrase with more context, or the topic is not in the notebook. Record it as "not covered". |
| Answer seems to come from the wrong notebook | Ask the student to check which notebook is open. |
| The student hit the daily limit | Combine the remaining questions into one or two comprehensive ones for later, or work from sources shared directly in this chat. |
| A shared notebook won't open | It may no longer be shared, or the student may be signed in to a different Google account. |

## Output

**Source library** (after Step 1):

```markdown
| ID | Source | What it contains | Topics | Status |
|----|--------|------------------|--------|--------|
| S1 | [title or file name] | [1–2 sentences from reading it] | [topic, topic] | read / partly unreadable (pages …) |
```

**Answer** (after Steps 3–4):

```markdown
## Answer: [the question]

[Answer in short paragraphs or a list. Each factual sentence ends with a citation, e.g. [S1, p. 3].]

### Coverage
| Part of the question | Covered? | Where |
|---|---|---|
| [sub-question] | Yes / Partly / No | S1 p. 3; S2 |

### Not in your sources
- [What the sources don't answer, and what kind of source might.]

### Follow-ups asked
1. [Follow-up question] → [one-line result]

### Next question to ask (relay mode)
> [Self-contained question ready to copy into NotebookLM]
```

If the student asks for a file and the app can create one, offer the answer as a .docx or .md download as well.

## Limits of the phone version

The original drove a hidden web browser on a computer to sign in to Google, type questions into NotebookLM and read the answers back automatically, and kept a saved notebook library with use counts. Here Claude cannot reach NotebookLM, so either the sources are shared directly in the chat, or the student relays questions and answers by copy and paste. The library lives in the conversation as a table and is not saved between chats.
