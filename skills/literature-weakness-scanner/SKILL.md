---
name: literature-weakness-scanner
description: Scans a body of literature (ideally 10–20 papers on one focused topic) for recurring weak arguments, unsupported assumptions, data limitations, identification problems, contradicted findings and rhetorical overreach, ranks them by severity, and turns them into research gaps. Use when stress-testing a field or a reading list to find where a new project could contribute. Not for reviewing the student's own paper or for a full peer review of a single paper.
license: MIT
---

# Literature Weakness Scanner

Finds the weakest arguments across a set of other people's papers: logical flaws, data limits, unsupported claims and findings that other work contradicts. Weak spots in a field are where new research has room to contribute.

This scans *other people's* work. To stress-test the student's own argument, or to review one paper in depth, a different kind of review fits better; say so if that is what the student actually wants.

## What to give me

- **The corpus** (the set of papers), in any of these forms:
  - attached PDFs, or pasted abstracts, results sections and conclusions;
  - a reference list or bibliography (titles, authors, years);
  - just a topic, if web search is available in this chat.
- **The topic or question** the papers are about, in one sentence.
- Optionally, the student's own planned project, so the final section can link weaknesses to it.

Works best with 10–20 papers on one focused topic. Fewer papers still work, but cross-paper checks (Phase 3) get weaker; say so in the report. Ask for missing inputs one at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (which papers to include, which weakness to build on).

### Phase 1: Assemble the corpus

1. List every paper you will scan with author, year and title, and note how much of it you actually have: **full text**, **abstract only**, or **title only**.
2. If the student gave only a topic: if web search is available in this chat, use it to find candidate papers and show the list for the student to approve before scanning. Otherwise ask the student to paste abstracts or attach the papers. Never scan a paper you have not seen.
3. Prioritise **empirical papers making causal or strong claims** (papers that say X *causes* Y, or make big general statements). These are most likely to have weaknesses worth finding.
4. A paper you only have as a title cannot be scanned. Mark it "not read" and leave it out of the findings.

### Phase 2: Extract weaknesses, paper by paper

For each paper, look for these five kinds of weakness:

1. **Logical flaws**
   - Non sequiturs: conclusions that don't follow from the evidence.
   - Circular reasoning: assuming what they are trying to prove.
   - False dichotomies: presenting only two options when more exist.
   - Hasty generalisation: broad conclusions from narrow evidence.
2. **Data limitations**
   - Small samples without a power analysis (a calculation of how many cases are needed to detect an effect).
   - Non-representative samples, with claims that the result applies to everyone.
   - Measurement issues: self-report bias (people misreporting about themselves), proxy variables (measuring something related instead of the real thing).
   - Missing data handled without a sensitivity analysis (checking whether results change under different assumptions).
3. **Identification problems** (whether the design can really show cause and effect)
   - Causal claims from observational data (data the researchers only watched, not controlled) without a credible design.
   - Omitted variable bias (a hidden third factor driving both things) acknowledged but not addressed.
   - Reverse causality (Y might cause X instead) not ruled out.
   - Weak instruments, if the paper uses instrumental variables.
4. **Contradicted claims**
   - Findings that conflict with other papers in the corpus.
   - Claims undermined by the authors' own robustness checks (extra tests that should give the same answer).
   - Results that don't survive alternative specifications (other reasonable ways of running the analysis).
5. **Rhetorical overreach**
   - Abstract claims stronger than the evidence supports.
   - Policy recommendations not grounded in the findings.
   - "First to study X" claims that ignore prior work.

For every weakness, record the **verbatim quote** of the weak claim and its page number, taken only from text the student provided. If you only have the abstract, say "abstract only" and do not invent a page. Never paraphrase and present it as a quote.

### Phase 3: Validate across papers

For each weakness:

1. Check whether other papers in the corpus already flag it.
2. Look for papers that contradict the weak claim. If web search is available in this chat, use it and give each source with enough detail for the student to find it. Otherwise, write "not checked" and suggest search terms the student can try on Google Scholar or a library database.
3. Check whether the same authors addressed the weakness in later work (same method: search if available, otherwise mark "not checked").

Never invent a contradicting paper, citation, DOI or finding. If you cannot verify a source in this chat, mark it **[to verify]**.

### Phase 4: Rank by severity

| Severity | Criteria |
|----------|---------|
| **Fatal** | The core finding is likely wrong; the paper's contribution doesn't hold. |
| **Serious** | A major limitation that significantly qualifies the findings. |
| **Moderate** | A real limitation the authors should have discussed. |
| **Minor** | A weakness that doesn't undermine the main claims. |

Be fair: a weakness the authors openly discuss and test is usually less severe than one they ignore. Reserve "Fatal" for cases where the evidence in hand really supports it.

### Phase 5: Write the report

Use the format below. Then ask the student which opportunity they want to pursue.

## Output

A markdown report in the chat (offer it as a downloadable .md or .docx file if the app can create files):

```markdown
# Weakness Scan: [Topic]

**Date:** YYYY-MM-DD
**Corpus:** [N] papers ([n] full text, [n] abstract only; [n] not read)
**Weaknesses identified:** [N] (Fatal: X, Serious: Y, Moderate: Z, Minor: W)

## Top 5 Weaknesses

### 1. [Paper — Author (Year)]

**Claim:**
> "[Verbatim quote of the weak claim]" (p. XX)

**Flaw:** [Type: logical / data / identification / contradiction / rhetorical]

**Why it's weak:** [Specific explanation of the logical flaw or data limitation]

**Already contradicted by:**
- [Paper A (Year)] — [How it contradicts]   (or "not checked" / [to verify])

**What evidence WOULD make it strong:** [What the authors would need to show]

**Severity:** [Fatal / Serious / Moderate / Minor]

**Opportunity for your research:** [How this weakness creates space for new work]

### 2. [Paper — Author (Year)]
...

## Field-Level Vulnerabilities

Patterns that recur across multiple papers:

1. **[Vulnerability]** — seen in [N] papers
   - Papers affected: [list]
   - Why nobody has addressed it: [likely explanation]
   - How to exploit it: [what a new paper could do]

## Contradiction Map

| Claim | Paper A says | Paper B says | Who has better evidence? |
|-------|-------------|-------------|------------------------|

## Implications for Your Research

- **Strongest opportunity:** [The biggest gap this scan reveals]
- **Contribution framing:** "[Your project] addresses the [specific weakness] in [prior work] by [your approach]"
- **Caution:** [Any weakness that also applies to your planned approach]

## Coverage notes
[Papers read only as abstracts, checks not done, sources marked to verify]
```

## Limits of the phone version

The original read PDFs from a project folder, used a separate scholarly search command-line tool for the contradiction step, and saved the report as `WEAKNESS-SCAN.md`. This version works from papers attached or pasted in the chat, uses web search only if it is turned on, marks unchecked contradictions as "not checked", and delivers the report in the chat.
