# Hand-drawn doodle

*Sketchbook margins*

**Feel:** notes in a school notebook. Informal, human and unfinished on purpose.

**Good for:** education, workshops, brainstorming tools, personal blogs, explainers, early products asking for feedback.

**Type**
- Headings: `"Segoe Print", "Bradley Hand", "Chalkboard SE", "Comic Sans MS", cursive`, short headings only.
- Text: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Forms and long text never use the handwriting stack.

**Colour** (ballpoint, highlighter, red pen)
```css
--bg: #fdfcf7; --surface: #ffffff; --ink: #1f2a44; --ink-2: #4c5672; --line: #1f2a44;
--accent: #1d63c4; --on-accent: #ffffff; --marker: #ffe066; --red-pen: #c93d35;
```
A faint square grid or ruled lines on the page background, made with a repeating CSS gradient.

**Layout:** one notebook-like column with notes in the margin and hand-drawn arrows pointing at what matters; side content on sticky-note cards.

**Shape:** wobbly outlines from hand-drawn SVG paths or an uneven `border-radius` (e.g. `255px 15px 225px 15px / 15px 225px 15px 255px`), highlighter strokes behind key words, circled words.

**Motion:** lines draw themselves once (`stroke-dashoffset`), a small wiggle on hover.

**Signature move:** the circled word. One key word is circled or underlined by hand, with an arrow to a short note in the margin.

**Avoid:** handwriting fonts for body text or form fields, a doodle on every element, wobbly inputs that no longer look clickable, stock corporate icons.

*Source: the design system "doodle" in [open-design](https://github.com/nexu-io/open-design) by nexu-io, Apache-2.0. Rewritten in our own words with our own tokens.*
