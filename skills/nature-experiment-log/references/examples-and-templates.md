# Worked Examples and Templates

All example data is fictional and only shows the format. `***` marks values deliberately hidden in the original examples.

## Example 1: corrosion soak test

```markdown
---
exp_id: CL-M-260529-001
date: 2026-05-29
salt_system: chloride salt
salt_batch: CL-Q1-B001
salt_composition: "Q1 (*** mol%)"
exp_type: corrosion check
furnace: muffle furnace no. 1
crucible: AL-001
total_salt_mass_g: 50.0
temperature_profile: "RT -> 300 °C (2 h, drying) -> 500 °C (300 h) -> furnace cool"
atmosphere: Ar
material: 316L
material_category: austenitic stainless steel
sample_id: 316L-2026-001
sample_dimensions_mm: "20 x 10 x 2"
sample_surface: "SiC 1200 grit"
pre_mass_g: 3.4521
post_mass_g: 3.4489
mass_loss_g: 0.0032
corrosion_rate_um_year: ***
anomaly: false
anomaly_ref:
tags: [chloride salt, corrosion check, 316L, Q1]
---

# Aim
Check how candidate recipe Q1 corrodes 316L austenitic stainless steel at 500 °C, as the baseline run for screening four-component chloride salts.

# Method
1. Prepare 50.0 g of Q1 salt; mix in the glovebox.
2. Grind the 316L sample with SiC 1200 grit, clean ultrasonically in acetone, dry and weigh.
3. Dry at 300 °C for 2 h under Ar in the muffle furnace (removes absorbed water).
4. Heat to 500 °C and hold for 300 h.
5. Cool with the furnace to room temperature; remove the sample.
6. Clean ultrasonically in deionized water, dry and weigh.
7. Calculate mass loss and corrosion rate.

# Observations
- After cooling, the salt is a pale yellow transparent glass with no visible layering.
- The sample surface lost its metallic shine and is an even dark grey.
- No visible corrosion on the crucible wall.
- No unusual gas release or splashing seen.

# Results
- Sample mass loss: 0.0032 g (0.09%).
- No obvious local corrosion or pitting on the surface.
- Corrosion products to be confirmed by XRD and SEM-EDS.

# Anomalies
None.

# Next steps
- SEM-EDS cross-section to confirm corrosion layer structure and chromium depletion.
- XRD to confirm the phases of the corrosion products.
- Parallel runs with candidate recipes Q2 and Q3 for comparison.

---

# Raw material
Archived in: `raw/experiments/2026.05.29_Q1-corrosion-check_316L_CL-M-260529-001/`
- `images/IMG_5291.jpg`: sample surface before corrosion
- `images/IMG_5292.jpg`: sample surface after corrosion
- `images/IMG_5293.jpg`: inside of crucible after the salt cooled
```

## Example 2: electrochemical window test (CV)

```markdown
---
exp_id: OX-E-260615-001
date: 2026-06-15
salt_system: oxide system
salt_batch: OX-A1-B001
salt_composition: "*** (*** wt%)"
exp_type: electrochemistry
test_method: CV
working_electrode: Pt wire
counter_electrode: Pt mesh
reference_electrode: "Ag/Ag+ quasi-reference"
temperature: 500
atmosphere: Ar
potential_window_V: "-1.5 to +1.0"
scan_rate_mV_s: 50
evaluation_target: "electrochemical window and impurity redox peaks"
anomaly: false
anomaly_ref:
tags: [electrochemistry, CV, window test]
---

# Aim
Measure the electrochemical window of candidate recipe A1 at 500 °C to decide whether it suits later corrosion tests, and check for impurity redox peaks.

# Method
1. Prepare 30 g of A1 salt in the glovebox; transfer to an alumina crucible.
2. Dry at 300 °C for 2 h in the muffle furnace (removes absorbed water).
3. Move to the electrochemical test stand; heat to 500 °C under Ar.
4. Three-electrode cell: Pt wire working electrode, Pt mesh counter electrode, Ag/Ag+ quasi-reference.
5. CV scan from -1.5 V to +1.0 V at 50 mV/s.
6. Record 3 cycles; use cycle 3 as steady-state data.

# Observations
- The molten salt is a clear liquid with no visible suspended matter.
- Small peaks on the CV curve at -0.8 V and +0.6 V (suspected impurities).
- No visible corrosion on the electrode surface.

# Results
- Electrochemical window about 2.5 V (-1.5 to +1.0 V); suitable for corrosion tests.
- EIS needed to confirm system stability.
- Source of the impurity peaks to be confirmed by standard addition.

# Anomalies
None.

# Next steps
- Long-duration EIS stability test (100 h).
- Standard addition to identify the species behind the impurity peaks.
- Compare window width with candidate recipes A2 and A3.

---

# Raw material
Archived in: `raw/experiments/2026.06.15_A1-electrochemical-window_OX-E-260615-001/`
- `images/IMG_6151.jpg`: three-electrode set-up
- `images/IMG_6152.jpg`: CV curve screenshot
```

