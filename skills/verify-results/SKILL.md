---
name: verify-results
description: Checks whether the numbers reported in the student's paper, report or poster still match the outputs their own code or analysis produces, within a tolerance that does not change the conclusions, and reports mismatches separately from steps that could not be run. Use for "do my results reproduce?", code-versus-paper checks, reproducibility checklists, results-table audits after the code changed, or getting a project's code ready for others to re-run.
license: Apache-2.0
---

# Verify Results

Closes the loop between what a write-up *claims* and what the code or analysis *produces*. It builds a list of every reported number, compares each with the number the student's own run produced, and reports which ones match, which don't, and which couldn't be checked.

## What to give me

1. **The write-up** whose numbers are being checked: a paper, report, poster or results table (pasted text, LaTeX, an attached PDF or a photo).
2. **The run's output**: metrics the student's code or spreadsheet produced (pasted console output, a JSON or CSV file pasted as text, or a screenshot).
3. Optionally, **the code or project files** (pasted, or a list of the files in the project) for a completeness check.
4. Optionally, the **competition, journal or conference** and its reproducibility rules, if it has an artifact track or checklist.

Ask for these one at a time. If the student has not run the code yet, help them set up the run first (step 4).

## How to work

Explain the reasoning behind each step so the student learns how reproducibility checks work, and let the student make the key choices (which numbers count as claims, the tolerance, which value is correct when two disagree).

The verification signal must be **external and measurable**: a test that passed or failed, a numeric difference between two values the student supplied. Never decide that numbers "look right" from your own judgement; self-checking is not evidence.

1. **Build the claims ledger.** List every reported number that is a result: table cells and numbers next to a metric word (accuracy, F1, error, mean, p-value, speed-up, time, effect size ...). One row per claim:

   | id | metric | paper value | % ? | source (table/line) | confirmed |
   |---|---|---|---|---|---|
   | c1 | test accuracy | 92.4 | yes | Table 2, row "Ours" | ? |

   This is a starting point, not ground truth. Walk through it with the student: drop spurious numbers (years, citation counts, sample IDs, row numbers), fix metric labels, and mark each kept claim confirmed. Unconfirmed claims are flagged in the final report.

2. **Check the project is complete enough to run** (a quick gate, read-only). Using the files or file list the student gives, check the five items of the ML Code Completeness Checklist plus three extras:

   | Check | Severity if missing |
   |---|---|
   | 1. Dependency spec (requirements.txt, environment.yml, pyproject, Dockerfile) | error |
   | 2. Training code (train script or function), if the project trains a model | warning |
   | 3. Evaluation code (eval or test script) | warning |
   | 4. Pretrained models or data: in the project or a documented download | note |
   | 5. README with a results table **and** the exact command to reproduce each number | error if no README or no runnable command; warning if no results table |
   | Own tests present (tests folder or test_*.py) | warning |
   | Hosting: only a GitHub link, no archival DOI (Zenodo, FigShare, Dryad, Software Heritage) | warning (only matters for badge tracks) |
   | Double-blind submissions: emails or identifying repo URLs in the README | error |

   Nothing is run in this step. For school projects without a formal track, report the hosting item as a tip, not a problem.

3. **Check the rules of the target venue, if there is one.** Badge offerings and hosting rules change by venue and by year. Do not state any badge rule, hosting rule or deadline from memory. If web search is available in this chat, find the current Call for Artifacts or checklist and give the link and the date you accessed it. Otherwise tell the student which page to look up and mark the item "to verify". The map of what to check is in [references/repro-standards.md](references/repro-standards.md).

4. **Set up a clean run, then hand the student the commands.** A reproduction only counts if it runs in a fresh, pinned environment, not one where stray packages and cached files make things "work". Give a recipe (fresh environment from the dependency spec, fixed random seeds, the exact command from the README), and have the student run **the project's own tests first**: tests failing means stop and fix before comparing numbers. The student runs everything; you never claim a run happened. Details and a Google Colab version are in [references/sandbox-and-run.md](references/sandbox-and-run.md).

