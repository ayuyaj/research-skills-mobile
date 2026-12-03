# Outline schema and worked example

Schema from the PaperOrchestra Outline Agent (Song et al., 2026, arXiv:2604.05018, App. F.1). The worked example is original.

## Field-by-field schema

### Top level

| Key | Type | Rule |
|---|---|---|
| `plotting_plan` | array of FigureSpec | at least 1 |
| `intro_related_work_plan` | object | must contain `introduction_strategy` and `related_work_strategy` |
| `section_plan` | array of SectionSpec | at least 1 |

Extra top-level keys are allowed but should be mentioned to the student.

### FigureSpec

| Key | Type | Rule |
|---|---|---|
| `figure_id` | string | matches `^[a-z0-9_]+$`; no "figure" after the `fig_` prefix; meaningful |
| `title` | string | non-empty |
| `plot_type` | enum | `"plot"` or `"diagram"` |
| `data_source` | enum | `"idea.md"`, `"experimental_log.md"`, `"both"` |
| `objective` | string | non-empty; for plots, names the chart type |
| `aspect_ratio` | enum | `1:1`, `1:4`, `2:3`, `3:2`, `3:4`, `4:1`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9` |

What the enum values mean:

| `plot_type` | Use for |
|---|---|
| `plot` | Charts of numbers: line, bar, radar, scatter, box, histogram, heatmap. |
| `diagram` | Concept drawings: block diagram, flowchart, system overview. |

| `data_source` | Meaning |
|---|---|
| `idea.md` | Shows a concept or architecture from the idea (usually diagrams). |
| `experimental_log.md` | Plots numbers from the experiment log. |
| `both` | Combines the concept with measured data. |

### `introduction_strategy`

| Key | Type | Rule |
|---|---|---|
| `hook_hypothesis` | string | non-empty |
| `problem_gap_hypothesis` | string | non-empty; scoped to the logged evaluations |
| `search_directions` | array of strings | 3–8 items (the prompt asks for 3–5) |

### `related_work_strategy`

| Key | Type | Rule |
|---|---|---|
| `overview` | string | non-empty |
| `subsections` | array | 2–4 items, each with all six keys below |

Each related-work subsection: `subsection_title`, `methodology_cluster`, `sota_investigation_mission`, `limitation_hypothesis` (strings, non-empty), `limitation_search_queries` (array, at least 1 string), `bridge_to_our_method` (string).

### SectionSpec

| Key | Type | Rule |
|---|---|---|
| `section_title` | string | non-empty |
| `subsections` | array | each item has `subsection_title` (string), `content_bullets` (array, at least 1 string), `citation_hints` (array, may be empty) |

Hierarchy rule: a section with exactly one numbered subsection is an orphan (warning). Either add X.2 or fold the content into one unnumbered block.

### Citation hint forms

| You know | Use |
|---|---|
| Exact author and title, with certainty | `"Vaswani et al. (Attention Is All You Need)"` |
| Not certain | `"research paper or technical report introducing 'AdamW optimizer'"` |

## Worked example

An original example for a school experiment on light and plant growth. Use it for shape and style only; do not copy its content. Note the Abstract uses one unnumbered content block, which is acceptable.

```json
{
  "plotting_plan": [
    {
      "figure_id": "fig_height_by_light_hours",
      "title": "Seedling height after 14 days by daily light hours",
      "plot_type": "plot",
      "data_source": "experimental_log.md",
      "objective": "Bar chart with error bars showing mean seedling height for 6, 9 and 12 hours of light per day.",
      "aspect_ratio": "4:3"
    },
    {
      "figure_id": "fig_setup_overview",
      "title": "Experimental setup",
      "plot_type": "diagram",
      "data_source": "idea.md",
      "objective": "Block diagram of the three light boxes, timers, and the daily measurement routine.",
      "aspect_ratio": "16:9"
    }
  ],
  "intro_related_work_plan": {
    "introduction_strategy": {
      "hook_hypothesis": "Home and school gardeners often grow seedlings indoors under limited light.",
      "problem_gap_hypothesis": "Few simple, controlled classroom studies measure how many daily light hours bean seedlings need for healthy early growth.",
      "search_directions": [
        "Find textbook or review sources on photoperiod and early plant growth",
        "Search for classroom or extension-service studies on light duration and seedling height",
        "Identify sources explaining etiolation (tall, pale growth in low light)"
      ]
    },
    "related_work_strategy": {
      "overview": "Cover what is known about light duration and seedling growth, and how simple experiments measure it.",
      "subsections": [
        {
          "subsection_title": "2.1 Photoperiod and Plant Growth",
          "methodology_cluster": "Controlled-light growth studies",
          "sota_investigation_mission": "Find what published studies report about light hours and early growth in beans or similar crops.",
          "limitation_hypothesis": "Many studies use growth chambers that schools cannot reproduce.",
          "limitation_search_queries": [
            "photoperiod bean seedling growth study",
            "light duration early plant growth controlled experiment"
          ],
          "bridge_to_our_method": "Our setup uses low-cost light boxes and timers that a classroom can build."
        },
        {
          "subsection_title": "2.2 Measuring Seedling Growth",
          "methodology_cluster": "Growth measurement methods",
          "sota_investigation_mission": "Find standard ways to measure seedling height and health.",
          "limitation_hypothesis": "Height alone can mislead, because low light can make seedlings tall but weak.",
          "limitation_search_queries": [
            "seedling height measurement method",
            "etiolation stem height leaf colour measurement"
          ],
          "bridge_to_our_method": "We record leaf colour alongside height to tell healthy growth from stretching."
        }
      ]
    }
  },
  "section_plan": [
    {
      "section_title": "Abstract",
      "subsections": [
        {
          "subsection_title": "Abstract Content",
          "content_bullets": [
            "State the question: how daily light hours affect bean seedling growth.",
            "Summarise the method: three light conditions, 14 days, 10 seedlings each.",
            "Report the main result from the experiment log."
          ],
          "citation_hints": []
        }
      ]
    },
    {
      "section_title": "3. Method",
      "subsections": [
        {
          "subsection_title": "3.1 Setup and Conditions",
          "content_bullets": [
            "Describe the three light conditions (6, 9, 12 hours per day) and how the timers were set",
            "Explain what was kept the same: soil, water, temperature, seed batch"
          ],
          "citation_hints": []
        },
        {
          "subsection_title": "3.2 Measurements",
          "content_bullets": [
            "Describe how height was measured each day and by whom",
            "Explain how leaf colour was scored"
          ],
          "citation_hints": [
            "research paper or technical report introducing 'Student's t-test'"
          ]
        }
      ]
    },
    {
      "section_title": "4. Results",
      "subsections": [
        {
          "subsection_title": "4.1 Height by Condition",
          "content_bullets": [
            "Report mean and spread of height for each condition, using fig_height_by_light_hours",
            "State whether the differences passed the planned test"
          ],
          "citation_hints": []
        },
        {
          "subsection_title": "4.2 Leaf Colour and Health",
          "content_bullets": [
            "Compare leaf colour scores between conditions",
            "Note any seedlings that died or were excluded, and why"
          ],
          "citation_hints": []
        }
      ]
    }
  ]
}
```

## A school-project example of good and poor bullets

- Poor: "Describe the experiment."
- Good: "Describe the three light conditions (6, 9, 12 hours per day) and the 14-day growth period from the experiment log, including how seedling height was measured."
- Poor citation hint: "Smith 2019 (t-test paper)" when unsure of the author.
- Good citation hint: "research paper or technical report introducing 'Student's t-test'".
