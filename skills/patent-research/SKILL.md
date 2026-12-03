---
name: patent-research
description: Patent research aid that builds a prior-art search plan with gap checks, maps a supplied list of patents by owner, class, year and claim type with data-quality checks, and checks an invention against patentability criteria (novelty, non-obviousness, utility, subject matter, enablement) with quoted findings and fixes. Use when the student is planning a prior-art search, mapping the patents in a technology area, judging whether an invention might be patentable, or preparing questions for a freedom-to-operate review with a patent attorney. Research aid only, not legal advice.
license: LicenseRef-MIT-Commons-Clause
---

# Patent Research

Helps a student research patents (legal rights that let an inventor stop others using an invention for a limited time): searching for earlier inventions, mapping who owns what in a field, and checking an idea against the main patentability tests. It is a research aid, not legal filing or legal advice; formal opinions need a licensed patent attorney.

## What to give me

- Which task: **(1) plan a prior-art search**, **(2) map a list of patents**, or **(3) check patentability** of an invention. (Freedom-to-operate questions are handled as background, see the reference.)
- For an invention: the problem, the solution and what is new, ideally as a short list of "novel elements" (the features that make it different).
- Target countries or regions (patents are national: US, EP for Europe, JP, CN, WO for international applications, etc.).
- Optionally: technology classes (CPC/IPC codes), known earlier work, a planned filing date, a list of patents found so far.

Ask about the two or three inputs that matter most for the request, one at a time. If the student wants a result straight away, produce it and state the assumptions at the top. Input tables to fill in are under each workflow.

## How to work

Explain the reasoning behind each step so the student learns how patent research works, and let the student make the key judgments (for example whether the invention would be obvious). Background on criteria, databases, search syntax, claims and freedom-to-operate is in [references/patent-background.md](references/patent-background.md).

Every finding follows the same pattern: **quote** the student's input, state the **rule**, give a **fix**. End each check with a verdict: **PASS** (nothing to fix) or **FIX n** (n findings), plus up to three next actions (the first three distinct fixes).

If the student's input is unusable (for example no keywords and no classes for a search, an empty patent list, or no novel elements for a patentability check), say exactly what is missing in one line and ask for it instead of producing a report.

**Never fabricate.** Do not invent patents, patent numbers, owners, dates, classes, claims or legal status. If web search is available in this chat, use it to look things up (Google Patents, Espacenet, USPTO Patent Public Search, WIPO PATENTSCOPE) and give links; otherwise the student runs the searches and pastes results back. Counts and maps cover only the patents actually supplied.

### Workflow 1: Plan a prior-art search

Input to fill in:

| Field | Example |
|---|---|
| Invention title | Adaptive cache eviction using learned reuse distance |
| Novel elements (one short phrase each) | learned reuse-distance predictor; per-tenant eviction budget; online retraining on cache misses |
| Keyword groups (a term plus synonyms, one group per idea) | [cache eviction, cache replacement, page replacement]; [reuse distance, stack distance]; [tenant, multi-tenant, namespace] |
| CPC/IPC classes | G06F12/123; G06F12/0802; G06N20/00 |
| Jurisdictions | US, EP, JP |
| Filing deadline (YYYY-MM-DD) | 2027-02-15 |
| Non-patent sources | conference proceedings, arXiv, GitHub |

