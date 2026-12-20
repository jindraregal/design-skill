# Bento grid

*Many small proofs in one box*

**Feel:** a well-packed lunch box. Tidy and modular; every compartment shows exactly one thing.

**Good for:** feature overviews, product homepages, "about me" pages, consumer dashboards, release notes.

**Type**
- All text: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.
- Tile titles 18-22 px semibold, headline numbers 40-56 px with `tabular-nums`, body 15-16 px.

**Colour**
```css
--bg: #f2f2f4; --surface: #ffffff; --ink: #18181b; --ink-2: #57575f; --line: #e3e3e8;
--accent: #c93a12; --on-accent: #ffffff; --tile-dark: #18181b; --tile-tint: #ffe9e1;
```
Most tiles are white. One or two are dark or tinted to break the rhythm and mark the most important claim.

**Layout:** a CSS grid with four columns on desktop, two on tablets and one on phones. Tiles span 1x1, 2x1 or 2x2, and the largest tile carries the main message. The source order is the phone order, so the story still reads in a single column.

**Shape:** 20-28 px radius, one gap size everywhere (12-16 px), 24 px inner padding, no border or a single 1 px line.

**Motion:** tiles fade in with a 40 ms stagger the first time they appear; hover lifts a tile by 2 px. Nothing loops.

**Signature move:** each tile proves its claim with something real: a number, a cropped screenshot, a tiny working control.

**Avoid:** random tile sizes with no hierarchy, walls of text-only tiles, more than nine tiles in one grid, uneven gaps, an arrangement that only makes sense on a wide screen.
