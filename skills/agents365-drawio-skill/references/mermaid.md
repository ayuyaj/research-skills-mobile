# Mermaid route

Mermaid is a short text language for diagrams. Use it for standard diagrams with no special styling: flowchart, state, Gantt, timeline, journey, pie, quadrant, mind map, sequence, class, ER, gitGraph, kanban. You only get the structure right, and the layout comes free.

Use XML instead when the diagram needs official icons, a style preset, swimlanes, exact positions, waypoint control or several linked pages.

## Getting Mermaid into draw.io

In app.diagrams.net: **Arrange > Insert > Advanced > Mermaid…** (on some versions the Insert menu is the **+** button), paste the Mermaid text and tap **Insert**. Recent versions turn it into normal, editable draw.io shapes; older versions insert it as one picture. Then continue as usual: save, check a screenshot, export.

The Claude app can often show Mermaid directly in the chat, which is a quick preview before moving to draw.io.

## Rules that stop Mermaid breaking

- The **first line's keyword sets the type**; a misspelt header gives a blank diagram. Common: `flowchart TD`, `flowchart LR`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `erDiagram`, `gantt`, `mindmap`, `timeline`, `journey`, `pie`, `gitGraph`, `quadrantChart`, `kanban`.
- **Node ids are plain identifiers** (`A`, `step_1`): no spaces, no trailing punctuation, avoid the reserved words `end`, `class`, `subgraph`. Put display text in brackets: `A["Measure the mass (g)"]`.
- **One statement per line.** Quote labels containing `:`, `-`, parentheses or non-English characters, with double quotes only.
- Only `<br>`, `<b>`, `<i>`, `<u>` work reliably inside labels. Colours as hex only (`#fff`), never `rgb()`.
- Styling: `style A fill:#dae8fc,stroke:#6c8ebf`, reusable classes `classDef proc fill:#dae8fc` then `A:::proc`, arrow colour `linkStyle 0 stroke:#b85450`.
- Write labels in the student's language.

## Example

```mermaid
flowchart TD
  S([Start]) --> P[Prepare 5 sugar solutions]
  P --> M[Place potato cylinders in each]
  M --> W{30 minutes passed?}
  W -- No --> M
  W -- Yes --> R[Measure mass change]
  R --> E([End])
```