## Example 3: thermal stability test

```markdown
---
exp_id: HY-T-260601-001
date: 2026-06-01
salt_system: mixed salt system
salt_batch: HY-B1-B001
salt_composition: "*** (*** wt%)"
exp_type: thermal stability
furnace: tube furnace no. 1
crucible: AL-005
total_salt_mass_g: 40.0
temperature_profile: "RT -> 200 °C (4 h, dehydration) -> 500 °C (8 h) -> 700 °C (2 h) -> furnace cool"
atmosphere: "Ar (100 mL/min)"
condensate: "2.3 g colourless liquid collected"
absorption_solution: "0.1 M NaOH, 50 mL"
anomaly: false
anomaly_ref:
tags: [thermal stability, tube furnace, Ar atmosphere]
---

# Aim
Assess the thermal stability of candidate recipe B1 under protective Ar, and find the high-temperature mass loss and decomposition products.

# Method
1. Prepare 40.0 g of B1 salt in the glovebox; transfer to an alumina crucible.
2. Tube furnace under Ar (100 mL/min); dry at 200 °C for 4 h.
3. Heat to 500 °C for 8 h, then to 700 °C for 2 h.
4. Connect a condenser and a NaOH absorption bottle to the gas outlet.
5. Sample and record at each temperature stage; weigh after furnace cooling.

# Observations
- No visible change at 200 °C.
- At 500 °C about 2.3 g of colourless liquid collected in the condenser (possibly water of crystallization or a low-boiling component).
- At 700 °C the salt turned from white to pale yellow, with no obvious decomposition.
- Condensate pH about 6 (weakly acidic).

# Results
- Total mass loss: 11.5% of the original mass.
- Most loss between 200 and 500 °C (dehydration); only 1.2% between 500 and 700 °C.
- ICP-OES of the remaining salt shows no clear change in composition.
- Thermal stability acceptable.

# Anomalies
None.

# Next steps
- Compare with candidate recipes B2 and B3.
- Extend the 700 °C hold to 24 h to check long-term stability.
- Karl Fischer titration to measure remaining water.

---

# Raw material
`raw/experiments/2026.06.01_B1-thermal-stability_HY-T-260601-001/`
```

## Template: experiment index (Obsidian Dataview)

A dashboard note that lists every log automatically when opened in Obsidian with the Dataview plugin.

````markdown
# Experiment index

```dataview
TABLE date, salt_system, exp_type, material, anomaly
FROM "experiment-logs"
WHERE exp_id
SORT date DESC
```
````

Use: put this file in the `experiment-logs/` folder; make sure every log has YAML frontmatter (`exp_id`, `date`, `salt_system` or `system`, `exp_type`, ...). Adjust the query fields to the student's own fields. Common filters: `WHERE salt_system = "chloride salt"`, `WHERE anomaly = true`, `WHERE date >= date(2026-01-01)`.

## Template: anomaly log entry

Record every anomaly found during an experiment, for later quality control and troubleshooting.

```markdown
---
date: YYYY-MM-DD
related_exp: EXP-ID
anomaly_type: equipment fault / operator error / unexpected result / safety event
severity: low / medium / high
status: open / handled / needs re-check
---

## Description
[Objective description of what happened]

## Impact
[Assessment of the effect on the results]

## Action taken
[What was done]

## Notes
[Follow-up suggestions]
```

Use: check for anomalies after every experiment; append an entry when there is one; review open entries regularly.

## Template: equipment and reagent tracking

Tracks IDs, status and maintenance of lab equipment, crucibles and reagents.

```markdown
# Equipment and reagent tracking

## Equipment
| Code | Name | Model | Serial no. | Status | Last calibrated | Notes |
|------|------|-------|-----------|--------|-----------------|-------|
| M1 | Muffle furnace | - | - | OK | - | |
| T1 | Tube furnace | - | - | OK | - | |
| E1 | Electrochemical workstation | - | - | OK | - | |

## Crucibles
| ID | Material | Capacity | Times used | Status | Notes |
|----|----------|----------|:---:|--------|-------|
| AL-001 | Alumina | 50 mL | 0 | New | |
| AL-002 | Alumina | 100 mL | 0 | New | |

## Reagents
| Reagent | Purity | Batch | Stock | Date opened | Notes |
|---------|--------|-------|-------|-------------|-------|
| - | - | - | - | - | |
```

Use: cite the equipment code and crucible ID in every log; update calibration and stock regularly; mark faulty equipment "out of service".
