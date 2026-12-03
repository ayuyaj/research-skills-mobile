---
name: archora-figure
description: Generates complete, runnable code for research figures, using matplotlib or seaborn Python code for numbers and data, and Mermaid diagrams for concepts, workflows, hierarchies and timelines, with a caption and a short description for each figure. Use when the student asks for a chart, graph, plot, visualization, figure or diagram for a report or project. Produces code and diagram text that the student renders, not finished images.
license: MIT
---

# Figure Generator

Turns a student's data or ideas into publication-quality figure code: Python plots for numbers, Mermaid diagrams for concepts and processes. Each figure comes with a caption ready to paste into a report.

## What to give me

- **For a data figure:** the numbers, typed or pasted as a table, attached as a spreadsheet or CSV, or photographed from a notebook. Say what each column means and its units.
- **For a concept diagram:** a description of the process, categories or relationships to show (notes or a paragraph are enough).
- Optionally: where the figure will go (lab report, poster, slides) and what the reader should take away from it.

If it is unclear which variables go on which axis, or what the figure should show, ask one question at a time.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student choose the chart type when there is more than one good option.

1. **Choose the figure type** with the decision guide below. Say why it fits.
2. **Choose the specific chart** (for data): bar chart for comparing groups, line graph for change over time, scatter plot for the relationship between two measured variables, box plot or histogram for spread and distribution (how the values are spread out), heatmap for a grid of values.
3. **Write the code** following the code requirements.
4. **Check the code** before showing it (see Validation).
5. **Present** each figure in the Output format, then explain how to run it and how to swap in real data.

### Figure types

| Type | Use for | Format |
|------|---------|--------|
| **matplotlib** | Quantitative data: bar charts, scatter plots, line graphs, heatmaps, box plots | Python |
| **seaborn** | Statistical visualizations: distributions, regression lines, pair plots | Python |
| **Mermaid** | Conceptual diagrams: workflows, taxonomies, hierarchies, timelines | Mermaid |

### Decision guide

- Numbers, measurements, time series → **matplotlib/seaborn**
- Concepts, relationships, processes → **Mermaid**
- When in doubt: generate both.

### Code requirements

- **Complete and runnable**: no placeholders like `your_data_here`.
- **All imports included**: never use a library without importing it.
- **Use the student's real data** when they gave it, typed directly into the code. If they gave none, use realistic example values for the subject, and mark them clearly in a comment (`# EXAMPLE DATA - replace with your own measurements`). Never present example values as real results.
- **Publication quality**: `dpi=300`, labelled axes with units, a legend when there is more than one series, and a title.
- **Accessible colours**: avoid red/green-only distinctions; use a colour-blind-safe palette or add markers or patterns.
- **Comments** explaining how to adapt the example data to real data (which lists to edit, what shape the data must have).

### Validation (always, before presenting Python code)

- If a code or analysis tool is available in this chat, run the code (or at least parse it with Python's `ast.parse`) and fix any error before showing it. If it runs, you may show the rendered image too.
- Otherwise, reread the code line by line: matching brackets and quotes, consistent indentation, every name defined before use, lists for x and y of equal length. Say that the code was checked by reading, not by running.
- A syntax check does not catch every runtime error (for example, mismatched data lengths), so the comments must explain how to adapt the data.

## Output

````markdown
## Figure 1: [Title]

**Caption:** [Full figure caption as it would appear in a paper: what is shown and the key takeaway]

**Description:** [What this figure shows and why it matters for the research]

**Type:** Python (matplotlib/seaborn)

```python
import matplotlib.pyplot as plt
import numpy as np

# [Complete, runnable code with the student's data or clearly marked example data]
plt.tight_layout()
plt.savefig('figure1.png', dpi=300)
plt.show()
```
````

For Mermaid, use the same heading, caption and description, with **Type:** Mermaid and a ` ```mermaid ` code block.

After the figure(s), add a short **How to run it** note:

- **Python figures:** open Google Colab (free, runs in a phone or computer browser with nothing installed), make a new notebook, paste the code into a cell and run it. matplotlib, seaborn and numpy are already available there. The image appears below the cell and `figure1.png` can be downloaded from the Files panel.
- **Mermaid diagrams:** many chat apps and note apps render Mermaid directly; otherwise paste the code into a free Mermaid live editor in the browser (such as mermaid.live) and export the picture.

## Limits of the phone version

The original checked Python syntax by running a parser on the device. Here the check uses the chat's code tool when available, or a careful read-through otherwise; the student runs the code in Google Colab or a similar browser tool.
