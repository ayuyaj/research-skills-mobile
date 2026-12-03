# Workflows 0–3: codebook and grounded theory

Grounded theory (Glaser and Strauss; Strauss and Corbin; Charmaz) builds a theory up from the data instead of testing one decided in advance. Workflows 1–3 follow its three coding stages: open, axial, selective.

---

## Workflow 0: Develop a codebook

### Step 1: Research question and approach
Clarify with the student:
- the research question(s) the codebook serves;
- the analytic tradition: grounded theory (codes emerge from data), thematic analysis (semantic or latent meaning), content analysis (manifest or latent content), framework analysis (a framework decided in advance), narrative analysis (structural elements of stories);
- strategy: **deductive** (codes from theory), **inductive** (codes from data) or **hybrid**;
- unit of analysis: utterance, sentence, paragraph, speaking turn, episode or whole document.

### Step 2: Initial codes
- **Inductive:** read at least 3–5 transcripts or documents; create codes from recurring patterns, surprising statements and theoretically interesting passages; use in-vivo codes (participants' words) where possible.
- **Deductive:** derive codes from the theory, earlier studies or the research questions; record where each code comes from (cite the source the student supplies; never invent one).
- **Hybrid:** start with a deductive skeleton, then add codes that emerge from the data.

### Step 3: Code hierarchy

| Level | Label | Example |
|-------|-------|---------|
| Parent code (L1) | Broad domain | `IDENTITY` |
| Child code (L2) | Specific dimension | `IDENTITY > racial-identity` |
| Grandchild code (L3) | Fine distinction | `IDENTITY > racial-identity > code-switching` |

Rules:
- at most 3 levels deep (avoid over-fragmenting);
- each parent has 2–8 children;
- codes at the same level are mutually exclusive within their parent, or the overlap is flagged explicitly.

### Step 4: Code definitions

| Field | Content |
|-------|---------|
| Code name | Short label: ALL-CAPS for L1, lowercase-hyphenated for L2/L3 |
| Definition | 1–2 sentences on what the code captures |
| Inclusion criteria | What qualifies a segment |
| Exclusion criteria | What does not qualify (common confusions) |
| Typical example | A representative excerpt from the data |
| Atypical example | A borderline case that still qualifies |
| Notes | Decision rules, flags, links to other codes |

Examples must be real excerpts from the student's data, with segment IDs. If no data has been coded yet, leave the example fields as "to fill from data".

### Step 5: Codebook output
Markdown table with columns: Code ID | Code name | Parent | Level | Definition | Inclusion | Exclusion | Example. For software import, use the CSV layout in `reliability-and-export.md`.

---

## Workflow 1: Open coding

### Step 1: Line-by-line coding
- Segment size: line by line for dense, theory-rich text; paragraph level for descriptive field notes.
- Give each segment one or more codes, and record the exact excerpt beside each code.

### Step 2: Code types

| Type | Description | Example |
|------|-------------|---------|
| In-vivo | The participant's exact words | "walking on eggshells" |
| Descriptive | The researcher's summary label | `navigating-workplace-norms` |
| Process | A verb ending in -ing for an action or change | `negotiating-identity`, `becoming-aware` |

Prefer in-vivo codes in grounded theory: they keep the participant's voice and reveal everyday categories.

### Step 3: Constant comparison (Glaser and Strauss)
1. **Incident to incident:** compare each new segment with earlier segments under the same code. Is it the same phenomenon?
2. **Incident to code:** compare new segments with the code definitions. Does the code still fit, or should it split or merge?
3. **Code to code:** compare codes with each other. Distinct, or overlapping? Merge?
Record each decision in a memo.

### Step 4: Memos

Theoretical memo (emerging ideas and connections):
```
MEMO-T-001: [date]
Codes involved: [code1], [code2]
Observation: [emerging pattern or hypothesis]
Evidence: [segment IDs and short quotes]
Questions: [what to look for next]
```

Methodological memo (decisions about the coding process, sampling, data collection):
```
MEMO-M-001: [date]
Decision: [what was decided]
Rationale: [why]
Implication: [effect on the analysis]
```

Analytic memo (changes to codes):
```
MEMO-A-001: [date]
Code affected: [code name]
Change: [split / merge / redefine]
Rationale: [why, with segment IDs]
```

### Step 5: Frequency and co-occurrence
- **Frequency table:** number of segments per code, sorted from most to least, with the percentage of all coded segments (n ÷ total × 100, one decimal).
- **Co-occurrence table:** for each pair of codes, how many segments (or documents) have both. Build it by going through the coded table row by row and adding 1 to every pair of codes on the same row; list pairs with code A alphabetically before code B, sorted by count.

Use a code tool if available; otherwise build the tables by hand and show the tally.

### Step 6: Coded data
Table: Segment ID | Text excerpt | Code(s) | Code type | Memo reference.

---

## Workflow 2: Axial coding

### Step 1: Gather the open codes
Use the codes from Workflow 1 or the student's coded data. Check: code list, frequencies, memo summaries.

### Step 2: Paradigm model (Strauss and Corbin)

| Component | Question | Example codes |
|-----------|----------|---------------|
| Causal conditions | What leads to the phenomenon? | `experiencing-discrimination`, `resource-scarcity` |
| Phenomenon | The central event or idea | `identity-negotiation` |
| Context | Background conditions | `urban-setting`, `post-migration` |
| Intervening conditions | What strengthens or weakens it? | `social-support`, `institutional-access` |
| Action/interaction strategies | How people respond | `code-switching`, `selective-disclosure` |
| Consequences | Outcomes of the actions | `social-integration`, `emotional-exhaustion` |

### Step 3: Relationships between categories
- **Causal:** A leads to B (arrow)
- **Temporal:** A comes before B
- **Associative:** A and B occur together, direction unclear
- **Conditional:** A leads to B only when C is present

### Step 4: Subcategories and dimensions
For each category: subcategories (more specific instances), properties (attributes) and dimensional range (where cases fall on each property).

| Category | Property | Dimensional range |
|----------|----------|-------------------|
| Identity negotiation | Frequency | Constant ↔ Situational |
| Identity negotiation | Intensity | Surface-level ↔ Deep |
| Identity negotiation | Visibility | Public ↔ Private |

### Step 5: Saturation
- **Saturated:** no new properties or dimensions emerging; all ranges populated.
- **Approaching saturation:** core properties established, some dimensions sparse.
- **Unsaturated:** new properties still emerging; more data needed.
For unsaturated categories, recommend **theoretical sampling**: whom or what to collect next to fill the gaps.

### Step 6: Category map

```
CATEGORY MAP
============

[Causal Conditions]          [Context]
  ├── discrimination    ──→    urban-setting
  ├── resource-scarcity        post-migration
  │
  ↓
[PHENOMENON: Identity Negotiation]
  │
  ├──→ [Action/Interaction]     ←── [Intervening Conditions]
  │      ├── code-switching           ├── social-support
  │      ├── selective-disclosure     ├── institutional-access
  │      └── boundary-work            └── language-proficiency
  │
  ↓
[Consequences]
  ├── social-integration (positive)
  ├── emotional-exhaustion (negative)
  └── hybrid-identity (transformative)
```

A Mermaid flowchart is an alternative if the student's app renders it.

---

## Workflow 3: Selective coding and theory building

### Step 1: Candidate core categories
A core category must: appear frequently across the data; connect to most other categories; explain variation in the phenomenon; be abstract enough to build theory. List 2–3 candidates with evidence for each criterion.

### Step 2: Storyline
Write a 500–800-word narrative connecting all major categories through each candidate core category. It should read as a coherent analytic story, not a list. Let the student choose the core category.

### Step 3: Relate the core category to every other category

| Category | Relationship to core | Evidence strength | Gaps |
|----------|---------------------|-------------------|------|
| [category A] | causal / conditional / ... | Strong / Moderate / Weak | [missing data?] |

### Step 4: Theoretical sampling recommendations
- What cases would disconfirm the theory?
- Which negative cases (that don't fit) have not been examined?
- Which dimensional ranges are under-populated?

### Step 5: Conditional matrix (Strauss and Corbin)

| Level | Conditions | Actions | Consequences |
|-------|-----------|---------|--------------|
| Micro (individual) | ... | ... | ... |
| Meso (organisation, school, group) | ... | ... | ... |
| Macro (society, structures) | ... | ... | ... |

### Step 6: Grounded theory statement
1. **Core category statement:** one sentence naming the core category and its central process.
2. **Theoretical propositions:** 3–5 testable propositions derived from the theory.
3. **Scope conditions:** where and when the theory applies, and where it does not.
4. **Relationship to existing theory:** how it extends, challenges or complements earlier work (only works the student has read or supplied; otherwise mark "to check against the literature").
