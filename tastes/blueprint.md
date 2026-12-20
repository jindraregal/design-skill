# Blueprint

*Technical drawing*

**Feel:** an engineer's sheet. Precise, calm, a little nerdy. Everything looks measured.

**Good for:** tools, calculators, developer products, games and explainers where "how it works" is part of the charm.

**Type**
- Figures and headings: `"Bahnschrift", "DIN Alternate", "Roboto Condensed", "Arial Narrow", system-ui, sans-serif`
- Labels and small print: `ui-monospace, "SF Mono", "Cascadia Code", Menlo, Consolas, monospace`
- Labels in small caps or uppercase with wide letter spacing; numbers tabular (`font-variant-numeric: tabular-nums`).

**Colour** (one ink on paper)
```css
--bg: #ffffff; --surface: #f3f6fd; --ink: #1a3fc4; --ink-2: #4b63c2;
--line: #c9d4f3; --grid: #e6ecfa; --accent: #1a3fc4; --on-accent: #ffffff; --danger: #c8102e;
```
A dark variant swaps to white ink on deep navy (#0f2a6b). Red only for warnings, like a correction mark.

**Layout:** a drawing sheet. Content sits in labelled panels on a faint measured grid, a title block fills one corner, and numbered callouts lead the eye in order.

**Shape:** hairlines (1 px) and rules (2 px), square or 2 px corners, a faint grid behind content, corner crop marks, dimension lines with arrows, numbered callouts (01, 02, 03). Fills are flat; no shadows.

**Motion:** lines that draw themselves (`stroke-dashoffset`), quick snaps to the grid. Short and linear, like a plotter.

**Signature move:** annotate the real object. Measurements, labels with leader lines, a title block in the corner with date and scale.

**Avoid:** gradients, soft shadows, rounded bubbly buttons, more than one ink colour plus red, decoration that pretends to measure something meaningless.
