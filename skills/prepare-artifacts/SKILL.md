---
name: prepare-artifacts
description: Prepares a research project's code and data as a reproducibility artifact for submission, sharing or badging - the README and artifact appendix, run instructions, an anonymized copy for double-blind review, and archival DOI guidance (Zenodo version versus concept DOI, Software Heritage) - and checks it against the ML Code Completeness checklist and the venue's current artifact rules. Use when the student mentions artifact evaluation, reproducibility badges, packaging or anonymizing code, a Zenodo DOI, or a NeurIPS or ACL reproducibility checklist.
license: Apache-2.0
---

# Prepare Artifacts

Turns a research project's code and data into a package others can find, run and cite: a clear README, the exact commands to reproduce each result, an anonymized copy if reviewers must not know who wrote it, and a permanent archived copy with a DOI (a permanent link used to cite it). It prepares and checks the package; it never claims results reproduce and never submits anything.

## What to give me

1. **The project**: a list of its files and folders (a screenshot of the file list works), the README, and any key files pasted in.
2. **Where it is going**: the conference, journal, competition or repository, and the track (e.g. artifact evaluation after acceptance), or simply "I want to share my code properly".
3. **The paper's main claims**, for a per-claim reproduction plan.
4. Whether this is the **review-phase** copy (often anonymous) or the **final** published copy. This changes everything: an anonymized ZIP versus a version DOI.

Ask for these one at a time.

## How to work

Explain the reasoning behind each step so the student learns how research code is shared and checked, and let the student make the key choices (which badges to aim for, where to host, which licence).

1. **Check the venue's current Call for Artifacts (CFA) first.** Badge offerings change per venue **per year** (one year a venue offers all three badge families, the next only *Artifacts Available*). From the current CFA confirm: which badges are offered this cycle, the **separate artifact deadline** (usually weeks after paper acceptance), the archival-hosting rule, the appendix template and length, and whether review is blind. If web search is available in this chat, find the CFA and give the link and access date. Otherwise ask the student to paste it, and mark every venue rule "to verify". Snapshots to start from (not ground truth) are in [references/badges-and-hosting.md](references/badges-and-hosting.md). Note the chosen badge target and artifact deadline in the plan.

2. **Get the badge terms right, including the era trap.** ACM v1.1 has three independent families: *Artifacts Available*; *Artifacts Evaluated* (Functional, then Reusable); *Results Validated* (Reproduced, Replicated). ACM **swapped** *Reproduced* and *Replicated* on 14 May 2020: today, Reproduced = a different team got the main results **using** the authors' artifacts; Replicated = **without** them. Before that date the meanings were the other way round, so check the era before interpreting a badge. Reproduction is **never** bit-exact; it must agree within a tolerance that does not change the paper's claims.

3. **Check the project files against the bars reviewers use.** Apply this checklist to the file list and README; report each item with the file it refers to:

   | Area | Check | If missing |
   |---|---|---|
   | Completeness 1 | Dependency spec: requirements.txt, environment.yml, setup.py, pyproject.toml or Dockerfile | ERROR |
   | Completeness 2 | Training code (file names like train, training, finetune, fit). If nothing is trained, the README should say so | WARN |
   | Completeness 3 | Evaluation code (eval, evaluate, test, benchmark, inference) | WARN |
   | Completeness 4 | Pre-trained models or checkpoints, **or** documented instructions to get them | INFO (fine if documented) |
   | Completeness 5 | README with a **results table** and the **exact command** for each result | ERROR if no README; WARN if the table or the command is missing |
   | Score | Count of the 5 items satisfied | report "n/5" |
   | Archival | A DOI or SWHID is referenced (for the final, a *version* DOI) | WARN if only a GitHub/GitLab/Bitbucket link; WARN if no identifier at all |
   | Archival | CITATION.cff or codemeta.json present | INFO (suggest adding) |
   | Anonymity (double-blind only) | No `.git` folder in the review copy | ERROR |
   | Anonymity | No author or contact emails | ERROR |
   | Anonymity | No personal or non-anonymized repository URLs | ERROR |
   | Anonymity | No author names in author or contact lines, headers, copyright lines, package metadata | WARN (confirm with the student) |
   | Hygiene | A LICENSE or COPYING file | WARN |
   | Hygiene | Total size under the upload cap (often 100 MB, e.g. a NeurIPS ZIP); very large files moved to an archive deposit | WARN |

   Verdict: **FAIL** if any ERROR, **PASS-WITH-WARNINGS** if only WARNs, otherwise **PASS**. This check covers files only. It cannot show that the build runs, that results reproduce, or that a DOI resolves; say so.

