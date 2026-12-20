# Control room

*Dark, data dense*

**Feel:** mission control. Serious, live, numbers first.

**Good for:** monitoring, trading, analytics, operations dashboards, anything watched on a big screen.

**Type**
- Labels and text: `"Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` (Inter only if installed locally).
- Numbers: `ui-monospace, "SF Mono", Menlo, Consolas, monospace` or tabular figures; big KPIs at 32-48 px.

**Colour**
```css
--bg: #0d1117; --surface: #151b23; --surface-2: #1c2430; --ink: #e6edf3; --ink-2: #8d99a8; --line: #2a3442;
--accent: #4da3ff; --ok: #3fb950; --warn: #d29922; --danger: #f85149;
```
Status colours mean status and nothing else. Charts use a muted series palette with one highlighted series.

**Layout:** a dense grid that fills the screen: the summary row on top, detail panels below, no scrolling on a large display; on phones the panels stack in priority order.

**Shape:** panels on a tight grid with 1 px borders, 6 px radius, small uppercase panel titles, sparklines and small multiples, a live indicator with the data's age.

**Motion:** values tween to new numbers (200 ms), new rows flash once. No looping animation.

**Signature move:** the glanceable top row: the 3-5 numbers that tell you whether everything is fine, with trend and age.

**Avoid:** 3D charts, glowing neon, pie charts with many slices, colour without a legend, hiding the time of the last update.