Steps:
1. **Build the queries.** Inside each keyword group join terms with OR, putting multi-word terms in quotes; join groups with AND, e.g. `("cache eviction" OR "cache replacement") AND ("reuse distance" OR "stack distance")`. Classification query: `(CPC="G06F12/123" OR CPC="G06F12/0802")` using only correctly formatted classes. Combined query = keyword query AND class query.
2. **List the databases** per jurisdiction: US → USPTO Patent Public Search, Google Patents (US filter); EP → EPO Espacenet, Google Patents (EP filter); JP → JPO J-PlatPat, Espacenet (JP filter); CN → CNIPA patent search, Espacenet (CN filter); WO → WIPO PATENTSCOPE; GB → UK IPO search, Espacenet (GB filter); KR → KIPRIS, Espacenet (KR filter). Always add Espacenet (worldwide). Each search is limited to documents published on or before the filing deadline.
3. **Check for gaps** and report each one as quote / rule / fix:

   | Check | Rule | Fix |
   |---|---|---|
   | A novel element has no matching keyword group (none of its words of 4+ letters, compared on their first 5 letters, appears in any group) | Every novel element needs a keyword group | Add a synonym group for it, e.g. [longest word, synonym, foreign term] |
   | A keyword group has only one term | A single-term group misses synonyms (heuristic) | Add at least two synonyms or spellings |
   | No classes given | Keyword-only search misses art that uses other words | Look up the nearest CPC classes (CPC scheme on EPO/USPTO sites) |
   | A class is badly formatted | CPC/IPC format is section letter (A–H or Y), 2 digits, letter, 1–4 digits, slash, 2+ digits, e.g. G06N3/04 | Rewrite it in that form |
   | No non-patent sources | Non-patent literature is prior art too | Add conference proceedings, arXiv, GitHub, product manuals |
   | No jurisdictions | Jurisdictions decide which databases are searched | List them, e.g. US, EP, JP, CN |
   | Unknown jurisdiction code | It has no database mapping | Use a listed code or search it via Espacenet |
   | Only one jurisdiction | Single-country search misses foreign art (heuristic) | Add EP and WO at minimum |
   | No filing deadline, or not YYYY-MM-DD | The filing date sets the prior-art cut-off | Give it as YYYY-MM-DD |
   | No novel elements | Claims are searched element by element | List each novel element as a short phrase |

4. **Add the citation walk:** from the top 3 hits per database, follow backward citations (what they cite) and forward citations (who cites them later), and record any non-patent literature they cite.
5. **Give a search log** for the student to fill in as they run the searches: date executed, database, query, filters, total hits, relevant hits, notes per relevant hit.

### Workflow 2: Map a list of patents (IP landscape)

Input to fill in (one row per patent the student has found):

| ID (publication number) | Title | Assignee (owner) | Filing date (YYYY-MM-DD) | Primary class | Claim type | Status |
|---|---|---|---|---|---|---|
| US10000001B2 | … | Acme Inc | 2019-03-01 | G06F12/123 | method | active |

Also: the landscape name and the "as of" date (when the records were pulled). Claim type is one of method, system, apparatus, composition, use, combination. Status is one of active, expired, pending, abandoned.

Steps:
1. **Data-quality checks** (each as quote / rule / fix):
   - "As of" date missing or not YYYY-MM-DD (it dates the landscape and sets the term check).
   - A record with no ID; duplicate IDs (they inflate counts; keep one record per patent).
   - Filing date missing, not YYYY-MM-DD, or later than the as-of date.
   - Missing primary class (drives clusters) or missing assignee (drives owner clusters).
   - Status missing or not one of the four values; claim type not one of the six.
   - Status "active" but more than 20 years have passed since filing (utility patents usually last 20 years from filing; this heuristic ignores term adjustments): check the register and set to expired if so.
2. **Cluster** every record supplied (duplicates included, which is why they should be fixed first): by status; by filing year; by claim type; top assignees with count and share (%) of the list; a heatmap table of class × assignee counts; **crowded classes** (count at or above a threshold, default 5, adjustable) and **thin classes** (2 or fewer).
3. **Add the notes:** counts cover only the patents supplied; "crowded" and "thin" describe how the list was collected, not the whole patent world, and are not proof of white space (an empty area) or of freedom to operate. If one assignee holds 40% or more of the list, say the list may be biased toward it.
4. **Interpret carefully** using the landscape guidance in the reference: who files most, who entered recently, filing trends, claim-type mix, white-space candidates and why white space is not always an opportunity.

### Workflow 3: Check patentability

Input to fill in:

