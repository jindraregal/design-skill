# Risograph

*Two-ink print*

**Feel:** a zine fresh off a small press. Crafty, cheerful, slightly imperfect.

**Good for:** events, small shops, cultural projects, newsletters, seasonal promotions, community sites.

**Type**
- Headings: `"Cooper Black", "Rockwell", "Roboto Slab", "Courier New", Georgia, serif`, heavy and tight.
- Text: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

**Colour** (two inks and their overlap on off-white)
```css
--bg: #f5f0e6; --ink: #1d2a6b; --ink-2: #44507f; --accent: #ff4f7b; --overlap: #6a2f72; --yellow: #ffd23f;
```
Choose two inks (e.g. blue + fluorescent pink). Overlaps produce a third colour with `mix-blend-mode: multiply`.

**Layout:** a poster or zine spread: big headline blocks, cut-paper panels set at small angles, dates and prices stamped in circles.

**Shape:** halftone dots and grain (small inline SVG noise pattern), shapes slightly misregistered (offset 2-3 px in the second ink), cut-paper blocks, stamped circles for prices or dates.

**Motion:** small wobble on hover, a stamp landing for confirmations. Brief.

**Signature move:** the misprint. A headline or shape printed twice in two inks, slightly offset.

**Avoid:** more than three inks, photos at full colour, grain over body text, misregistration on small text (unreadable).
