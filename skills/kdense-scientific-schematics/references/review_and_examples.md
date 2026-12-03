# Review loop, rubric and worked examples

## The draft-review loop

```text
Source-backed specification -> Draft 1 -> Render -> Review
                                                      |
                 +------------------------------------+-------------------------+
                 |                                    |                         |
   Score >= threshold and ACCEPTABLE      Below threshold or          No rendered view
                 |                        NEEDS_IMPROVEMENT                     |
            Keep draft                 Draft 2 if not yet made        Keep draft, mark
                                       (2 drafts maximum)             "not verified"
All paths -> review record -> the student's own scientific and visual check
```

- Draft 2 starts from the same specification plus every issue from review 1, and must keep everything review 1 listed as a strength.
- After draft 2 stop, even below threshold, and keep the better-scoring draft (not automatically the latest). Say clearly that the threshold was not reached and what still needs a human fix.
- If the student's screenshot is missing or unreadable, do not invent a score. Record "not verified" with the reason, and list what the student should look for.

## Rubric (score each 0, 1 or 2)

| Criterion | 2 | 1 | 0 |
|---|---|---|---|
| Scientific accuracy | Every component, count, direction and relation matches the source; standard notation | Minor notation or labelling slip that does not change meaning | Wrong, missing or invented component, count or relationship |
| Clarity and readability | Message clear at a glance; clear hierarchy; nothing ambiguous | Readable with effort; some ambiguity | Confusing or misleading |
| Label quality | All important elements labelled, spelled right, readable at final size, consistent | A few small, inconsistent or unclear labels | Missing, misspelled or unreadable key labels |
| Layout and composition | Logical flow, balanced spacing, no overlaps, arrows meet targets | Some crowding or an awkward route | Overlaps, clipped text or arrows to the wrong place |
| Professional appearance | Clean lines, accessible colours, good contrast, no clutter | Minor polish issues | Cluttered, low contrast or colour-only encoding |

Any 0 on scientific accuracy means NEEDS_IMPROVEMENT whatever the total, because the figure would mislead.

Thresholds: journal 8.5; conference, thesis, grant 8.0; preprint, report, default 7.5; poster 7.0; presentation 6.5. Example: a poster draft scoring 7.5 stops after one draft; a journal draft scoring 7.5 gets a second draft.

## Review record

```markdown
## Diagram review — draft N of at most 2
Request: (one line) | Document type: poster (threshold 7.0)
Reviewed from: rendered screenshot / Colab output / code only (layout not verified)
SCORE: 7.5/10 (accuracy 2, clarity 2, labels 1, layout 1, appearance 1.5)
STRENGTHS:
- ...
ISSUES:
- ...
VERDICT: ACCEPTABLE / NEEDS_IMPROVEMENT / NOT VERIFIED
Decision: stop / make draft 2 / stop at cap (best draft: N)
```

Keep the specification and every review record with the figure so the score can be checked later.

## Writing a good specification (the "prompt")

Good: "CONSORT flowchart from screening (n=500) through randomization to final analysis, vertical flow." Too vague: "make a flowchart", "neural network", "pathway diagram".

Include:

1. **Type**: flowchart, architecture, pathway, circuit, block diagram.
2. **Components** with exact labels and counts: "input layer (784 nodes), hidden layer (128), output (10)"; "1 kΩ resistor, 10 µF capacitor, 5 V source".
3. **Connections** with meaning: "arrow from RAF to MEK labelled phosphorylation", not "show the cascade".
4. **Layout**: "vertical, top to bottom", "encoder on the left, decoder on the right", "circular, clockwise".
5. **Labels**: "label all arrows activation or inhibition", "include layer dimensions in each box".
6. **Style**: minimalist block diagram; colour by function (e.g. blue input, green processing, orange output) with a second cue; grayscale-compatible.

## Worked examples

All counts and components below are illustrative; replace them with the student's source and reconcile every number.

### 1. CONSORT participant flow (Mermaid draft)

Specification: 500 assessed; 150 excluded (under 18: 80, declined: 50, other: 20); 350 randomized; 175 per arm, all received the allocated intervention; none discontinued; lost to follow-up for the primary outcome 15 (treatment) and 10 (control), reason "outcome visit not attended"; analysed for the primary outcome 160 and 165 (excluded from this analysis because the primary outcome is missing: 15 and 10). Do not imply that missing follow-up always excludes participants from an intention-to-treat analysis.

