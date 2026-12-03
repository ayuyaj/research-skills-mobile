---
name: dailypaper-paper-reader
description: Reads an academic paper (attached PDF, pasted text, arXiv link or title) and produces a structured study note that opens with an independent critical verdict, then covers every figure, equation and table, the method, experiments and linked concepts. Supports quick summaries, critiques and equation extraction. Use when the student asks to read, analyze, summarize, critique or take notes on a paper, or sends a bare arXiv link.
license: Apache-2.0
---

# Paper Reader

Turns a research paper into a complete, honest study note: first a clear judgment of what is new and how strong the evidence is, then the method, every figure, equation and table, and links to the key concepts. Built for computer vision and deep learning papers, but works for any field.

## What to give me

One of:
- The paper as an attached PDF (best: I can read the full text), or pasted text.
- An arXiv link (`arxiv.org/abs/…`, `/pdf/…` or `/html/…`). A bare arXiv link on its own means "read this paper in full".
- A paper title. If several papers match, I ask which one.

Optionally: the depth you want (quick summary, full reading, critique, equations only) and whether you also want concept notes for unfamiliar terms.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (reading depth, which concepts get their own notes). Use plain words and explain each technical term briefly the first time it appears.

### Step 1: Get the full text

1. **Attached PDF or pasted text**: read all of it, including the appendix if present.
2. **arXiv link**: normalize it to the ID and any version the student gave (e.g. `2509.24527v2`), dropping query parameters and a `.pdf` ending. If web access is available in this chat, fetch the HTML version first (`https://arxiv.org/html/<id>`), then the PDF, keeping the same version across fallbacks. Record which source and version were actually read.
3. **Title only**: if web search is available, find the paper and confirm its identity (title, authors, year); if the match is ambiguous, ask only about that. Otherwise ask the student to attach the PDF or paste the text.
4. **If the full text cannot be obtained**, say so clearly. Any note from the abstract alone is labelled **partial reading**, with the missing parts listed. An abstract-only note is never presented as a full reading.

### Step 2: Pick the reading mode

| Request | Output |
|---|---|
| "Quick summary", "quickly read" | 3–5 sentences on the core contribution, plus title, source, date, mode and what was actually read |
| Bare arXiv link, "read/analyze this paper", default | Full structured note with the critical verdict first |
| "Critique this paper" | Method and evidence assessment built around the critical verdict |
| "Extract equations / technical details" | All equations with symbol definitions, plus algorithm pseudocode |

Honour the student's requested depth. A request for "chat only" or "no note" changes nothing about depth.

### Step 3: Read, then form the critical verdict

Read and check the evidence first; the verdict is *presented* first. It covers:

- **Actual novelty**: compare with specific earlier work and say what is new: a mechanism, a combination, data, scale, or an engineering trade-off. If the earlier work could not be checked, say the novelty judgment is limited.
- **Strongest evidence**: the single most convincing result, the conditions of the comparison, and exactly which claim it supports. Not just "it performs well".
- **Key gap or boundary**: the confound (a hidden factor that could explain the result), missing ablation (an experiment that removes one part to test whether it matters), unfair baseline, cost, or generalization limit that most affects the conclusion. "Not enough evidence" is different from "shown to fail". If no real flaw is found, state the scope that has been validated; never invent a criticism.
- **Clear verdict**: worth close reading / useful idea that needs more evidence / limited added value / not recommended for now. Say what is worth learning and whether reproducing it is worthwhile. Optional labels 🔥 / 👀 / ⚠️ / 🫠 never replace reasons.

Rules for the verdict:
- Be direct, with praise and doubt both tied to methods and evidence.
- Anchor every important judgment to a section, figure, table, equation, or a code location actually inspected.
- Keep three things separate: what the authors claim, what the evidence shows, and your own inference.
- Before saying an ablation, real-world experiment or baseline is "missing", check the relevant sections and any supplement. Unread material is **unverified**, not absent.
- Reading code is not the same as running it; never treat code being available as proof that results reproduce.
- With partial text, give a provisional verdict limited to what was read and list what remains unverified.

Quick summaries, equation extraction and "summarize without evaluating" requests do not need the full verdict.

### Step 4: Write the full note

Use the template in [references/note-template.md](references/note-template.md). Quality rules:

