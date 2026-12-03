# Mermaid reference

## Diagram types

| Type | First line | Use cases |
| ---- | ---------- | --------- |
| Flowchart | `flowchart TD` (or `LR`) | Processes, decisions, steps |
| Sequence diagram | `sequenceDiagram` | Interactions, messages, requests |
| Class diagram | `classDiagram` | Class structure, inheritance, associations |
| State diagram | `stateDiagram-v2` | States and transitions |
| ER diagram | `erDiagram` | Database design, entity relationships |
| Gantt chart | `gantt` | Project planning, timelines with durations |
| Pie chart | `pie` | Proportions, distributions |
| Mindmap | `mindmap` | Hierarchies, knowledge maps |
| Timeline | `timeline` | Historical events, milestones |
| Git graph | `gitGraph` | Branches, merges, versions |
| Quadrant chart | `quadrantChart` | Four-quadrant analysis |
| Requirement diagram | `requirementDiagram` | Requirements traceability |
| C4 diagram | `C4Context` | System architecture (C4 model) |
| Sankey diagram | `sankey-beta` | Flows and conversions between amounts |
| XY chart | `xychart-beta` | Line charts, bar charts |
| Block diagram | `block-beta` | System components, modules |
| Packet diagram | `packet-beta` | Network protocols, data structures |
| Kanban | `kanban` | Task boards, workflows |
| Architecture diagram | `architecture-beta` | System architecture with groups and services |
| Radar chart | `radar-beta` | Multi-dimensional comparison |
| Treemap | `treemap-beta` | Hierarchical data sized by value |
| User journey | `journey` | User experience flows |
| ZenUML | `zenuml` | Sequence diagrams in code style |

Newer types (marked `-beta`, plus radar, treemap, kanban, packet, architecture) may not render in older Mermaid versions or in every app; say so when using them and offer a flowchart fallback.

Configuration options: theming (custom colours and styles), directives (diagram-level settings at the top), layout direction and spacing, global configuration, and math (below).

## Syntax checklist (apply to every diagram)

1. The first non-comment line declares a valid diagram type, spelled exactly as in the table.
2. Comments use `%%` at the start of the line.
3. Node IDs contain no spaces or special characters; each ID is used for one node only.
4. Labels containing `( ) [ ] { } : ; # " , | < >` or non-ASCII symbols are wrapped in double quotes, e.g. `step1["Heat (60 °C)"]`. Inside a quoted label use `#quot;` for a double quote.
5. Flowcharts: a node ID of lowercase `end` breaks parsing; use `finish` or `End`. Avoid IDs starting with `o` or `x` right after `--` (they become circle or cross arrow heads); add a space.
6. Edge labels use `-->|label|` or `-- label -->`; labels with special characters are quoted: `-->|"x > 0"|`.
7. Every `subgraph` has a matching `end`; in sequence diagrams every `loop`, `alt`, `opt`, `par`, `rect` and `critical` has a matching `end`, and `else` appears only inside `alt`.
8. Sequence diagram arrows use valid forms (`->>`, `-->>`, `-)`, `-x`, `->`); `activate`/`deactivate` are balanced.
9. Line breaks in labels use `<br/>`, never `\n`.
10. Styling: `classDef name fill:#hex,stroke:#hex,stroke-width:2px;` then `class nodeA,nodeB name;` or `nodeA:::name`; `linkStyle` indexes count edges from 0 in the order written.
11. Gantt: `dateFormat` is set, every task has a date or `after` reference, and task IDs referenced by `after` exist.
12. Pie: values are positive numbers and labels are in double quotes.
13. ER: relationships use valid cardinality markers (`||--o{`, `}|..|{` etc.) and a label after a colon.
14. Math labels: `$$...$$` only inside double-quoted labels, in flowcharts or sequence diagrams.
15. Indentation is consistent (mindmaps depend on indentation for structure).
16. No unused node definitions, and no arrow points at a misspelled ID (a typo silently creates a new node).

## Academic style guide (CVPR / ICLR / NeurIPS conference figures)

### Visual standards
- Clean white background; no decorative patterns or gradients.
- Sans-serif fonts (Arial, Helvetica) or Computer Modern; at least 14 pt.
- Subtle palette: 3–5 coordinated colours, not a rainbow.
- Print-friendly: must stay readable in greyscale (many reviewers print papers).
- Thin (2–3 px) solid borders.

### Layout standards
- Left-to-right flow (`flowchart LR`) is standard for pipelines.
- Group related modules with subtle background boxes (subgraphs).
- Similar components have similar sizes.
- Balanced whitespace: not cramped, not sparse.