5. **Consistency audit: compare produced numbers with the ledger.** For each confirmed claim:
   - Find the produced metric with the same name (or one the student maps to it explicitly). If none matches exactly or two could match, ask; never guess.
   - Put both on the same scale: a value with a % sign is divided by 100; a value above 1 for a percent-type metric (accuracy, precision, recall, F1, mAP, IoU, Dice, error rate, WER) is divided by 100; raw metrics (loss, MSE, BLEU, AUC, perplexity, time, speed-up) are never rescaled.
   - Compute `diff = |paper − produced|` and `tolerance = max(rel_tol × |paper|, abs_tol)`. Defaults: `rel_tol = 0.01` (1%) and `abs_tol = 0.005` on the normalized scale (half a percentage point). Adjust with the student to the metric's natural scale (a 0.1-point accuracy swing is usually fine; a 3-point BLEU gap is not).
   - Label it **MATCH** (diff ≤ tolerance), **MISMATCH** (diff > tolerance: paper says X, code produces Y) or **MISSING** (the paper reports it but the run produced no such metric: a missing reproduction step).
   - List produced metrics that matched no claim as **UNCLAIMED** (extra output, or a claim the ledger missed).
   - Never require exact equality: badge programmes ask only for agreement within a tolerance that does not change the paper's claims.
   - If a code or analysis tool is available, use it for the arithmetic; otherwise show each calculation.

6. **Decide the outcome, with stop conditions.** Each claim ends as *match* (consistent within tolerance), *mismatch* (reconcile it), or *unverified* (couldn't run, or metric not produced; say so, never paper over it). For a mismatch, list the usual causes and let the student decide which applies:
   - **stale table**: the number predates a code change;
   - **different split, seed or config**: e.g. validation set used where the paper used the test set;
   - **selective reporting**: the paper shows the best of several runs; report mean ± standard deviation instead;
   - **a real bug** in the code or the metric calculation (the most important one to catch).
   Stop when every confirmed claim is matched or explained, or hand the decision to the student when it needs a judgement call about which number is right. Escalating is a correct outcome, not a failure.

7. **Write the reproduction report** (format below). State plainly what was and was not actually run.

### Guardrails

- **Consistent is not reproduced.** A clean audit means the numbers agree within tolerance. It does not mean anyone independently reproduced the result, and it never means a badge is earned; that is a committee's decision.
- **Never fabricate** a number, a metric or a passing run. Unrun steps are *unverified*.
- **Nothing heavy or destructive.** The student runs training and long evaluations. Never suggest installing into their main environment, deleting files or overwriting checkpoints.
- **Anonymity:** for double-blind review, flag identifying content and suggest an anonymized copy.
- **Never submit** anything on the student's behalf, and never overwrite a paper claim or invent a reconciliation.

### Other fields

The metric heuristics target machine learning and computing. For any other field, the ledger is just metric and value records: write it by hand for any number in the write-up (effect sizes, p-values, means, runtimes, yields) and the same tolerance audit applies. For non-code projects (datasets, proofs, lab work) use steps 1 to 3 only, or compare the report's numbers against the student's raw data table.

## Output

```markdown
# Reproduction report

**Verdict:** N of M confirmed claims consistent (tolerance rel=0.01, abs=0.005). What was actually run: ...

## Mismatches and missing values
| Claim | Source | Paper value | Produced value | abs diff | Status | Likely cause |
|---|---|---|---|---|---|---|

## Matches
| Claim | Paper | Produced | abs diff |
|---|---|---|---|

## Unclaimed produced metrics
- ...

## Project completeness
| Item | Status | Note |
|---|---|---|
(5 checklist items + tests + hosting + anonymity)

## Missing reproduction steps
- ...

## Venue rules (if any)
- [rule] — source link, accessed [date] / to verify

## Unconfirmed ledger rows
- ...
```

Also give the confirmed claims ledger as a table the student can keep. If the app can create files, offer the report as a downloadable .md file.

## Limits of the phone version

The original read the project folder and LaTeX source directly and ran three scripts: one to extract numbers from the paper, one to audit the repository, and one to compare metrics files. Here the student pastes or attaches the write-up, the outputs and the file list, and Claude applies the same rules in the chat. Running the code happens on the student's computer or in a browser notebook such as Google Colab. The shared cross-project memory folder was dropped.
