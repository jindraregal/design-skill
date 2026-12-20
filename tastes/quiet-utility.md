# Quiet utility

*Calm working tool*

**Feel:** a well-made tool that gets out of the way. Neutral, dense where it helps, nothing shouts except the one action.

**Good for:** admin panels, dashboards, internal tools, settings, anything used every day for hours.

**Type**
- All text: `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.
- Numbers: same stack with `font-variant-numeric: tabular-nums`; code and ids in `ui-monospace, Menlo, Consolas, monospace`.
- Sizes 13/15/16/20/28; weight carries hierarchy more than size.

**Colour** (greys with a cool tint, one accent)
```css
--bg: #f7f8fa; --surface: #ffffff; --ink: #15171c; --ink-2: #555b68;
--line: #e1e4ea; --accent: #2456d6; --on-accent: #ffffff; --ok: #1f7a46; --warn: #a86200; --danger: #c42b2b;
```
Dark mode: --bg #111318, --surface #181b21, --ink #e8eaee, --line #2a2f38.

**Layout:** a fixed navigation, a page header with the title and the main action, then the work area. Tables and forms share one left edge.

**Shape:** 6-8 px radius, 1 px borders instead of shadows, compact rows (40-44 px), sticky headers, a left or top navigation that never moves.

**Motion:** almost none. 120 ms state changes, no entrances.

**Signature move:** clarity at density. A table or list that shows a lot and can still be scanned in seconds, because alignment and type weight do the work.

**Avoid:** decorative colour, hero images, card-in-card nesting, icons without labels, empty space that pushes the data below the fold.
