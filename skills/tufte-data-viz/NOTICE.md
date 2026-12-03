# Notice

This skill is adapted from **Tufte Data Viz** by caylent — https://github.com/caylent/tufte-data-viz
Source path: repository root at commit `080e2fabec52346b8d7aaa47723a55daa0738447`.
Original license: MIT, from the repository LICENSE (full text in LICENSE.txt).
Listed in [Awesome Research Skills](https://github.com/neverbiasu/awesome-research-skills) (CC0-1.0).

## Changes
- Rewritten for the Claude app with no installed tools; removed the `allowed-tools` frontmatter and added a `license` key.
- Kept the four-step workflow, all 22 universal rules, chart-type guidance, colour reference, anti-pattern list and validation checklist; added three ways to deliver a chart on a phone (Colab code, SVG drawn in the chat, spreadsheet steps) and a review output format.
- Added a bar-chart exception to the range-frame rule, taken from the original's own "truncated y-axis" anti-pattern.
- `rules/matplotlib.md`, `rules/plotly.md` and the Python examples merged into `references/python-colab.md`, adapted for Google Colab (file upload/download) with school-style example data marked as made up.
- `rules/chartjs.md`, `rules/echarts.md`, `rules/recharts.md`, `rules/svg-html.md`, `rules/small-multiples-sparklines.md`, `rules/interactive-and-accessible.md` and the JS/TS examples condensed into `references/web-libraries.md`.
- `rules/anti-patterns.md` and `rules/typography-and-color.md` merged into `references/anti-patterns-and-color.md`; web font loading (CDN links) dropped.
- `rules/maps.md` condensed into `references/maps.md`, keeping all 19 rules with their sources; the install command and the `mapclassify` dependency replaced by pandas quantile classes.
- Dropped the README, install instructions, showcase site, images, animated GIF and the showcase generator script.
- Added plain-language explanations of terms and a "never fabricate data" guardrail.