| Field | Value |
|---|---|
| Invention title | |
| Novel elements | (list) |
| Closest prior art | For each reference: name, which novel elements it discloses (use the same wording), publication date |
| Filing jurisdiction | US (default for subject-matter notes) / EP / … |
| Filing date (optional) | YYYY-MM-DD |
| Subject-matter category | method, system, composition, software, diagnostic, business, other |
| Would it be obvious to a skilled person? | true / false (the student's judgment) |
| Useful for its stated purpose? | true / false |
| Does the description let a skilled person build it? | true / false |
| Evidence of long-felt need / commercial success (optional) | low / medium / high |

There is **no numeric score**, by design. Assess each criterion as **OK**, **RISK**, **FAIL** or **NOT ASSESSED**, each with quote, rule and fix:

1. **Reference hygiene (novelty, RISK):** a disclosed element that matches no novel element (fix the wording or add the element); a publication date not in YYYY-MM-DD; a reference published after the filing date is not prior art (drop it unless an earlier disclosure exists).
2. **Novelty** (US 35 USC 102 / EPC Art. 54): no usable references → NOT ASSESSED (run the search first). One reference disclosing every novel element → **FAIL** ("anticipates the claim"; fix: narrow the claim with an element that reference lacks, or drop the filing). Otherwise **OK**, naming the elements found in no reference, or noting that each reference covers only part.
3. **Non-obviousness** (35 USC 103 / inventive step, EPC Art. 56): judgment missing → NOT ASSESSED. Declared obvious → **FAIL** (fix: add a technical feature not in the references, or document secondary considerations such as long-felt need or commercial success rated medium or high). Declared non-obvious but two or more references together cover all elements → **RISK** of a combination rejection (fix: write down why a skilled person would not combine them: teaching away, unexpected result, no motivation). Otherwise **OK**.
4. **Utility** (35 USC 101 / industrial applicability): true → OK; false → **FAIL** (state a specific, credible use); missing → NOT ASSESSED.
5. **Subject matter eligibility:** software in the US → **RISK** (abstract-idea scrutiny after *Alice*, 2014; claim a specific technical improvement such as speed, memory or accuracy); software elsewhere → **RISK** (EPC Art. 52 technical character; frame the claim around the technical effect and means); diagnostic → **RISK** (natural correlations often ineligible after *Mayo*, 2012; add a concrete treatment or application step); business method → **RISK** (*Bilski* 2010, *Alice* 2014; recast around a technical implementation or consider a trade secret); method, system, composition, other → OK; missing or unknown → NOT ASSESSED.
6. **Enablement** (35 USC 112): true → OK; false → **FAIL** (add implementation detail and at least one worked example); missing → NOT ASSESSED.

Rank the non-OK items FAIL first, then NOT ASSESSED, then RISK; the first three fixes are the next actions. Always end with: "Research aid, not a legal opinion. Judgments marked as yours are echoed, not verified."

### Advice that applies to every workflow

- Search by classification as well as keywords, in several databases and countries, and include non-patent literature (papers, code, products, talks).
- **Public disclosure before filing** (a science fair, a talk, a blog post, a video) can destroy patentability outside the US; the US has a one-year grace period, many countries have none. Warn the student before they present an invention publicly.
- Patentability is not freedom to operate: a patent on your invention does not mean you may use it without infringing someone else's patent.
- Patents are national, legal status changes, and a landscape is only current on the day it is built.
- Alternatives may suit better: a trade secret, or a defensive publication (publishing so nobody can patent it).
- For anything beyond research (drafting or filing an application, a freedom-to-operate, infringement or validity opinion), the student needs a licensed patent attorney; at school level, involve a teacher or parent first.

## Output

```text
Prior-art search plan: <title>
Read: 3 novel elements, 3 keyword groups, 3 classes, 3 jurisdictions, 3 non-patent sources
Combined query:
  ("cache eviction" OR ...) AND (...) AND (CPC="G06F12/123" OR ...)
Databases:
  - USPTO Patent Public Search (US), published on or before 2027-02-15
  - ...
Non-patent sources: ...
Log columns: date_executed, database, query, filters, total_hits, relevant_hits, notes_per_relevant_hit

Gaps:
  1. novel element: "self-healing lattice"
     rule: every novel element needs a keyword group
     fix: add a synonym group for it, e.g. ["healing", "<synonym>", "<foreign-term>"]
Next actions:
  1. ...
FIX 7 gaps
```

The landscape report lists read counts, status, filings by year, claim types, top assignees with shares, crowded and thin classes, the class × assignee heatmap table, notes, data issues and the verdict. The patentability report lists each criterion as `[STATUS] criterion: quote` with its rule and fix, then next actions, the disclaimer and the verdict. Use markdown tables where they read better on a phone.

## Limits of the phone version

The original runs three offline Python tools (search planner, landscape mapper, patentability checker) on JSON files. Here Claude applies the same rules, thresholds and messages to tables the student fills in. Neither version queries patent databases by itself; here Claude can search only if web search is turned on, otherwise the student runs the planned searches and pastes results back.