```mermaid
flowchart TD
  A["Assessed for eligibility (n=500)"] --> R["Randomized (n=350)"]
  A --> X["Excluded (n=150)<br/>Under 18 (n=80)<br/>Declined (n=50)<br/>Other (n=20)"]
  R --> T["Allocated to treatment (n=175)<br/>Received allocated intervention (n=175)"]
  R --> C["Allocated to control (n=175)<br/>Received allocated intervention (n=175)"]
  T --> TF["Lost to follow-up, primary outcome (n=15)<br/>Outcome visit not attended<br/>Discontinued intervention (n=0)"]
  C --> CF["Lost to follow-up, primary outcome (n=10)<br/>Outcome visit not attended<br/>Discontinued intervention (n=0)"]
  TF --> TA["Analysed for primary outcome (n=160)<br/>Missing primary outcome (n=15)"]
  CF --> CA["Analysed for primary outcome (n=165)<br/>Missing primary outcome (n=10)"]
  classDef step fill:#56B4E9,stroke:#000,color:#000;
  classDef out fill:#E69F00,stroke:#000,color:#000;
  classDef final fill:#009E73,stroke:#000,color:#000;
  class A,R,T,C step;
  class X,TF,CF out;
  class TA,CA final;
```

Check: 150 + 350 = 500; 175 + 175 = 350; 175 - 15 = 160; 175 - 10 = 165. Shapes of the stages (rectangles) and the CONSORT stage names (Enrollment, Allocation, Follow-up, Analysis) can be added as side labels; colour is a second cue, not the only one. A Matplotlib version at journal-column size is in diagram_formats.md.

### 2. Transformer encoder-decoder (Mermaid draft)

```mermaid
flowchart LR
  subgraph ENC["Encoder (repeated N times)"]
    direction TB
    E1["Input embedding"] --> E2["+ Positional encoding"] --> E3["Multi-head self-attention"] --> E4["Add & norm"] --> E5["Feed-forward"] --> E6["Add & norm"]
  end
  subgraph DEC["Decoder (repeated N times)"]
    direction TB
    D1["Output embedding (shifted right)"] --> D2["+ Positional encoding"] --> D3["Masked multi-head self-attention"] --> D4["Add & norm"] --> D5["Cross-attention"] --> D6["Add & norm"] --> D7["Feed-forward"] --> D8["Add & norm"]
  end
  E6 -.->|"keys and values"| D5
  D8 --> L["Linear"] --> S["Softmax → output probabilities"]
  classDef enc fill:#56B4E9,stroke:#000,color:#000;
  classDef dec fill:#E69F00,stroke:#000,color:#000;
  class E1,E2,E3,E4,E5,E6 enc;
  class D1,D2,D3,D4,D5,D6,D7,D8 dec;
```

The dashed arrow marks the encoder-to-decoder cross-attention (dashed line plus label, not colour alone). Residual connections are implied by "Add & norm"; draw them explicitly if the figure is about residual paths.

### 3. Simplified MAPK pathway (Mermaid draft)

Follows the mechanism distinction in Reactome's RAF/MAP kinase cascade entry; it is a simplified teaching diagram, not a complete or curated pathway.

```mermaid
flowchart TD
  subgraph MEM["Cell membrane"]
    EGFR["Activated EGFR"]
  end
  EGFR --> GS["GRB2/SOS"]
  GS -->|"nucleotide exchange"| RAS["RAS-GTP"]
  RAS -->|"activation"| RAF["RAF kinase"]
  RAF -->|"phosphorylation"| MEK["MEK kinase"]
  MEK -->|"phosphorylation"| ERK["ERK kinase"]
  ERK --> NUC["Nucleus: gene transcription<br/>(simplified: transcription factors omitted)"]
  classDef protein fill:#56B4E9,stroke:#000,color:#000;
  classDef kinase fill:#009E73,stroke:#000,color:#000;
  class EGFR,GS,RAS protein;
  class RAF,MEK,ERK kinase;
```

Do not label the RAS nucleotide-exchange step as phosphorylation.

### 4. IoT system architecture (Mermaid draft)

```mermaid
flowchart BT
  subgraph S["Sensors"]
    T1["Temperature"]
    T2["Humidity"]
    T3["Motion"]
  end
  T1 -->|I2C| MCU["Microcontroller (ESP32)"]
  T2 -->|I2C| MCU
  T3 -->|"[protocol to confirm]"| MCU
  MCU -->|UART| WIFI["WiFi module"]
  MCU --> DISP["Display"]
  WIFI -->|WiFi| CLOUD["Cloud server"]
  CLOUD -->|HTTPS| APP["Mobile app"]
```

The specification named the protocols I2C, UART, WiFi and HTTPS but not which link uses which; the mapping shown must be confirmed against the real design, and the motion-sensor link is left marked rather than guessed.

## Reviewing a diagram the student made elsewhere

Apply the same rubric to the screenshot. Also check: every label spelled correctly (image generators often misspell text); no "Figure 1" text inside the image; counts reconcile; arrows connect the right elements; colour is not the only cue; text legible at final size. If the image came from an AI image generator, check the target venue's current policy on AI-generated artwork and disclose it as required, and remember that it is a raster image with no vector version.