### Arrow standards (most important)
- Thick strokes, 4–6 px (thin arrows vanish in print), e.g. `linkStyle default stroke:#333333,stroke-width:4px;`.
- Large, clear arrowheads.
- Dark colours: black or dark grey (#333333); avoid coloured arrows.
- Label every arrow with what flows through it.
- Avoid crossings; reorganize the layout instead.
- Check that every arrow points to the correct target.

### Palette
- Inputs: green (#10B981 / #34D399)
- Encoders: blue (#2563EB / #3B82F6)
- Fusion: purple (#7C3AED / #8B5CF6)
- Outputs: orange (#EA580C / #F97316)
- Arrows: black or dark grey (#333333 / #1F2937)
- Background: white (#FFFFFF)

### Avoid
Rainbow colour schemes, hairline arrows, heavy shadows or glow, 3D effects, excessive icons, text too small to read in print.

## Architecture diagram layout tips (`architecture-beta`)

Think of the diagram as an invisible grid. Use `junction` nodes as anchor points to control where each component sits, especially when a direct edge places things unexpectedly.

Instead of connecting services directly:

```
lb:R --> L:scim
lb:R --> L:webapi
```

route through junctions:

```
junction j_lb_r
lb:R -- L:j_lb_r
junction j_scim_l
j_lb_r:T -- B:j_scim_l
j_scim_l:R --> L:scim
junction j_webapi_l
j_lb_r:B -- T:j_webapi_l
j_webapi_l:R --> L:webapi
```

Junctions can be placed on all four sides of components to anchor them on the grid.

For a component with no real connection (for example a monitoring agent), anchor it with a junction and the `{group}` modifier, so it is positioned without implying a false relationship:

```
junction j_acd_t
j_algolia_proc_b{group}:B -- T:j_acd_t
j_acd_t:B -- T:acd
```

## Math in diagrams (KaTeX)

Mermaid (v10.9.0 and later) renders math with KaTeX. When the content involves formulas, Greek letters, subscripts or superscripts, fractions, matrices or operators, use KaTeX instead of plain-text approximations.

Supported in: flowcharts (node and edge labels) and sequence diagrams (participant aliases, messages, notes).

Rules:
1. Wrap math in `$$` inside quoted strings: `A["$$x^2$$"] -->|"$$\sqrt{x+3}$$"| B("$$\frac{1}{2}$$")`
2. Node labels with math must be quoted: `["$$...$$"]` or `("$$...$$")`.
3. Mix text and math by putting `$$` only around the math: `layer1["Linear Layer $$W_1 x + b_1$$"]`
4. Use `\text{}` for words inside a math block: `node["$$\text{Attention}(Q, K, V)$$"]`

| Concept | KaTeX | Shows as |
| ------- | ----- | -------- |
| Subscript | `$$W_Q$$` | W with subscript Q |
| Superscript | `$$x^2$$` | x² |
| Fraction | `$$\frac{QK^T}{\sqrt{d_k}}$$` | QKᵀ over √dₖ |
| Greek letters | `$$\alpha, \beta, \gamma$$` | α, β, γ |
| Square root | `$$\sqrt{d_k}$$` | √dₖ |
| Sum | `$$\sum_{i=1}^{n} x_i$$` | Σ xᵢ |
| Matrix | `$$\begin{bmatrix} a & b \\ c & d \end{bmatrix}$$` | 2×2 matrix |
| Norm | `$$\|\|x\|\|_2$$` | ‖x‖₂ |
| Hat / tilde | `$$\hat{y}, \tilde{x}$$` | ŷ, x̃ |

Example (attention mechanism):

```
flowchart TD
    Q["$$Q \in \mathbb{R}^{n \times d_k}$$"]
    K["$$K \in \mathbb{R}^{n \times d_k}$$"]
    V["$$V \in \mathbb{R}^{n \times d_v}$$"]
    scores["$$\frac{QK^T}{\sqrt{d_k}}$$"]
    softmax["$$\text{softmax}(\cdot)$$"]
    output["$$\text{Attention}(Q,K,V)$$"]

    Q --> scores
    K --> scores
    scores --> softmax
    softmax --> weighted["$$\alpha V$$"]
    V --> weighted
    weighted --> output
```

When to use math: for technical audiences where precision matters (papers, lectures, technical documents), or whenever the request itself contains equations or Greek symbols. Use plain text (with `<br/>` for line breaks) for general audiences or when math adds clutter.

Gotchas:
- `$$` must be inside quoted strings; unquoted `$$` breaks parsing.
- Backslashes (`\frac`, `\sqrt`) work normally in Mermaid strings.
- Long formulas can overflow node boxes; split with `\\` or simplify.
- Some apps do not render KaTeX in Mermaid at all; warn the student and offer a plain-text version if the preview shows raw `$$`.
