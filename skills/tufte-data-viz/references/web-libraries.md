# Web chart libraries, SVG and HTML tables

Use when the chart goes on a website or app, or when drawing an SVG directly in the chat. Give settings for one library only. Example data is made up.

## Hand-written SVG (for drawing in the chat)

Base template; keep margins for labels, no background rectangle other than the off-white fill, no frame.

```html
<svg viewBox="0 0 750 500" xmlns="http://www.w3.org/2000/svg"
     style="font-family: 'Palatino Linotype', Palatino, Georgia, serif; background: #fffff8;">
  <title>[Alt text: the key finding]</title>
  <g transform="translate(60, 40)">
    <!-- data marks, range-frame axis lines (#ccc, 0.5), direct labels -->
  </g>
</svg>
```

Style values to use in SVG:

| Element | Settings |
|---|---|
| Axis line | stroke `#ccc`, width 0.5, only over the data range |
| Tick text | system-ui/sans-serif, 11px, fill `#999` |
| Data line | fill none, stroke `#666`, width 1.5 (highlight: `#e41a1c`, width 2) |
| Data point | fill `#666`, r 2 |
| Direct label | 13px serif, fill `#111` (or the series colour) |
| Annotation | 12px italic serif, fill `#333`, leader line `#ccc` 0.5 |
| Title / subtitle | 18px `#111` / 13px `#666`, weight 400 |
| Reference line | stroke `#ccc`, width 0.5, dasharray `4 3` |

To place points: `x = left + (i / (n - 1)) * width`; `y = top + height - (v - min) / (max - min) * height` (SVG y grows downward). Work the coordinates out step by step and show them, or use a code tool if one is available.

### Inline sparkline

```html
<!-- Data: [15, 12, 8, 14, 6, 10, 3, 9, 5]; y = 20 - 2 - (v - min)/(max - min) * 16 -->
<svg viewBox="0 0 80 20" width="80" height="20" style="vertical-align: middle;">
  <polyline points="0,2 10,6 20,11.3 30,3.3 40,14 50,8.7 60,18 70,10 80,15.3"
            fill="none" stroke="#666" stroke-width="1" stroke-linejoin="round"/>
  <circle cx="60" cy="18" r="1.5" fill="#e15759"/>  <!-- min, coral -->
  <circle cx="0" cy="2" r="1.5" fill="#4e79a7"/>    <!-- max, blue -->
  <circle cx="80" cy="15.3" r="1.5" fill="#666"/>   <!-- end, grey -->
</svg>
```

Sparkline rules: no axes, labels or gridlines; min dot coral `#e15759`, max dot blue `#4e79a7`, optional grey end dot; 16–24px tall, same height as the text; inline in text or table cells.

### Generator (JavaScript)

```javascript
function sparklineSvg(data, { width = 80, height = 20, color = '#666' } = {}) {
  const min = Math.min(...data), max = Math.max(...data), range = max - min || 1, n = data.length;
  const y = (v) => height - 2 - ((v - min) / range) * (height - 4);
  const x = (i) => (i / (n - 1)) * width;
  const pts = data.map((v, i) => `${x(i)},${y(v)}`).join(' ');
  const lo = data.indexOf(min), hi = data.indexOf(max);
  return `<svg viewBox="0 0 ${width} ${height}" width="${width}" height="${height}" style="vertical-align:middle">
    <polyline points="${pts}" fill="none" stroke="${color}" stroke-width="1"/>
    <circle cx="${x(lo)}" cy="${y(min)}" r="1.5" fill="#e15759"/>
    <circle cx="${x(hi)}" cy="${y(max)}" r="1.5" fill="#4e79a7"/>
    <circle cx="${x(n - 1)}" cy="${y(data[n - 1])}" r="1.5" fill="${color}"/>
  </svg>`;
}
```

### Slopegraph rules

Two columns (e.g. before / after); each line grey `#999` width 1, 1–2 key slopes in `#e41a1c` width 2; left label "Name value" right-aligned, right label "value Name" left-aligned, 13px; column headers `#666` 12px; no axes; nudge overlapping labels vertically.

## D3.js

```javascript
svg.selectAll('.domain').remove();                 // or CSS: .domain { display: none; }
const xAxis = d3.axisBottom(xScale).tickSize(3).tickPadding(8);
svg.append('g').attr('transform', `translate(0, ${height})`).call(xAxis)
  .call(g => g.selectAll('.domain').remove())
  .call(g => g.selectAll('.tick text').attr('fill', '#999').attr('font-size', '11px')
                                       .attr('font-family', 'system-ui, sans-serif'));

// Range-frame axis line, only over the data
svg.append('line')
  .attr('x1', xScale(d3.min(data, d => d.x))).attr('x2', xScale(d3.max(data, d => d.x)))
  .attr('y1', height).attr('y2', height).attr('stroke', '#ccc').attr('stroke-width', 0.5);

// Direct labels at each series' last point
series.forEach(s => {
  const last = s.data[s.data.length - 1];
  svg.append('text').attr('x', xScale(last.x) + 8).attr('y', yScale(last.y)).attr('dy', '0.35em')
    .attr('fill', s.color || '#111').attr('font-size', '13px')
    .attr('font-family', 'Palatino, Georgia, serif').text(s.name);
});

// Rug marks (x-axis)
data.forEach(d => svg.append('line').attr('x1', xScale(d.x)).attr('x2', xScale(d.x))
  .attr('y1', height).attr('y2', height + 4).attr('stroke', '#999')
  .attr('stroke-width', 0.5).attr('opacity', 0.4));
```

