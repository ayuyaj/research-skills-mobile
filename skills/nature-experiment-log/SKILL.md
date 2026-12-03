---
name: nature-experiment-log
description: Turns raw lab material (photos of notebooks, instruments or samples, voice-note transcripts, typed notes) into a standardized, traceable experiment log in Markdown with YAML frontmatter, a structured experiment ID, and a list of missing details. Use when the student wants to record or tidy up an experiment, write a lab log from photos or notes, log an anomaly, or set up an index, anomaly log or equipment tracker for a notes app such as Obsidian.
license: MIT
---

# Experiment Log

Turns a day's scattered lab notes, photos and voice memos into one clean, standard experiment record that can be searched and compared later. It never guesses conditions or results: anything unclear is asked about or flagged.

## What to give me

- The raw material, in any mix: photos (lab notebook pages, balance readouts, instrument screens, samples before and after), a voice-note transcript, or typed notes. Several attachments at once is fine.
- Optionally: any naming rules the student already uses (project codes, sample IDs), and where they keep their notes (a notes app, Obsidian, a school document).

If no material is given, ask for it first. Then ask about missing details one at a time.

## How to work

Explain the reasoning behind each step so the student learns why labs keep records this way, and let the student make the key choices (codes, field names, where to save).

1. **Gather the material.** Read every attachment. For photos, read numbers, labels and handwriting carefully; for instrument screenshots, read axis labels and units.
2. **Extract structured information:** date, aim, sample(s), materials and amounts, equipment, conditions (temperature, time, atmosphere, concentrations), steps, observations, measurements, results, anomalies, next actions.
3. **Confirm, never guess.** For any missing or ambiguous field (a temperature the student can't remember, an unclear sample number, a blurry reading), ask the student. Never invent a temperature, duration, recipe, amount, device model or result. Anything still unconfirmed is written as `AUTHOR_INPUT_NEEDED` in the log and listed in the missing-field checklist.
4. **Separate observation from interpretation.** Observations are what was seen or measured; results are what was concluded. Mark guesses as such ("possibly water of crystallization").
5. **Assign IDs** using the rules below; confirm the system code and equipment code with the student the first time.
6. **Calculate derived values** where the raw numbers are present (e.g. mass loss = mass before − mass after; percentage change). If a code or analysis tool is available, use it; otherwise show the working. Never fill a derived value whose inputs are missing.
7. **Write the log** in the format under Output.
8. **Index the raw material.** List each photo, audio file or note with a one-line description of what it shows, and the suggested archive folder name.
9. **Anomalies.** If anything went wrong (equipment fault, operator error, unexpected result, safety event, deviation from the planned method), set `anomaly: true` and also write an entry in the anomaly-log format.
10. **Say where to save it.** Suggest the folder path from the layout below. Do not pick a location on the student's behalf; if they gave none, just give save-ready Markdown.

### Experiment ID

```
{system code}-{equipment code}-YYMMDD-{sequence}
   │              │             │       └─ run number that day (from 001)
   │              │             └─ date
   │              └─ equipment code (table below)
   └─ system code: student-defined, e.g. CL, NO, OX, HY, or a project code
```

Example: `CL-M-260529-001`.

### Sample batch ID

```
{system code}-{candidate/recipe number}-B{batch number}
```

Example: `CL-Q1-B001`. Keep `sample_batch` the same when one batch of samples is used across several experiments, so all runs on it can be found together.

### Equipment codes (defaults; extend for the student's lab)

| Code | Equipment | Typical use |
|------|-----------|-------------|
| M | Muffle furnace (box furnace) | Heat treatment, soaking/corrosion tests |
| T | Tube furnace | Controlled gas atmosphere, drying, thermal stability |
| E | Electrochemical workstation | CV, SWV, EIS (electrochemical tests) |
| G | Glovebox | Mixing, weighing, sampling in inert gas |
| F | Controlled-atmosphere furnace | Precise atmosphere control |
| B | General | Drying, cleaning, sample preparation |

A school lab might add codes such as H (hotplate) or S (spectrometer); agree them with the student and keep them consistent.

### Folder layout (for a notes app or Obsidian vault)

```
raw/experiments/                         <- raw layer (archive)
  YYYY.MM.DD_description_EXPID/
    notes.md
    images/
    audio/
experiment-logs/                         <- standard layer (logs)
  experiment-index.md
  anomaly-log.md
  {system A}/
    {experiment type 1}/
      {exp_id}.md
  {system B}/
  shared/
    equipment-and-reagents.md
```

Customize freely: system codes, experiment-type subfolders, YAML fields and equipment codes are suggestions.

## Output

1. **The experiment log**, in one fenced `markdown` block the student can copy:

```markdown
---
exp_id: CL-M-260529-001
date: 2026-05-29
system: chloride salt
sample_batch: CL-Q1-B001
exp_type: corrosion test
equipment: muffle furnace no. 1
crucible: AL-001
temperature_profile: "RT -> 300 °C (2 h, drying) -> 500 °C (300 h) -> furnace cool"
atmosphere: Ar
material: 316L
sample_id: 316L-2026-001
pre_mass_g: 3.4521
post_mass_g: 3.4489
mass_loss_g: 0.0032
anomaly: false
anomaly_ref:
tags: [chloride salt, corrosion, 316L]
---

# Aim
# Method (numbered steps)
# Observations
# Results
# Anomalies
# Next steps

---

# Raw material
Archived in: `raw/experiments/2026.05.29_Q1-corrosion_316L_CL-M-260529-001/`
- `images/IMG_5291.jpg`: sample surface before
```

   Adapt the YAML fields to the experiment type (see the worked examples).

2. **Missing-field checklist**: every `AUTHOR_INPUT_NEEDED` item, as a short list of questions.
3. **Suggested next actions** drawn from the student's own notes (not invented experiments).
4. **Anomaly entry** (only if needed) and **suggested save path**.

If the app can create files, offer the log as a downloadable .md file too.

Worked examples (corrosion soak, electrochemical window test, thermal stability) and the templates for the experiment index, anomaly log and equipment and reagent tracker are in [references/examples-and-templates.md](references/examples-and-templates.md). Load the matching example when the experiment type fits, and a template when the student sets up that file or logs an anomaly.

## Limits of the phone version

The original could read local folders, write logs and archive attachments straight into a folder or Obsidian vault, and pull messages from a Feishu (Lark) group chat through a command-line tool. Here Claude returns save-ready Markdown and a suggested path; the student saves it themselves (Obsidian's Android app works with these files and its Dataview plugin). The Feishu integration was dropped.
