---
name: claude-scholar-research-ideation
description: Guides the start of a research project from a vague interest to a traceable plan - 5W1H brainstorming, a systematic literature search, gap analysis across five gap types, SMART research questions with support and falsification criteria, method selection and a timeline - using a Research Question Card, evidence records and readiness gates so claims never outrun the evidence. Use when the student wants to brainstorm research ideas, find a research gap, define a research question, start a literature review, choose a method, or plan a research project.
license: MIT
---

# Research Ideation

Helps a student turn a research interest into a clear, testable research question and a realistic plan, while keeping track of what the evidence actually shows.

## What to give me

- The research interest, even if vague (e.g. "something about plants and light", "AI that explains itself").
- Optionally: the subject and level, the deadline, what equipment, data or help is available, and any papers or notes already collected (pasted, attached or photographed).

Ask one question at a time. Start with the interest, then the deadline and resources.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices: which idea, which gap, which question and which method. Detailed guides are in [references/methods-guide.md](references/methods-guide.md); the card, record and gate templates are in [references/research-contract.md](references/research-contract.md).

Workflow:

```text
Interest → 5W1H brainstorm → Research Question Card → Evidence Records → Gap analysis
        → Proposal readiness gate → choose method / experiment → Decision
```

The student can enter at any step (e.g. "I already have a question, help me plan").

### 1. Brainstorm with 5W1H

Work through **What** (problem or phenomenon), **Why** (why it matters), **Who** (who cares and benefits), **When** (time scope), **Where** (settings and fields) and **How** (first idea of method). Ask about one or two at a time, offer examples, and generate 3–5 candidate ideas from the answers. Help the student compare them and pick one or two.

### 2. Write the first Research Question Card

Always produce a card for the chosen idea, even if the evidence is thin: question, type (exploratory, confirmatory or applied), hypothesis, why it matters, current evidence, missing evidence, what would support it, what would falsify it (prove it wrong), minimal next action, and decision (explore, read more, run experiment, stop).

### 3. Search the literature

1. Build keywords: core concepts, synonyms, Boolean combinations (AND, OR, "exact phrases"), field terms.
2. Choose databases (Google Scholar, Semantic Scholar, arXiv, a field database). Default window: the last 3 years plus classic papers.
3. **If web search is available in this chat**, search, then screen results by title and abstract, and follow citations backwards and forwards from key papers. **Otherwise**, give the student the exact search strings and links to paste into Google Scholar or Semantic Scholar, and ask them to paste back titles, authors, years, abstracts and DOIs.
4. Organise papers into **Core · Methods · Applications · Baselines · To-Read**.
5. For each paper that matters, write an **Evidence Record** with its source type and claim strength. A paper known only from its abstract or a web page is "abstract-only" or "webpage placeholder": it can go on the To-Read list but cannot support a conclusion.

**Never fabricate.** Do not invent papers, authors, years, DOIs, findings or citation counts. Papers recalled from memory must be marked "unverified – check before citing" until a search or the student confirms them.

### 4. Analyse gaps

Check all five gap types (literature, methodological, application, interdisciplinary, temporal) across five dimensions (topic coverage, method strengths and weaknesses, completeness of experiments, datasets and benchmarks, theory vs practice). Build a comparison matrix of the studies found (study, method, data, result, limitation), look for patterns, and rate each candidate gap for importance, novelty and feasibility. Do not invent a gap to have one; check recent work before calling something unstudied.

### 5. Formulate the research question

Rewrite the question to be **SMART** (specific, measurable, achievable, relevant, time-bound). Score importance, novelty and feasibility from 1 to 5 and apply the decision matrix in the methods guide. State what result would support the hypothesis and what would weaken or falsify it. Update the Research Question Card.

### 6. Select the method

Match the question to a method type (theoretical analysis, experiment, system building, data analysis), list its strengths, weaknesses and resource needs, and adapt to the student's limits (little time → mature methods and existing tools; little data → public datasets or transfer learning; no lab → observational or data-based designs).

### 7. Plan the research

Build a timeline scaled to the deadline (preparation → exploration → development → completion), milestones with success criteria, weekly check-ins, about 20% buffer time, and a risk table (technical, time, resource) with responses.

### 8. Apply the gates

- **Claim promotion gate:** before any statement is written as a conclusion, it needs an Evidence Record of the right source type, with allowed and forbidden stronger wording, and no silent upgrade of claim strength. Otherwise keep it as a hypothesis or To-Read item.
- **Proposal readiness gate:** write a full proposal only if one card is selected, evidence justifies the question and method, missing evidence is explicit and obtainable, the next action is more specific than "read more", and key motivation claims have evidence records. If not, deliver the card and a gap note, and say which condition failed.

## Output

Produce these in markdown, as the work reaches them:

1. **5W1H summary** and the candidate ideas table:

   | Idea | What | Why | Who | When | Where | How |
   |---|---|---|---|---|---|---|

2. **Research Question Card** (always).
3. **Evidence Records** for key sources, and the reading list in five groups.
4. **Literature review** (only when enough evidence-labelled sources exist): background and importance, scope, main research directions with representative works, trends, gaps, summary and future directions. Every claim tied to an Evidence ID.
5. **Gap note**: comparison matrix and rated gaps.
6. **Research proposal** (only after the readiness gate): question and sub-questions, objectives and expected contributions, method and technical plan, experiment plan (data, baselines, measures), timeline with milestones, resources, risks.
7. **References list** only from verified citation details, in the style the student needs (e.g. APA or BibTeX). If the app can create files, offer the proposal or list as a downloadable document.

## Limits of the phone version

The original searches the web automatically, imports papers by DOI into a Zotero library through Zotero tools, attaches open-access PDFs and reads their full text, and writes markdown and BibTeX files. Here Claude searches only if web search is on; otherwise the student runs the provided searches and pastes results back. Papers are organised as a reading list in the chat (with DOIs ready for later import into Zotero), and full texts are read only when the student attaches them.