## HTML data table

```css
.tufte-table { font-family: Palatino, Georgia, serif; font-size: 14px; color: #111;
  border-collapse: collapse; width: 100%; background: #fffff8; }
.tufte-table th { font-weight: normal; color: #666; font-size: 12px; text-transform: uppercase;
  letter-spacing: 0.05em; padding: 8px 12px; border-bottom: 1px solid #999; text-align: left; }
.tufte-table td { padding: 6px 12px; border: none; font-variant-numeric: oldstyle-nums; }
.tufte-table td.num { text-align: right; font-variant-numeric: tabular-nums oldstyle-nums; }
.tufte-table tr.separator td { border-top: 1px solid #e0e0e0; }   /* every 3–5 rows */
```

No zebra striping, no cell borders, no background colours; header bottom rule only; right-align numbers; a sparkline column works well.

## Chart.js

```javascript
Chart.defaults.backgroundColor = '#666';          // default fill for bars/points (not the canvas)
Chart.defaults.color = '#999';
Chart.defaults.font.family = '"Palatino Linotype", Palatino, Georgia, serif';
Chart.defaults.font.size = 12;
Chart.defaults.scale.grid.display = false;
Chart.defaults.scale.border.display = false;
Chart.defaults.scale.ticks.padding = 8;
Chart.defaults.plugins.legend.display = false;
Object.assign(Chart.defaults.plugins.tooltip, {
  backgroundColor: 'rgba(255,255,248,0.95)', titleColor: '#666', bodyColor: '#111',
  borderWidth: 0, cornerRadius: 2, padding: 8, boxPadding: 0, displayColors: false });
Chart.defaults.elements.line.borderWidth = 1.5;
Chart.defaults.elements.line.tension = 0;
Chart.defaults.elements.point.radius = 0;
Chart.defaults.elements.point.hoverRadius = 3;
Chart.defaults.elements.bar.borderWidth = 0;

// Paint the canvas off-white
Chart.register({ id: 'tufte-bg', beforeDraw(chart) {
  const { ctx, width, height } = chart;
  ctx.save(); ctx.fillStyle = '#fffff8'; ctx.fillRect(0, 0, width, height); ctx.restore(); } });
```

Scales: x `{ grid: { display: false }, border: { display: true, color: '#ccc', width: 0.5 }, ticks: { color: '#999', font: { size: 11 } } }`; y `{ grid: { display: false }, border: { display: false } }`. If light gridlines are needed: y `grid: { display: true, color: 'rgba(0,0,0,0.06)', lineWidth: 0.5, drawTicks: false }`.

Direct labels with `chartjs-plugin-datalabels`; on lines, label only the last point:

```javascript
datalabels: {
  display: (c) => c.dataIndex === c.dataset.data.length - 1,
  anchor: 'end', align: 'right', color: '#e41a1c',
  font: { family: '"Palatino Linotype", Georgia, serif', size: 13 },
  formatter: (v, c) => `${c.dataset.label}: ${v.toLocaleString()}`,
}
```

Horizontal bars: `indexAxis: 'y'`, `scales.x: { display: false }`, value labels `anchor: 'end', align: 'right'`, `layout.padding.right: 60`. Annotations and average lines: `chartjs-plugin-annotation` with `type: 'label'` (italic 12px `#333`, transparent background) and `type: 'line'` (`borderColor: '#ccc'`, `borderWidth: 0.5`, `borderDash: [4, 3]`). Title: `plugins.title { display: true, align: 'start', font: { size: 18, weight: 'normal' }, color: '#111' }`. Options: `responsive: true, aspectRatio: 1.5`.

## ECharts

