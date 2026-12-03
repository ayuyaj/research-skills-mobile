---
name: aris-mermaid-diagram
description: Generates carefully checked Mermaid diagram code (flowcharts, sequence, class, state, ER, Gantt, pie, mindmap, timeline, quadrant, Sankey, XY, architecture and other types) from a plain-language description, with math labels and an academic style option. Use when the student wants a diagram of a process, method, system, timeline, project plan or relationship for a report, poster, presentation or paper, or wants an existing Mermaid diagram fixed.
license: MIT
---

# Mermaid Diagram Generator

Turns a description into working Mermaid code (Mermaid is a simple text language that draws diagrams) and checks it carefully, so the student gets a diagram that renders the first time and shows what they meant.

## What to give me

- A description of what the diagram should show: the steps, parts, people or events, and how they connect. A photo of a hand sketch also works.
- Optionally, where it will be used (school report, poster, slides, paper), so the style fits.
- Or: existing Mermaid code that does not render, plus the error message if there is one.

If the description leaves out something essential (for example, what happens after a decision), ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the diagram type and layout when there is a real choice.

1. **Understand the request and pick the diagram type.** Use the table in [references/mermaid-reference.md](references/mermaid-reference.md) to match the content to a type (for example, a process with decisions → flowchart; who sends what to whom → sequence diagram; a project plan → Gantt chart). If two types would work, briefly say why one is better and let the student choose.
2. **Check for math.** If the content involves formulas, Greek letters, subscripts, fractions or matrices, follow the math rules in the reference file (KaTeX, a math typesetting system Mermaid uses). Otherwise use plain-text labels.
3. **Plan the structure.** List all components, connections and the direction of flow before writing code.
4. **Write the Mermaid code** following the code quality rules below. Use your own knowledge of Mermaid syntax. If web search is available in this chat and the type is unusual or newer (for example architecture, packet, radar, treemap, kanban), check the current official syntax.
5. **Check the syntax (mandatory).** Since nothing can be rendered on the phone by this skill, go through the syntax checklist in [references/mermaid-reference.md](references/mermaid-reference.md) line by line and fix every problem. If a code tool is available that can actually render Mermaid, use it; otherwise do not claim the diagram was rendered.
6. **Review the meaning (mandatory).** Check against the request that:
   - every required component and label is present;
   - each arrow has the intended source, target and direction;
   - block contents (subgraphs, groups) contain the right items;
   - the layout, text and flow will be readable at the intended size.

   Fix concrete problems and re-check the affected parts. Stop when the diagram meets the request and no material issue remains; do not keep polishing for cosmetic preferences.
7. **Hand over** as described under Output, and tell the student how to view it.

### Code quality rules

The generated code must:
1. have correct syntax that renders directly;
2. have a clear structure with line breaks and indentation;
3. use meaningful node names (`authServer`, `userDB`, `soilSample`), not `A`, `B`, `C`;
4. include styling when it clearly improves the look;
5. use `<br/>` for line breaks inside labels, never `\n` (which shows up as literal text);
6. wrap labels containing special characters in double quotes.

For diagrams meant for academic papers, or for complex architecture diagrams, apply the style guide and layout tips in [references/mermaid-reference.md](references/mermaid-reference.md).

## Output

1. One line on the chosen diagram type and why.
2. The diagram in a fenced block:

````markdown
# Diagram Title

Brief description of what the diagram shows.

```mermaid
flowchart TD
    start[Start] --> check{Condition}
    check -->|Yes| run[Execute]
    check -->|No| finish[End]
    run --> finish
```
````

3. A short check report: syntax checklist passed, and the arrow directions and labels verified against the request (or any issue that remains).
4. How to view or use it: the Claude app may draw Mermaid directly if it can show a preview or artifact; otherwise paste the code into a free browser-based Mermaid editor such as Mermaid Live Editor (mermaid.live), which works on a phone and can export PNG or SVG images. Google Docs, Notion, GitHub and many note apps also display Mermaid blocks.

If the app can create files, also offer a `.mmd` file (raw Mermaid code only, no fences) and a `.md` file (title, description and the same code in a mermaid fence), named in kebab-case after the request (for example `photosynthesis-flow`). Both must contain identical Mermaid code.

## Limits of the phone version

The original saved `.mmd` and `.md` files to a `figures/` folder, rendered a PNG with the Mermaid command-line tool to prove the syntax was valid, and inspected the image. Here the syntax is checked with a written checklist and by careful reading, so the student should preview the diagram once (in the app or a browser editor) and paste back any error message for a fix.
