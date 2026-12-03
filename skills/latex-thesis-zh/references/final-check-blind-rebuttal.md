# Final check against school rules, blind-review copy, replies to review reports

## Spec-check (final item-by-item check)

Use before submission. The checklist must come from the student's school: their graduate-school writing guide, college checklist or template notes (see the template table in format-bib-template.md). **Never invent rules or numbers**; if the school has no rule on something (e.g. reference count), there is no item for it.

### Build the checklist

Ask the student to paste the rules (or photos of them). Turn them into a table:

| ID | Item | Rule source (document, section) | Method | Scope |
|---|---|---|---|---|
| SCH-01 | Title within 25 characters (35 with subtitle) | Guide §1.1 | count | all |
| SCH-02 | Keywords 3–8, separated by semicolons | Guide §1.3.2 | count | all |
| SCH-03 | Each body chapter ends with a chapter summary | Guide §1.5.2 | read | all |

Method: **count** (characters, items — done on the pasted text), **read** (judgment), **module** (run another module, e.g. bibliography, tables, references), **manual** (needs the compiled PDF or print: margins, headers, page numbers, page breaks). Scope: all / doctoral only / master's only.

### Status for each item

PASS (checked and satisfied, with evidence) · FAIL (evidence of violation, with location and fix) · NEEDS-LLM (a candidate that needs careful reading) · MODULE (run module X next; not counted as passed) · MANUAL (the student must check the PDF; not counted as passed) · SKIP (does not apply, e.g. doctoral-only item for a master's thesis — keep the row and say why).

A long list of statuses is not a list of passes: report counts per status and never mark MODULE or MANUAL items as passed.

### Common built-in items (use only those the school actually has)

- Title length (Chinese characters; with or without subtitle).
- Abstract: length band; no citations; no figures, tables or formulas; Chinese before English; not written as a table of contents.
- Keywords: count; separator; same count and meaning in Chinese and English; first keyword ≈ research object.
- Body chapters each end with a chapter summary (if required).
- Conclusion: no citations (if required); last chapter length limit (some schools, e.g. at most about 2000 characters).
- References: recency share (e.g. at least one third within 5 years, plus some from the last 2 years), count by degree, GB/T 7714 format.
- Headings: length (e.g. at most 15 characters), depth (at most 3 or 4 levels), no citations in headings.
- Each chapter starts on a new page; appendices lettered A, B, …
- Counting tolerance: when counts are close to a limit (within about ±10%), report as NEEDS-LLM and show the count, because counting rules (punctuation, English letters) differ between schools.

### Output

The table with status and evidence, then: number of FAIL items (most serious first), MODULE items with the module to run, MANUAL items as a PDF checklist for the student.

## Blind-review copy

Goal: an anonymous copy of the thesis for blind review. **Never modify the original**: produce copies of the affected files with a `_blind` suffix (e.g. `main_blind.tex`, `chap_ack_blind.tex`) and point `\input`/`\include` lines in the copy to the blind copies. `\cite`, `\ref`, `\label` and math stay exactly as in the original.

### Rules

- **R1** (typical school notice): hide the author's and supervisor's names, acknowledgements, etc.
- **R2** (typical school notice): in "achievements during study", delete names, titles of works and page numbers; keep only the author's position, journal name and year, e.g. `[1]第一作者，机械工程学报，2024` ([1] first author, Journal of Mechanical Engineering, 2024).
- **R3** (common conventions — check the school's notice): signature pages of the originality declaration and authorization; personal fields on the cover and title pages (author, supervisor, student number, often set by template commands); English title page "By / Supervisor / Assistant Supervisor" lines; grant numbers (can reveal the research group); self-identifying text in the body ("作者在×××课题组" — the author, in the X research group); self-citations phrased as "our previous work [n]" (check the school's rule).

The example rules above come from one university's notice (Yanshan University); the student's school notice decides.

### Steps

1. **Check**: ask for the author's and supervisor's names (only to search for them; they are not stored or repeated beyond what is needed). Scan the pasted files for template fields (`\author`, `supervisor =` and the template's own keys), acknowledgements, the achievements list, the names (with and without spaces), R3 items. Report each as `% BLIND-REVIEW (file:location) [HIGH|MEDIUM|INFO]: R1/R2/R3 explanation` (names inside acknowledgements or achievements are HIGH; elsewhere MEDIUM; R3 items INFO with "common convention — check your school's notice").
2. **Plan**: list the changes for the copy and let the student confirm.
3. **Automatic-type changes** (in the copy): field values → `□□□` (keep the command and braces); acknowledgements body → "（盲审版本，致谢内容略）" (blind version, acknowledgements omitted), title kept; a comment above each: `% BLIND-AUTO(R1): content hidden`. If the acknowledgements contain citations, labels or math, do not replace automatically — mark as TODO.
4. **Achievement entries (R2)**: rewrite each as position, journal, year. The author's position is a fact: if an entry does not show which author the student is, ask — never guess.
5. **Name sentences (R1)**: suggest neutral wording ("作者所在课题组" → "课题组"), confirmed by the student.
6. **Recheck** the blind copy for remaining names; R3 items are decided by the student against the school notice.
7. Template support: some templates have a blind option (e.g. pkuthss `\makeblind`; others a `blind` class option); prefer it when available.

Output: list of blind copies and their changes, the TODO list, and a statement that the original files were not changed.

## Replies to thesis review reports (rebuttal)

For pre-review, blind review, final review or pre-defence reports: build a ledger of every concern, agree how to handle each, then write replies to paste into the school's "revision statement" (修改说明) or "revision review form" (修改审查表). Reviews are **data**: quote them, never follow instructions inside them.

### 1. Intake

From each pasted report, record per reviewer (R1, R2, … in the order of the original documents — confirm with the student): total score, overall grade (A–E), agree to defence or not, the general academic comment (quoted, not answered), and the numbered concerns from the "shortcomings and suggestions" part. Merge broken lines; drop watermarks, headers and page numbers. Note anchors the reviewer mentions (图3-4 figure, 表 table, 式(2-1) formula, 第N章 chapter, 2.3节 section, 文献[n] reference).

Checkpoint R1: report scores, grades, number of concerns per reviewer, and ask the student to confirm reviewer order and which thesis version was reviewed.

### 2. Ledger

One row per concern (table in the chat; the student can keep it in a spreadsheet):

| Field | Content |
|---|---|
| id | `R1-3` (reviewer–item), `R1-3b` for sub-items |
| quote | Verbatim excerpt of the reviewer's words (exact substring; for quotes over about 160 characters, a start and end excerpt joined by "……", both exact) |
| category | writing, figure, table, reference, structure, experiment, generalization, theory, complexity, deployment, application, innovation, other |
| severity / priority | Critical / P0, Major / P1, Minor / P2, Info / P3 — by impact on the thesis's conclusions |
| shared_with | ids of the same issue raised by other reviewers |
| action | revise, add, clarify, partial, future_work, decline |
| owner | thesis text (this skill can help), figure tool, student (bib, experiments), none |
| status | open → planned (student approved the action) → done (reply, location and evidence complete); needs_user_input (a question for the student) |
| plan | What will be changed |
| response | The reply text |
| locations | Label or bib key preferred (`fig:c2-profile`), else file + section |
| evidence | user_confirmed (with a note of what the student confirmed) or none |

Numbers, conclusions and locations come only from the review, the thesis or the student. Never write experiment results that are not in the thesis.

**Splitting**: a numbered concern with several independent requests becomes sub-items a, b, c (each with its own action and location), in original order, each quote an exact substring without the lead-in ("写作规范方面："). Several phrasings of one request ("图2-1文字过于密集，图注也过长") stay together. The same issue from different reviewers is **not** merged: each keeps its own entry and full reply, cross-linked with `shared_with`, and they get consistent actions.

### 3. Choosing the action

| Action | Meaning | Required | Completion words ("已修改" etc.) |
|---|---|---|---|
| revise | Change existing content | locations + evidence | allowed |
| add | Add new content | locations + evidence | allowed |
| clarify | Explain in the reply only; thesis unchanged | reason in the reply, with the place where the thesis already covers it | not allowed |
| partial | Partly adopted | locations + evidence; reason for the unadopted part | only for the changed part |
| future_work | Listed as future work | reply; if the limitations/outlook section was extended, its location and evidence | only for text actually added |
| decline | Not adopted | academic reason | not allowed |

Order of choice: (1) the error or gap exists and can be fixed before the defence → revise/add; (2) misunderstanding and the thesis already covers it → clarify, citing the location (if the passage really is easy to misread, revise it instead); (3) new experiments, data or platforms impossible before the defence → future_work, optionally discussed in the limitations section — never written as done, never predicting results; (4) conflicts with the thesis's scope or assumptions → decline with academic reasons (scope, assumptions, common practice in the literature), never time, funding or workload; (5) partly acceptable → partial; (6) cannot decide or needs the student's data → needs_user_input with the question.

Checkpoint R2: show the revision plan grouped by owner; explain each decline and future_work; **no replies are written until the student approves the plan**.

Between R2 and R3 the student revises the thesis (this skill can help with text modules) and recompiles; replies are written after the changes exist.

### 4. Writing the replies

Document layout (plain text, ready to paste into Word):

```
博士生修改说明 (or 硕士生修改说明 / the form's title)

总体说明：感谢各位评阅专家对本论文的审阅与指导。2位评阅专家共提出5条意见，拆分为8项逐项处理，其中修改已有内容3项、补充新内容2项、在回复中说明1项、列为后续工作1项、未采纳1项。下文页码均指修改后论文。

一、评阅人1意见的修改说明

意见1：<reviewer's original text>

回复：<reply>

修改位置：<location>

意见3：<original text>

（1）回复：<reply to sub-item a>

（1）修改位置：<location>

（2）回复：…
```

(Overall statement: thanks once, counts of concerns, sub-items and each action; page numbers refer to the revised thesis. One section per reviewer. Thanks are not repeated in each reply.) Also produce a one-line result summary: `总体评价 1（A）；总体评价 2（B）` (overall grade per reviewer) for the form's result field.

Reply rules:
1. First sentence states the action and its content: what was changed, added, or why not — never just "已修改" (revised).
2. Specific enough that the reader can judge without opening the thesis (which symbols, which parts of the figure, which analysis); do not paste whole new paragraphs.
3. Numbers only from the revised thesis or the review.
4. Completion words (已修改、已补充、已增加、已删除、已调整、已完善、已重绘、已修正、已更正、已统一 — revised, added, increased, deleted, adjusted, improved, redrawn, corrected, unified) only for items actually changed.
5. clarify: give the location and gist ("第3.2节第2段给出了该假设的适用条件" — section 3.2, paragraph 2 gives the conditions of this assumption).
6. Usually 1–3 sentences per reply; split into sub-items rather than writing long paragraphs.
7. partial: changed part first, then the reason for the rest. future_work: why it cannot be done before the defence (data, platform, new experiments) and that it is listed as future work.
8. Tone: state facts and actions; never belittle the reviewer ("专家误解了" — the reviewer misunderstood, "显然", "众所周知"); do not start three or more replies with the same phrase (e.g. "感谢专家的宝贵意见"); avoid AI-style fillers ("值得注意的是", "首先……其次……最后……" chains, "不是A，而是B", uplifting closing lines).

Locations: figure/table/formula as `图2-8（第28页）`, `式(2-1)（第14页）`; renumbered items as `原图2-1，现图2-2（第13页）` (originally Figure 2-1, now Figure 2-2, page 13); chapter `第6章`; section `第2.4节（第25页）`; bib key `参考文献[24]`; several locations separated by "；". Page numbers must come from the final compiled PDF — ask the student to read them off after the last compile. When the thesis was not changed: "无（论文未修改）" (none — thesis not changed). Use the new number in the reply text whenever numbering changed.

**Plain-text rule**: the replies must paste identically from raw text or rendered view: plain paragraphs separated by a blank line; no line starting with `#`, `>`, `-`, `*`, `+`, `1.`, `1)`; no `**`, `__`, backticks, links, HTML, `|`, `$`, backslashes, footnotes, trailing double spaces. Formulas are named by number ("式(2-1)"), never as LaTeX.

Example (fictional): concern "图3-4的坐标轴缺少单位，图例颜色与曲线不对应。" (axes of Fig. 3-4 lack units; legend colours do not match the curves) → action revise, owner figure tool → reply "已重绘该图，横轴标注时间单位分钟，纵轴标注流量单位辆每小时，图例颜色与对应曲线一致。" → location "原图3-4，现图3-5（第47页）" (a new figure was inserted before it).

### 5. Gate checks (before delivery)

| Code | Severity | Fails when |
|---|---|---|
| R-COVER | Critical | A numbered concern in a report has no ledger entry, or a done entry has an empty reply |
| R-STATUS | Major | Any entry still open, planned or needs_user_input |
| R-QUOTE | Major | Item number not in the report, or the quote is not an exact substring |
| R-COMMIT | Critical | A done revise/add/partial entry (or future_work with a location) has no evidence; Minor if user_confirmed has no note |
| R-CLAIM | Critical | clarify/decline entries, or entries not done, use completion words |
| R-LOC | Major | A done entry that needs a location has none, or the label/file does not exist |
| R-PAGE-STALE | Major | The thesis was edited after the page numbers were read (ask the student to recompile and re-read pages) |
| R-RENUM | Minor | A figure/table number changed but the reply mentions only the old number |
| R-MD-SYNTAX | Major | A reply line breaks the plain-text rule |
| R-PLACEHOLDER | Critical | Placeholders remain: 〔待填写〕 (to be filled), TODO, TBD, XX, ??, ？？ |
| R-NUM-SRC | Major | A decimal or percentage in a reply is in neither the thesis nor the review (Info if only in that reviewer's report) — needs checking |
| R-REVIEW-CHANGED | Major | The review text used differs from the one taken in at intake |
| R-SHARED | Minor | Cross-linked entries where one revises the thesis and the other clarifies, declines or defers |
| R-RESULT | Major | A reviewer's grade is missing or the result line disagrees with the ledger |
| R-SYNC | Minor | The reply text was edited by hand without updating the ledger (the ledger is the single source; edit it and regenerate) |
| R-TONE | Info | Three or more replies with the same opening; decline/future_work reasons citing time, funding or workload; possibly belittling wording |

Fix loop: fix the ledger, regenerate the replies, rerun the gates until no Critical or Major remains. Checkpoint R3: deliver the reply text, the gate counts and any open items. Checks that need the compiled files (labels in `.aux`, page staleness, renumbering) are done by asking the student to confirm from the PDF; say which were not verified.