```javascript
echarts.registerTheme('tufte', {
  color: ['#666666', '#4e79a7', '#f28e2b', '#e15759', '#76b7b2'],
  backgroundColor: '#fffff8',
  textStyle: { fontFamily: '"Palatino Linotype", Palatino, Georgia, serif', color: '#111' },
  title: { textStyle: { fontSize: 18, fontWeight: 'normal', color: '#111' },
           subtextStyle: { fontSize: 13, color: '#666' } },
  line: { lineStyle: { width: 1.5 }, symbolSize: 0, smooth: false },
  bar: { itemStyle: { borderWidth: 0 } },
  categoryAxis: { axisLine: { show: true, lineStyle: { color: '#ccc', width: 0.5 } },
                  axisTick: { show: false }, axisLabel: { color: '#999', fontSize: 11 },
                  splitLine: { show: false } },
  valueAxis: { axisLine: { show: false }, axisTick: { show: false },
               axisLabel: { color: '#999', fontSize: 11 }, splitLine: { show: false } },
  legend: { show: false },
  tooltip: { backgroundColor: 'rgba(255,255,248,0.95)', borderWidth: 0,
             textStyle: { fontSize: 12, color: '#333' }, extraCssText: 'box-shadow: none;' },
  grid: { show: false, left: 60, right: 80, top: 60, bottom: 40 },
});
// echarts.init(dom, 'tufte')
```

Series: `showSymbol: false`, `endLabel: { show: true, formatter: '{a}: {c}', fontSize: 13, color: <series colour> }`; highlight `lineStyle: { color: '#e41a1c', width: 2 }`, comparison `lineStyle: { color: '#999', width: 1, type: 'dashed' }`. Peak: `markPoint: { data: [{ type: 'max' }], symbolSize: 6, label: { formatter: 'Peak: {c}', fontStyle: 'italic', color: '#333' } }`. Average: `markLine: { data: [{ type: 'average' }], lineStyle: { color: '#ccc', width: 0.5, type: 'dashed' } }`. Range-frame: set `yAxis.min/max` to data min/max ± 5%. Horizontal bars: `xAxis: { type: 'value', show: false }`, category `yAxis`, `label: { show: true, position: 'right' }`. Small multiples: one `grid` per panel with the same `min`/`max` on every `yAxis`.

## Recharts (React)

```tsx
<CartesianGrid stroke="none" />
<XAxis dataKey="name" tickLine={false} axisLine={{ stroke: '#ccc', strokeWidth: 0.5 }}
       tick={{ fontSize: 12, fill: '#999' }} dy={8} />
<YAxis tickLine={false} axisLine={false} tick={{ fontSize: 12, fill: '#999' }} width={45}
       domain={['dataMin - 5', 'dataMax + 5']} />
<Line type="monotone" dataKey="value" stroke="#666" strokeWidth={1.5} dot={false}
      activeDot={{ r: 3, fill: '#111', stroke: 'none' }} />
{/* Direct label instead of <Legend />: an invisible reference line at the last value */}
<ReferenceLine y={data[data.length - 1].value} stroke="none"
  label={{ value: 'Value', position: 'right', fill: '#111', fontSize: 13 }} />
```

Tooltip: a custom component with no background, border or padding showing label and value. Bars: `fill="#666"` with `<LabelList position="top" fill="#666" />`. Area only with `fillOpacity={0.05}`. Wrap in `<ResponsiveContainer width="100%" aspect={1.5}>` and leave a right margin (~80) for labels. Small multiples: CSS grid of charts sharing one `domain`; linked hover via the same `syncId`.

## Accessibility, responsiveness and dark mode (interactive charts)

- **Layers:** default view is the clean static chart; hover/tap shows values and a thin crosshair; click opens linked views or the data table.
- **Text alternative:** `role="img"` plus `aria-label` stating the finding ("Height grew 23% over 12 weeks, peaking in week 12"), or a companion table linked with `aria-describedby`, or a short paragraph.
- **Keyboard:** focusable wrapper (`tabIndex={0}`); Tab to focus, arrows between points, Enter for detail, Escape to close.
- **Dual encoding:** line colour + dash or label; bar fill + value label or hatching; dot colour + shape.
- **Touch:** targets at least 44×44px with 8px spacing; nothing available only on hover.
- **Narrow screens (under 600px):** horizontal bars instead of columns; ticks every 2nd/3rd or first/middle/last; abbreviations ("Jan", "1.2M"); small multiples stacked vertically. Test at 320px, 768px and 1440px.
- **Animation:** only for data changes (sort, filter, time), 200–500ms ease-out; disable under `prefers-reduced-motion: reduce`.
- **Dark mode:** design it, don't invert; reduce saturation 10–20%; same contrast minimums.

```css
:root { --tufte-bg: #fffff8; --tufte-text: #111; --tufte-text-secondary: #666;
        --tufte-axis: #ccc; --tufte-series-default: #666; --tufte-highlight: #e41a1c; }
@media (prefers-color-scheme: dark) {
  :root { --tufte-bg: #151515; --tufte-text: #ddd; --tufte-text-secondary: #999;
          --tufte-axis: #444; --tufte-series-default: #999; --tufte-highlight: #fc8d62; } }
@media (prefers-reduced-motion: reduce) {
  .chart-element { transition: none !important; animation: none !important; } }
@media (prefers-contrast: more) { :root { --tufte-series-default: #444; --tufte-axis: #888; } }
```
