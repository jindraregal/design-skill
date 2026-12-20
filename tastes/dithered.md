# Dithered 1-bit

*Two colours, every shade*

**Feel:** an early desktop computer or an e-ink screen. Graphic, calm and nostalgic; all shading is made of dots.

**Good for:** personal sites, writing tools, zines, indie software, retro games, low-power and offline-first apps.

**Type**
- Headings: `ui-monospace, "SF Mono", Menlo, Consolas, monospace`, bold.
- Text: `"Charter", "Bitstream Charter", Georgia, serif` or `system-ui`, always in solid ink.

**Colour** (two values only)
```css
--bg: #f2f0e8; --surface: #f2f0e8; --ink: #111111; --ink-2: #111111; --line: #111111;
--accent: #111111; --on-accent: #f2f0e8;
```
There is no grey. Secondary text is smaller or italic instead of lighter, and greys in pictures and fills come from dot patterns (checkerboard, ordered dither). One spot colour is allowed for a single alert.

**Layout:** framed windows with title bars, a menu bar along the top, content in panes. Dense but orderly.

**Shape:** 1-2 px black borders, square corners, a solid 2 px offset shadow, images pre-processed into 1-bit dither and shown with `image-rendering: pixelated`.

**Motion:** instant. Selected and pressed states invert the colours; a selection gets a dotted marching outline.

**Signature move:** the dithered photo. A real picture turned into black dots, crisp at any size and of a piece with the type.

**Avoid:** dither patterns behind text, smooth greys, scaling dithered images by fractions (moire), full-colour photos.

*Source: the design system "dithered" in [open-design](https://github.com/nexu-io/open-design) by nexu-io, Apache-2.0. Rewritten in our own words with our own tokens.*
