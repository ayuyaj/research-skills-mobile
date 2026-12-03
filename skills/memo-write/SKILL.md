---
name: memo-write
description: Scaffolds and indexes analytic memos for qualitative research - definitional, comparative, reflexive, integrative and decision memos - grounded in specific coded excerpts, while leaving the interpretation to the researcher and marking any drafted interpretation as a draft to own. Use when the student wants to write a memo about a code or category, compare cases, reflect on their own assumptions or on human-vs-AI coding disagreements, record why a code was split, merged, renamed or dropped, or start and maintain a memo bank.
license: MIT
---

# Analytic Memo Writing

Helps a student write **analytic memos**: short notes in which a qualitative researcher thinks on paper about what their data mean. In grounded theory (a method that builds theory up from the data), memos should be written "early and often" (Charmaz 2014, Ch. 7). A memo records why a code means what it means, how two cases compare, how the researcher's own position shapes the reading, how categories relate, and why a coding decision was made.

Key words, explained once:
- **Code**: a short label attached to a piece of data (e.g. "fear of failure" attached to an interview sentence).
- **Codebook**: the list of codes with definitions, rules for when each applies, and examples.
- **Unit**: one coded piece of data (a sentence, answer or passage), with an ID such as `P3-Q2`.
- **Category**: a higher-level idea that groups several codes.

A memo is **not** a log of what tools did. Memos record what the researcher is coming to understand; keep any record of tools, files and processing separate.

## What to give me

- What the memo is about: a code, a category, two cases to compare, a coding decision, or something that surprised you.
- Your own thinking so far, in any form (rough notes, voice-typed text, a photo of handwritten notes). The memo is yours; I structure it and tie it to evidence.
- The codebook entries involved (pasted, attached or photographed). Needed to name codes accurately.
- Optionally, the evidence: coded excerpts (a pasted table or spreadsheet export with unit ID, text, code, and confidence if you have it), a list of disagreement cases between two coders (for example you and an AI), or negative cases (data that do not fit).

I ask for missing pieces one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices: which memo type, what the interpretation is, and whether a codebook change is justified.

### The ownership rule (applies to every step)

Memos are the researcher's interpretation. I **scaffold, prompt, structure and ground in evidence**; I do not author the interpretation.

- If the student asks me to draft interpretive content, every interpretive sentence is prefixed with `> [DRAFT — yours to own, edit, or delete]`.
- Factual scaffolding (verbatim quotes, codings, comparison tables, links) is not marked.
- When unsure whether a sentence is interpretation, mark it.
- A memo containing unedited drafted interpretation has `status: draft`. Only the student changes it to `owned`.

### Steps

1. **Identify the memo type** from the request (table below). If it is ambiguous, ask once, offering the five types with one-line descriptions. If one piece of thinking spans two types (e.g. a disagreement prompts a comparison and a reflection), write two linked memos rather than cramming one.
2. **Gather evidence.** Pull the relevant codebook entries. If coded excerpts or case lists were given, extract the specific unit IDs with their **verbatim** text, coding, confidence and rationale. Never invent quotes or unit IDs. If evidence is missing, write `MISSING: <what>`.
3. **Scaffold the memo** with that type's structure from [references/memo-types.md](references/memo-types.md): evidence already filled in, interpretive slots left for the student, with a guiding question in each slot. Fill a slot only if the student asks for a draft, and mark it.
4. **Add the header and links** from [references/format-and-index.md](references/format-and-index.md): filename `<type>-<slug>-<YYYY-MM-DD>`, the codes, categories and units concerned, the evidence sources, links to related memos as `[[memo-slug]]`.
5. **Update the memo index**: one row per memo (date, type, title, what it concerns, status). Keep it in the chat; if the student pastes their existing index, add to it.
6. **Hand off.** List dangling `[[links]]` (memos worth writing next). If a decision memo implies a codebook change, say what the change would be, but leave writing the new codebook entry as a separate step. If the memo raised a question that more cases could answer, suggest which cases to look for (e.g. negative cases that would contradict a proposed relationship).

### Memo types

| Type | Captures | Typical trigger |
|---|---|---|
| `definitional` | What one code or category *means* and where its boundary lies | A code's definition is being sharpened or contested |
| `comparative` | Constant comparison: how two units, codes or groups differ | Two cases look alike but are coded differently |
| `reflexive` | The researcher's preconceptions, position, emotional response | Surprise, discomfort, or a strong prior expectation shaping the reading |
| `integrative` | Relationships *between* categories; raising codes to categories | Moving from codes towards a theory |
| `decision` | Why a code was split, merged, renamed or dropped | A codebook change is being considered or made |

The five-type taxonomy is a synthesis by the original skill's author, built on Charmaz (2014, Chs. 7–8) and Saldaña (2016, Ch. 2).

### Disagreement as a mirror

When the student has coded data alongside an AI or a second coder, disagreements are not only errors to fix in the codebook. Where two coders diverge often reveals an unstated assumption on one side (Smirnov 2024). Offer a reflexive or comparative memo seeded from those cases.

### Research frame

Ask (once, if relevant) whether the project is **positivist** (codes as measurement; agreement between coders matters), **constructivist** (codes as interpretation; the researcher's reflexivity is central) or **pragmatic** (agreement used as a practical tool, not the final judge). Default: pragmatic, and say it was not declared. Under a constructivist frame, memo-writing is a required step, and low-confidence or disputed cases are framed as points of interpretive tension, not defects.

### Do not

- Mix memos with tool or processing logs.
- Write the student's interpretation for them without the draft marker.
- Invent quotes, unit IDs or sources.
- Overwrite an existing memo. New thinking on the same topic is a dated new section (`## Update YYYY-MM-DD`) or a linked follow-up memo; the history is part of the memo's value.
- Turn a memo into a codebook rewrite. A memo can argue for a change; the change itself is a separate step.

## Output

1. The memo as one markdown block: header (see [references/format-and-index.md](references/format-and-index.md)) then the type's scaffold with evidence filled and interpretive slots open or marked as drafts.
2. The updated memo index table.
3. A short hand-off: dangling links, suggested next memo, any suggested codebook change or cases to look for.
4. A one-line provenance note, kept apart from the memo: the evidence sources used and which sections (if any) contain drafted interpretation.

If the app can create files, offer the memo as a downloadable `.md`; otherwise the student copies it into their notes.

## Limits of the phone version

- The original wrote memos into a `memos/` folder, maintained `memos/INDEX.md`, wrote a separate audit file per run, and read codings CSVs and reports produced by companion skills (case finder, reliability report, codebook revision). Here the student pastes the codebook entries and evidence, and the memo, index and provenance note are returned in the chat.

## Sources

- Charmaz, K. (2014). *Constructing Grounded Theory* (2nd ed.). SAGE. Ch. 5 (constant comparison), Ch. 6 ("Wrestling with Preconceptions"), Ch. 7 (memo-writing), Ch. 8 (theoretical sampling and saturation).
- Saldaña, J. (2016). *The Coding Manual for Qualitative Researchers* (3rd ed.). SAGE. Ch. 2 (analytic memos).
- Smirnov, E. (2024). Enhancing qualitative research in psychology with large language models. *Qualitative Research in Psychology*. https://doi.org/10.1080/14780887.2024.2428255 (p. 8: AI-vs-human differences as a prompt for reflexivity).
- O'Connor, C., & Joffe, H. (2020). Intercoder reliability in qualitative research: Debates and practical guidelines. *International Journal of Qualitative Methods, 19*, 1–13 (a defence of reliability that surveys the objections to it, p. 4).
