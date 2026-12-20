# Gradient glow

*Colour fields that drift*

**Feel:** dusk light through tinted glass. Optimistic and a little dreamy, with crisp content floating on top.

**Good for:** AI and software launches, creative tools, music, events, hero sections that need energy without illustration.

**Type**
- Display: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` at 700-800, letter-spacing -0.03em.
- Text: the same stack at 400.

**Colour** (dark ground, three blurred hues)
```css
--bg: #0f0b1e; --surface: rgb(255 255 255 / .06); --ink: #f4f2ff; --ink-2: #b9b3d6;
--line: rgb(255 255 255 / .14); --accent: #ffffff; --on-accent: #0f0b1e;
--g1: #7b5cff; --g2: #ff5fa2; --g3: #ffb35c;
```
The hues live only in the background, as two or three large blurred radial gradients. The button is plain white so it is the one solid thing on the page. Light variant: --bg #fbf9ff, pale blobs, dark ink.

**Layout:** a centred hero with a short headline over the glow; below the first screen the glow fades out and content moves into a calmer two- or three-column grid.

**Shape:** 12-16 px radii, translucent panels with a 1 px light border, pill buttons, a soft glow under the main card only. Add a faint noise layer to stop banding.

**Motion:** the blobs drift slowly (a 20-40 s loop) and stop under `prefers-reduced-motion`; interface changes take 150-200 ms.

**Signature move:** the glow sits behind the one thing that matters: the product shot, the prompt box or the main number.

**Avoid:** gradient text in paragraphs, rainbow everything, grey text on colour, a gradient on every button, visible colour banding.
