# PRISMA 2020 flow diagram

The flow diagram maps how records move through the review: identified, screened, assessed for eligibility, included, and excluded (with reasons). Source of the templates: Page et al. (2021), licensed under CC BY 4.0.

## Choosing the template

| Review type | Sources | Template |
|---|---|---|
| New | Databases and registers only | A |
| New | Databases, registers and other sources | B |
| Updated | Databases and registers only | C |
| Updated | Databases, registers and other sources | D |

Most student and first-time reviews use A or B.

### Template A: new review, databases and registers only

```text
IDENTIFICATION
  Records identified from databases (n = ?)   [list per database]
  Records identified from registers (n = ?)
  Records removed before screening:
    Duplicate records (n = ?)
    Records marked as ineligible by automation tools (n = ?)
    Records removed for other reasons (n = ?)

SCREENING
  Records screened (n = ?)                   → Records excluded (n = ?)
  Reports sought for retrieval (n = ?)       → Reports not retrieved (n = ?)
  Reports assessed for eligibility (n = ?)   → Reports excluded, with reasons:
                                                  Reason 1 (n = ?)
                                                  Reason 2 (n = ?) ...

INCLUDED
  Studies included in review (n = ?)
  Reports of included studies (n = ?)
```

### Template B: adds a parallel "other methods" column

```text
IDENTIFICATION (other methods)
  Records identified from: websites (n = ?), organisations (n = ?), citation searching (n = ?), ...
  Reports sought for retrieval (n = ?)       → Reports not retrieved (n = ?)
  Reports assessed for eligibility (n = ?)   → Reports excluded, with reasons (n = ? each)
```

Both columns merge at "Studies included in review".

### Templates C and D: updated reviews

As A and B, plus a stream at the top:

```text
IDENTIFICATION (previous studies)
  Studies included in previous version of review (n = ?)
  Reports of studies included in previous version of review (n = ?)
```

These feed into the final included totals alongside the new search.

## What goes in each box

### Identification

| Box | What to put here | How to get the number |
|---|---|---|
| Records identified from databases | Raw count from each database before de-duplication, listed by name, e.g. "Scopus (n = 245), Web of Science (n = 189), PubMed (n = 112)" | Export and count each search's results |
| Records identified from registers | Results from trial registries (e.g. ClinicalTrials.gov), if searched | Count registry results |
| Duplicate records removed | Records found in more than one database and removed | Reference manager (Zotero, Mendeley, EndNote) or a screening tool (Rayyan, Covidence) |
| Marked ineligible by automation tools | Records removed automatically (e.g. ASReview, Rayyan auto-exclude) | The tool's log; 0 or omit if none |
| Removed for other reasons | E.g. retracted articles, non-English records when no language filter was used | Document and count each decision |

### Screening

| Box | What to put here | How to get the number |
|---|---|---|
| Records screened | Records whose titles and abstracts were read | Identified − duplicates − other removals |
| Records excluded | Excluded at title/abstract screening | Count of "exclude" decisions |
| Reports sought for retrieval | Records that passed screening; full text was sought | Count of "include" or "maybe" decisions |
| Reports not retrieved | Full texts that could not be obtained (paywall, no library loan, author did not reply) | Count of failed retrievals |
| Reports assessed for eligibility | Full texts read and checked against the criteria | Sought − not retrieved |
| Reports excluded, with reasons | Full texts that failed the criteria, each with one specific, countable reason linked to the criteria | E.g. "Wrong population (n = 8)", "Wrong study design (n = 5)", "No relevant outcome (n = 3)", "Not empirical (n = 2)". Never "Not relevant" |

### Included

| Box | What to put here | How to get the number |
|---|---|---|
| Studies included in review | Distinct studies in the synthesis | Count studies in the data extraction sheet |
| Reports of included studies | Documents reporting those studies (may differ from the study count) | Count the documents |

### Other methods (Templates B and D)

| Box | What to put here |
|---|---|
| Records from websites | Found by searching organisational or government websites |
| Records from citation searching | Found in reference lists of included studies (backward) or in papers citing them (forward) |
| Records from organisations | Received from researchers, professional bodies or organisations |

## Arithmetic checks (apply before drawing)

1. Records screened = total identified − duplicates − automation removals − other removals.
2. Reports sought = records screened − records excluded.
3. Reports assessed = reports sought − reports not retrieved.
4. Sum of exclusion reasons = reports excluded at eligibility.
5. Reports assessed − reports excluded = reports of included studies from this stream (add other-methods and previous-review streams where used).
6. Studies included ≤ reports of included studies is usual; if not, check that one report describing several studies is intended.

If a number does not add up, show the student the mismatch and ask which figure is right. Use "n = ?" for numbers not yet known.

## Key terms

- **Record:** a title and/or abstract indexed in a database or register.
- **Report:** a document (article, preprint, thesis, conference abstract, book chapter) giving information about a study.
- **Study:** the underlying investigation; it may be reported in several reports, and one report may describe several studies.
- **Screening** is at title/abstract level; **eligibility** assessment is at full-text level.

## Drawing it in the chat

Mermaid version (fill in the numbers):

```mermaid
flowchart TB
    subgraph Identification
      A["Records identified from databases (n = ?)<br/>Scopus (n = ?) · WoS (n = ?)"]
      R["Records removed before screening:<br/>Duplicates (n = ?)<br/>Automation (n = ?)<br/>Other reasons (n = ?)"]
    end
    subgraph Screening
      S["Records screened (n = ?)"]
      SX["Records excluded (n = ?)"]
      F["Reports sought for retrieval (n = ?)"]
      FX["Reports not retrieved (n = ?)"]
      E["Reports assessed for eligibility (n = ?)"]
      EX["Reports excluded:<br/>Reason 1 (n = ?)<br/>Reason 2 (n = ?)"]
    end
    subgraph Included
      I["Studies included in review (n = ?)<br/>Reports of included studies (n = ?)"]
    end
    A --> R
    A --> S --> F --> E --> I
    S --> SX
    F --> FX
    E --> EX
```

Visual conventions for any drawn version: three horizontal bands (Identification, Screening, Included); main flow boxes in blue/grey; exclusion boxes to the right in amber/orange; arrows between stages. In a Word document, the same layout can be built as a table with merged cells, shaded phase-header rows and "↓"/"→" arrows, labelled "Figure 1. PRISMA 2020 flow diagram of study selection."
