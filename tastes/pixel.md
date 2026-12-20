# Pixel art

*8-bit and blocky*

**Feel:** an arcade cabinet. Crisp and nostalgic; every edge is a step.

**Good for:** games and game jams, retro tools, playful developer projects, seasonal mini-games.

**Type**
- Headings: `"Courier New", ui-monospace, Menlo, Consolas, monospace`, bold, uppercase, letter-spacing 0.1em, or short titles drawn as pixel SVG.
- Text: `ui-monospace, Menlo, Consolas, monospace` at 16 px or more. A pixel web font only if it is self-hosted, and only for short labels.

**Colour** (a small fixed palette, as on an old console)
```css
--bg: #1b1d2e; --surface: #2c3a72; --ink: #f4f4f4; --ink-2: #b4bdd4; --line: #000000;
--accent: #ffd27a; --on-accent: #1b1d2e; --hp: #c0485e; --ok: #45c06b; --sky: #4aa8f0;
```
Pick at most sixteen colours and never blend between them.

**Layout:** everything snaps to a 4 px grid. Panels look like game dialog boxes, and a status bar (score, lives, level) runs along the top like a game HUD.

**Shape:** no radius; stepped corners made with `box-shadow` or `clip-path`; 4 px borders; `image-rendering: pixelated` on every sprite, scaled by whole numbers only.

**Motion:** frame by frame with `steps()` timing, two- to four-frame sprite loops, a blinking "press start", instant screen changes.

**Signature move:** the dialog box. Text appears a few letters at a time in a bordered box at the bottom, with a blinking arrow; a tap shows it all at once.

**Avoid:** blurry upscaled sprites, fractional scaling, smooth gradients, pixel fonts for long text, smooth vector icons next to pixel ones.

*Source: the style entry "Pixel Art" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder, MIT. Rewritten in our own words with our own tokens.*