1. **Nothing left out.** Count the figures, equations and tables in the source first; the note must contain all of them. Compare counts at the end. Mark anything inaccessible explicitly instead of inventing it.
2. **Tables**: reproduce every row and column with the exact reported numbers, units and notes; bold the paper's own method as the source does.
3. **Equations**: for each one, give a linked name, the exact LaTeX in a `$$` block (blank lines before and after), its meaning, and every symbol defined. Split very long equations with `aligned`. Run the five-error check in [references/quality-checks.md](references/quality-checks.md).
4. **Figures**: `### Figure N: <original caption>`, the image if a working link is available, then an explanation of what it shows and what it supports. See figure sourcing below.
5. **Concept links**: link each technical concept at first mention as `[[Concept]]` (works in Obsidian and similar notes apps; harmless elsewhere).
6. **No ASCII-art diagrams.** Describe architecture with structured lists and math. If a picture would help, a Mermaid diagram is fine.
7. **Do not invent modules, numbers, links or affiliations to fill the template.** Write "not reported" where the paper is silent.

**Figure sourcing (only if web access is available):**
- Prefer the arXiv HTML page: take each figure's caption and its actual image URL.
- **URL rule (frequent bug):** image `src` values in arXiv HTML often already include the versioned ID, e.g. `2607.04988v1/x1.png`. Then the full URL is `https://arxiv.org/html/` + src. Only when src has no ID prefix (e.g. `figures/fig1.png`) use `https://arxiv.org/html/<id>v1/` + src. Never write a URL with the ID twice in a row (`…/2607.04988v1/2607.04988v1/x1.png` gives an error).
- ar5iv/HTML image numbers (`x1.png`, `x2.png`) do **not** always match figure numbers: icons and sub-figures take numbers too. Match by caption.
- If HTML is missing figures, check the paper's project page.
- With no web access, or for an attached PDF, describe each figure from the PDF in words and note "image not embedded".

### Step 5: Concept notes (optional)

If the student wants them, write a short concept note (template in [references/note-template.md](references/note-template.md)) for each `[[Concept]]` they choose, with this paper listed as a representative work. Suggest a topic folder using the categories in [references/quality-checks.md](references/quality-checks.md). Classify by the paper's main contribution, not by a technique it happens to use (e.g. a robot policy built with flow matching belongs under robot policies).

### Step 6: Final checks before answering

- [ ] Source and reading coverage stated accurately (full / partial, which version).
- [ ] Full reading: number of figures, equations and tables in the note equals the paper's.
- [ ] Every table complete; every equation passes the five-error check.
- [ ] Full reading or critique: the first section after the title, and the opening of the chat reply, is the critical verdict covering novelty, strongest evidence, key gap or boundary, and a clear decision.
- [ ] Key judgments have source anchors; claims, evidence and inference kept apart; unverified items not reported as flaws.
- [ ] Technical terms linked at first mention.
- [ ] Every image link follows the URL rule; inaccessible figures are listed as gaps.

### Batches

For several papers, remove duplicates, process each in turn with the same mode and language, and end with a summary of what was completed and what is outstanding.

## Output

For a full reading or critique, the chat reply is ordered:

1. **Critical verdict** (short): the decision, the key evidence, and the boundary that most affects it.
2. **The note** in one markdown block or a sequence of sections, following [references/note-template.md](references/note-template.md), with YAML front matter (title, method_name, authors, year, venue, tags, image_source, source_url, created, language) at the top and the full verdict as the first body section.
3. **Concept notes**, if requested.
4. **Gaps**: anything not read, figures not embedded, items to verify.

Name the note after the method or model (e.g. `Pi05.md`, Greek letters written in ASCII, no year), taken from the title or the "we propose …" sentence. If the app can create files, offer the note as a downloadable `.md`; it can be pasted into Obsidian, Notion or any notes app.

## Limits of the phone version

- The original saved notes into an Obsidian vault, searched and re-filed papers in a Zotero library, downloaded and extracted figures (pdfimages and a link-checking script), refreshed index pages, committed to Git, and ran a background batch daemon. Here the note is returned in the chat (or as a downloadable file), figures are linked only if web access is on, and filing is a suggestion.
- The Chinese–English CV/DL terminology glossary was dropped; terms are explained inline instead.
