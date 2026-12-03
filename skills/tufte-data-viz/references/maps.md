# Maps

Use for any display on geographic space: shaded-area maps (choropleths, where each region is coloured by a value), dot maps, proportional-symbol maps, flow maps, contour maps, map small multiples, and the base map under them. Every rule here comes from Tufte's four books: *The Visual Display of Quantitative Information* (VDQI), *Envisioning Information* (EI), *Visual Explanations* (VE) and *Beautiful Evidence* (BE). Where Tufte gives no rule, this file says so rather than inventing one.

**Carries over from the main rules:** direct labels, muted colour with strong colour only in small areas, comparison context, small multiples, graphical integrity, data-ink and the smallest effective difference.
**Does not apply:** rules on axes, baselines, range frames and aspect ratio; a map's frame comes from its projection and extent.

## Rules

1. **Design for the inference** (VDQI ch. 1; BE ch. 5). Decide what the reader should conclude before deciding how the map looks. Tufte says shaded maps are good for revealing hot spots, suggesting a link between a variable and place, and letting readers compare their area with others. Keep the level of the data (areas) separate from the level of the inference (people): correlations across areas can differ from, even reverse, those across individuals (the *ecological fallacy*).
2. **Don't let land area stand for importance** (VDQI p. 20; EI pp. 40–41). Shaded-area maps give big, empty regions the most visual weight. Tufte's remedies: equal-area grid cells (the Tokyo mesh maps) or individual marks (Snow's dot map). He proposes no other fix such as cartograms.
3. **Show a rate map and a dot map** (VE p. 35). Snow's cholera dot map showed deaths but not the population at risk ("Compared with what?"). For counts of events, show the events (dots) and the rate (per population at risk), computed over small, uniform areas.
4. **Test aggregation in space and time** (VE pp. 35–36; EI p. 41). Re-grouping Snow's data into different areas made the Broad Street cluster vanish; weekly vs daily totals changed the apparent effect of removing the pump handle. "If in doubt, graph the detailed underlying data." Check the pattern survives finer resolution; state the area unit and time bin; don't change boundaries between maps meant to be compared.
5. **Show where the phenomenon is absent too** (VE pp. 31, 35; VDQI ch. 2). Snow's map gained credibility from the brewery and workhouse near the pump with few deaths. Plot zeros and exceptions; choose the extent to include the comparison, not to crop around the cluster.
6. **Put the suspected cause on the map with the effect** (VE pp. 29–31; BE ch. 5). Snow plotted deaths and pumps together; Minard drew temperature under Napoleon's retreat. The candidate cause is a data layer, not decoration.
7. **Carry more than two variables** (BE p. 129; EI p. 94; VDQI pp. 23, 40–41). Minard's map shows army size, position (2D), direction, temperature and date. Position already uses two dimensions; spend width, value, direction, shape and annotation on data.
8. **Colour: label, measure, imitate, enliven; above all, do no harm** (EI p. 81). For each colour, name which job it does. A colour doing none is colourjunk.
9. **Encode quantity by value, light to dark, not by a rainbow** (EI pp. 91–92; VDQI pp. 16–20). "The deeper or higher, the darker." The mind does not readily order a spectrum. Use a single-hue or grey ramp, dark for more.
10. **Don't rely on colour alone** (EI pp. 91–94). Colour-to-number reading is noisy and varies between viewers; outline and label each class (numbered contours, printed values). No red/green pairs for distinctions readers must make. Class cut-points and the data's distribution shape the message.
11. **Muted fields, strong colour in small areas: Imhof's rules** (EI pp. 82, 90, 94; p. 63). (a) Pure, strong colours are unbearable over large adjacent areas but powerful in small amounts, e.g. the extremes of a scale. (b) Light, bright colours mixed with white over large areas look unpleasant. (c) Large backgrounds should be muted or greyish so small bright areas stand out. (d) Two large areas in different colours make the picture fall apart; scatter one area's colours into the other for unity.
12. **Layer the base map under the data** (EI pp. 58–62). Coastlines, rivers, roads and boundaries are the quiet layer: thin, grey, low contrast. The data reads first; if the base competes, mute the base rather than brighten the data. Let empty space do work.
13. **Grid (graticule) light grey, and only for look-up** (EI p. 59). No latitude/longitude grid by default; a light grey one only when coordinates must be read off.
14. **Boundaries with the least ink that shows what lies on each side** (EI pp. 94–95). Thin, low-contrast edges; no heavy black outlines round every region.
15. **To clarify, add detail** (EI pp. 37–41, 51). "Clutter and confusion are failures of design, not attributes of information." Keep fine-grained data (every cell, every case) and fix layering instead of simplifying.
16. **Map small multiples: constant design, scale and eyespan** (EI pp. 28–29, 67, 74–76; VDQI pp. 16–20). Same projection, extent, scale and class breaks on every panel; one legend for all; all panels on one page or screen.
17. **Change over space and time: map plus time series** (EI p. 97; VDQI pp. 40–41). Use a flow line that carries time along its path (Minard), or time-indexed small multiples.
18. **Document the map on the map** (BE pp. 21, 126–134; VE p. 34; VDQI pp. 16–20). Title stating method and subject, author, data sources, scale, north arrow, units, date of the data; mark uncertainty and significance in the classes; note known data problems beside the map; labels beside features, not letter codes keyed to a list.
19. **Graphical integrity for symbols** (VDQI ch. 2; BE p. 127). Symbol areas and flow widths scale linearly with the data (even Minard's flows were drawn 1 to 28 at one point). No 3D extrusions or tilted perspective on a data map.

## Where Tufte gives no rule

Projection, north-up orientation, scale-bar style, legend design, number of classes and how to set class breaks, cartograms, hexagonal bins, density surfaces, satellite base maps, label placement, interactive zoom. Add nothing here: use what the student asks for or the tool's default, then apply the rules above.

## Code (Google Colab)

The colour map names, widths and opacities below are this skill's defaults, not Tufte's. Replace the file names with the student's own boundary file (GeoPackage, GeoJSON or shapefile) uploaded to Colab.

```python
import geopandas as gpd
import pandas as pd
import matplotlib.pyplot as plt

regions = gpd.read_file("regions.geojson")                  # the student's file
regions["rate"] = regions["cases"] / regions["population"] * 1e5   # rule 3: a rate, not a count
regions["band"] = pd.qcut(regions["rate"], 5)               # 5 quantile classes; choice left to the student

fig, ax = plt.subplots(figsize=(9, 6))
regions.plot(column="band", cmap="Greys", categorical=True,          # rule 9: light to dark
             edgecolor="#bbbbbb", linewidth=0.3, ax=ax,              # rule 14: thin edges
             legend=True, legend_kwds={"frameon": False, "title": "Cases per 100,000"})
ax.set_axis_off()                                                    # rule 13: no graticule
ax.set_title("…the finding as a sentence…")
ax.annotate("Source: …; units; year of data; author. North is up.",   # rule 18
            xy=(0, 0), xycoords="axes fraction", fontsize=8, color="#666666")
plt.show()
```

- Add a north arrow yourself (an annotation or arrow); geopandas draws none.
- For the dot map beside it (rule 3), plot points with a small, constant `markersize`.
- Plotly: `px.choropleth(..., color_continuous_scale="Greys")`, `marker_line_width=0.3`, `marker_line_color="#bbbbbb"`, `update_geos(showframe=False, landcolor="#f4f4f0")`. Never `"Rainbow"`, `"Jet"`, `"Turbo"` or any spectral scale for quantity.
- Small multiples: one shared colour scale and class breaks; same extent and projection; one title per panel saying what changes.

## Map checklist

- [ ] The inference is stated; area-level data isn't presented as person-level (1)
- [ ] Area doesn't stand for importance; counts have a rate map or equal-area cells (2–3)
- [ ] Pattern survives a change of area unit and time bin (4)
- [ ] Zeros, exceptions and the comparison region are shown (5)
- [ ] Each colour labels, measures, imitates or enlivens (8)
- [ ] Quantity is light-to-dark, never a spectrum (9)
- [ ] Classes are outlined or labelled; no red/green distinction (10)
- [ ] Large areas muted; strong colour only in small areas (11)
- [ ] Base map thinner and greyer than data; no grid unless for look-up (12–13)
- [ ] Boundaries thin and low-contrast (14)
- [ ] Small multiples share projection, extent, scale and breaks, on one page (16)
- [ ] Title, author, sources, scale, north arrow, units, date and caveats on the map (18)
- [ ] Symbol sizes and flow widths proportional to data; no 3D (19)
