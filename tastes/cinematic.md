# Cinematic

*Dark, wide, full-bleed*

**Feel:** the first minute of a film. A dark room, a big picture and a few words that land.

**Good for:** products with strong visuals, hardware, film and games, travel, photographers, launches.

**Type**
- Display: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` at 600, very large (`clamp(2.5rem, 7vw, 6rem)`), tight.
- Subtitles may switch to an italic serif: `"Iowan Old Style", "Palatino Linotype", Georgia, serif`.
- Text: the sans stack at 400, light on dark.

**Colour** (near-black, colour comes from the pictures)
```css
--bg: #07080a; --surface: #111318; --ink: #f3f3f1; --ink-2: #a4a7ad;
--line: #24262c; --accent: #e8c27a; --on-accent: #07080a;
```
The interface stays dark and neutral so the images carry the colour. One warm accent marks the action.

**Layout:** full-bleed sections, each one screen tall with a single image or video and one line of text in the lower third. Text over a picture gets a dark gradient scrim. Details follow in a narrow column after the scenes.

**Shape:** no radius on media, small radius on buttons, widescreen crops (16:9 or 2.39:1), thin rules.

**Motion:** slow cross-fades and a gentle push-in on images (6-10 s); video autoplays muted with a poster frame, a pause button and a still fallback under reduced motion.

**Signature move:** the scene cut. Each scroll step replaces the whole screen, like a cut between shots.

**Avoid:** scroll-jacking, text over busy parts of a picture, sound that starts on its own, heavy video on mobile data, grey on black below 4.5:1.