4. **Build the package the venue asks for, with the student** (they edit and own it):
   - **README**: overview; exact dependency install; the precise command to reproduce each result; a results table; hardware and run-time expectations; the licence.
   - **Artifact appendix**: for USENIX-family Phase 2, a PDF of at most 3 pages (their LaTeX template) covering hardware, software and configuration, the paper's **major claims**, and for each claim a reproduction procedure and a comparison method ("agrees if within X%"). For SIGMOD ARI, include experiment scripts **and** the scripts that generate the graphs ("similar behaviour", not exact numbers).
   - **Checklists** (NeurIPS Paper Checklist and code policy, ACL Responsible NLP checklist): fill them **accurately**. An honest "no" or "n/a" with a justification is safe; a missing or misleading filing gets desk-rejected. Never game boxes to "yes".

5. **Anonymize for double-blind review** (review phase only). Ship an anonymized **ZIP without the `.git` folder**, or mirror the repository through Anonymous GitHub (anonymous.4open.science), giving it every identifying term to scrub. Also cover PDF and appendix metadata, acknowledgements, funding numbers, and self-citation phrasing such as "our previous work [12]".

6. **Plan the archival deposit.** For *Artifacts Available* the permanent copy must be on an archival host; the USENIX family **rejects GitHub and personal sites**. Use a **Zenodo version DOI** for the final copy (a concept DOI is acceptable only during evaluation) and/or a **Software Heritage SWHID**; the two complement each other. Add CITATION.cff or codemeta.json so the archive shows correct citation details. De-anonymize and deposit the **final** version at camera-ready.

7. **Write the readiness checklist and packaging plan** (format below), ordered by severity, citing where each finding came from (the file check, the live CFA, the badge rules).

### Guardrails

- Re-check the venue's current artifact rules every time; never rely on memory or last year's call.
- Never claim a result reproduces, and never demand bit-exact reproduction.
- Check the badge era before interpreting *Reproduced* or *Replicated*.
- A GitHub link is not "archival" for the USENIX family; point to a Zenodo version DOI or SWHID.
- For double-blind review, scrub `.git`, names, emails, URLs and metadata before any upload.
- Accurate checklists, not gamed ones.
- Never deposit, submit, or fill in a form on the student's behalf. Prepare, check and explain; the student clicks.

### Other fields and school projects

The badge system is specific to computing venues (ACM, USENIX, SIGMOD, ETAPS, ML conferences). For other fields, use the venue's data-availability rules (e.g. a journal's data availability statement, FAIR data deposits: findable, accessible, interoperable, reusable). For a school or competition project without a formal track, the completeness, licence and archival steps still make the work easier to check and cite.

## Output

```markdown
# Artifact readiness: [project] for [venue, year]

**Verdict:** PASS / PASS-WITH-WARNINGS / FAIL   ML Code Completeness: n/5

## Findings (by severity)
| Severity | Check | Where | Finding | Fix |
|---|---|---|---|---|

## Packaging plan
1. Target badges: [offered this cycle, per CFA link + access date] -> aiming for ...
2. Hosting: review copy (anonymized ZIP / Anonymous GitHub) + final (Zenodo version DOI and/or SWHID)
3. Completeness gaps to close: ...
4. Appendix / checklist to fill: ...
5. Anonymization steps: ...
6. Licence: ...
7. Deadlines: artifact deadline [date, source] (separate from the paper deadline)

## Not checked here
- Whether the build runs, whether results reproduce, whether the DOI resolves.
```

Then give draft README, appendix or checklist text if asked, in fenced markdown blocks. If the app can create files, offer them as downloads as well.

## Limits of the phone version

The original read the artifact folder directly and ran scripts that linted it, explained badge terms and loaded venue profile files. Here the student shares the file list and key files, and Claude applies the same checks in the chat; it cannot open hidden folders or measure file sizes itself, so it asks. The shared cross-project memory folder and workspace file paths were dropped.
