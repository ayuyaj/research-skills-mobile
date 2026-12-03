# Workflows 4–5: thematic analysis and content analysis

---

## Workflow 4: Reflexive thematic analysis (Braun and Clarke)

In reflexive thematic analysis the researcher's interpretation and position are part of the method, not a bias to remove. Claude can suggest codes and themes, but the student's reading leads.

### Step 1: Familiarisation
- The student reads each transcript or document in full, at least twice.
- Record first impressions, questions and striking passages (with segment IDs).
- Note the student's own position: what in their background might shape how they read the data?

### Step 2: Initial codes
Code the whole dataset systematically:
- **Semantic codes:** surface meaning (what participants say explicitly);
- **Latent codes:** underlying assumptions, ideas or ways of seeing;
- **Inductive codes:** from the data, without a framework;
- **Deductive codes:** from the research questions or theory.

Table: Segment ID | Text | Semantic code(s) | Latent code(s) | Notes

### Step 3: Search for themes
Cluster codes into candidate themes:
- group codes that share a central organising concept;
- a theme is **not** just a topic or area ("school", "family"); it captures a pattern of shared meaning ("school as a place where you have to perform");
- each theme needs a central concept, supporting codes and data extracts.
Produce a preliminary theme list with supporting codes.

### Step 4: Review themes
1. **Level 1, coded extracts:** re-read all extracts for each theme. Do they cohere? Split themes that are too broad; merge themes that overlap.
2. **Level 2, whole dataset:** re-read the whole dataset against the theme map. Are the themes faithful to the data as a whole? Is any data left without a home?

Theme map:
```
THEME MAP
=========
Theme 1: [Name]
  ├── Code A (15 extracts)
  ├── Code B (9 extracts)
  └── Code C (6 extracts)

Theme 2: [Name]
  ├── Code D (12 extracts)
  ├── Code E (8 extracts)
  └── Subtheme 2a: [Name]
        ├── Code F (5 extracts)
        └── Code G (3 extracts)
```
Extract counts must come from the coded table, not estimates.

### Step 5: Define and name themes
For each theme:
- **Name:** concise and evocative, not just a topic label;
- **Description:** 2–3 sentences on its essence, scope and boundaries;
- **Relationship to other themes:** how the themes connect and form the overall story.

### Step 6: Write-up
- An analytic narrative organised by theme (not a code-by-code report).
- 3–5 example quotes per theme, verbatim, with participant pseudonyms (e.g. "P04, age group 15–16").
- Interpretation linking themes to theory and the research questions.
- Theme prevalence: how many participants or documents show each theme (counted from the table).

---

## Workflow 5: Systematic content analysis (Krippendorff)

Content analysis counts how often defined categories appear, so it needs clear rules and checked agreement.

### Step 1: Units of analysis

| Unit type | Definition | Example |
|-----------|-----------|---------|
| Sampling unit | What is selected for analysis | News articles from 2020–2024 |
| Recording unit | What is coded | Each paragraph mentioning immigration |
| Context unit | What gives context for coding | The full article |

### Step 2: Coding scheme
- **Manifest content:** explicitly present (countable words, phrases, topics).
- **Latent content:** underlying meaning (tone, framing, ideology).
- Define every code with inclusion and exclusion criteria, using the Workflow 0 format.

### Step 3: Pilot coding
- Select 10–15% of the material for a pilot.
- Train coders with the codebook and practice examples.
- Code the pilot independently.
- Discuss disagreements and refine the codebook.

### Step 4: Inter-coder reliability
Compute Cohen's kappa (2 coders, categories) or Krippendorff's alpha (any number of coders, any measurement level, missing data allowed) using the methods in `reliability-and-export.md`.

Benchmarks for content analysis:
- above 0.80: excellent agreement;
- 0.67–0.80: good (acceptable for most purposes);
- below 0.67: recode and retrain.

Repeat the pilot until kappa is at least 0.70. Record every codebook revision.

### Step 5: Frequencies and cross-tabulation
- **Frequency table:** count per code, percentage = n ÷ total × 100, rounded to one decimal, sorted from most to least.
- **Cross-tabulation:** counts of each code by document type, speaker or time period (codes as rows, groups as columns, empty cells as 0).

### Step 6: Visualisation
- Code frequency: a horizontal bar chart, codes ordered by count.
- Co-occurrence: a heatmap of the code-by-code counts.
In the chat, give these as markdown tables (optionally with a simple text bar such as `████ 12`). If a code tool is available, it can draw the charts; otherwise give the student matplotlib code to run in Google Colab, or steps to make the chart in Google Sheets.

### Content analysis report
```markdown
## Content analysis: [topic]
**Units:** sampling [..], recording [..], context [..]
**Codebook:** [n] codes ([manifest/latent])
**Pilot:** [n] units ([x]% of corpus), [n] rounds, final kappa/alpha = [x]
**Frequencies:** [table]
**Cross-tabulation:** [table]
**Interpretation:** [what the patterns show, limited to what was counted]
```
