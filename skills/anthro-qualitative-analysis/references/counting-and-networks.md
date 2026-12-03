# Counting, Agreement and Networks of Codes

How to compute code frequencies, co-occurrences and intercoder agreement in the chat, and how to draw and read a network of codes. If a code or analysis tool is available, use it; otherwise work the numbers out step by step and show the working. Counts describe the coding; they never decide significance on their own.

---

## 1. Code frequencies and status distribution

From the coded data table, count for each code:

| Code | Segments coded | Sources (documents) it appears in | Speakers who voice it |
|---|---|---|---|

Report the number of sources and speakers as well as segments: a code with 12 segments all from one talkative participant is different from one with 12 segments across 8 people.

Status distribution:

| Status | Segments | Share |
|---|---|---|
| Deductive_Only | | |
| Inductive_Only | | |
| Both | | |
| No_Codes | | |

---

## 2. Co-occurrence

Two codes co-occur when they are applied to the same segment. Build a matrix with codes as rows and columns; each cell is the number of segments carrying both codes. The diagonal is each code's own frequency.

```
              BELONG_EARNED  BELONG_GIVEN  PRACTICE_RITUAL
BELONG_EARNED      9              1              6
BELONG_GIVEN       1              7              2
PRACTICE_RITUAL    6              2             10
```

List the top pairs, and flag unexpected pairs (codes whose definitions suggest they should not meet). For large codebooks, give only the top 10 pairs.

---

## 3. Intercoder agreement

Use when two people (or the student and a second pass) coded the same segments.

**Percent agreement** (per code): the share of segments where both coders made the same decision (both applied the code, or both did not).

**Cohen's kappa** corrects for agreement expected by chance. For one code, build a 2 × 2 table:

| | Coder B: yes | Coder B: no |
|---|---|---|
| **Coder A: yes** | a | b |
| **Coder A: no** | c | d |

N = a + b + c + d

- Observed agreement: p_o = (a + d) / N
- Chance agreement: p_e = [(a + b)/N × (a + c)/N] + [(c + d)/N × (b + d)/N]
- Kappa: κ = (p_o − p_e) / (1 − p_e)

**Worked example**: 20 segments; a = 8, b = 2, c = 3, d = 7.
- p_o = (8 + 7) / 20 = 0.75
- Coder A said yes 10/20 = 0.50; coder B said yes 11/20 = 0.55
- p_e = (0.50 × 0.55) + (0.50 × 0.45) = 0.275 + 0.225 = 0.50
- κ = (0.75 − 0.50) / (1 − 0.50) = 0.50

A common rule of thumb (Landis and Koch 1977) calls 0.41-0.60 moderate, 0.61-0.80 substantial and above 0.80 almost perfect. These labels are conventions, not laws. In this tradition the number matters less than what comes next: list the disagreeing segments, let the student rule on each, and repair the definitions that caused them.

Disagreement table for rulings:

| Segment ID | Text (short) | Coder A | Coder B | Relevant definitions | Student's ruling | Rule to add to codebook? |
|---|---|---|---|---|---|---|

Ask the student to rule before showing my own suggestion, so my view does not anchor theirs.

---

## 4. Networks of codes

A coded dataset is already a network: codes in the same segment are tied; speakers are tied to the codes they voice; lenses are tied by segments where they applied a common code. Drawing it is a way of reading the analysis, not a result.

### When a network helps

- **After coding, before themes**: clusters of codes that travel together are candidate themes; a code bridging two clusters may need splitting or may be a theme itself.
- **Comparing speakers or sources**: a speaker-to-code network shows who voices what; a speaker at the edge is coded differently from the rest, which is a finding or a coding problem.
- **Comparing lenses**: weak ties between lenses are the lens-specific findings; strong ties are the convergent ones.

It does not help with fewer than about a dozen codes (a table is clearer) or when each segment got only one code (nothing co-occurs).

### Drawing it in the chat

Use a Mermaid graph with edge labels as co-occurrence counts, keeping only ties at or above a stated threshold:

```mermaid
graph LR
  BELONG_EARNED ---|6| PRACTICE_RITUAL
  BELONG_GIVEN ---|2| PRACTICE_RITUAL
  BELONG_EARNED ---|1| BELONG_GIVEN
```

For larger sets, give an edge list table (Code A | Code B | Segments together) and a short description of clusters.

### Reading the map

- **Compute before you claim.** Identify clusters from the counts (which codes mostly tie to each other rather than to others), then check the picture matches. Without software, community detection is a judgement: say so, and do not colour or name clusters that the counts do not clearly support.
- **Name the ties.** A tie means "applied to the same segment", nothing more. Say that in the caption.
- **Hubs belong to this data.** A code with many ties is broad, frequent or both. Never call the pattern "scale-free" or a "power law".
- **Isolates and separate parts are findings.** A code with no ties was never applied with another; a separate component is part of the data that never meets the rest. Ask why before removing them.
- **State the threshold.** Dropping rare co-occurrences changes the picture; say which minimum count the map uses.

### Captions

Every map comes with: the data and coding pass it came from; what a node and a tie mean; the threshold; what any size or colour encodes; and what the map does and does not show. A map without that is a picture, not evidence.

**Further reading named by the original**: Jacomy, M. (2020) "Epistemic Clashes in Network Science", *Big Data & Society*; Blondel, V. D. et al. (2008) on modularity. **Added here**: Landis, J. R. and Koch, G. G. (1977) "The Measurement of Observer Agreement for Categorical Data", *Biometrics* 33(1): 159-174.
