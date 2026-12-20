# Bauhaus

*Circle, square, triangle*

**Feel:** a poster from a 1920s art school. Primary colours, plain geometry, form that follows the job.

**Good for:** design and architecture brands, education, cultural events, onboarding with character, posters and landing pages.

**Type**
- Headings: `"Futura", "Century Gothic", "Avenir Next", "Trebuchet MS", system-ui, sans-serif`, bold, all lowercase or all caps.
- Text: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

**Colour** (three primaries and black on warm white)
```css
--bg: #f1ede4; --surface: #ffffff; --ink: #141414; --ink-2: #4a4a4a; --line: #141414;
--red: #d12a1f; --blue: #1f4fbf; --yellow: #f2c230; --accent: #1f4fbf; --on-accent: #ffffff;
```
Yellow is for shapes and fills, never for text.

**Layout:** an asymmetric grid where large shapes (a circle, a quarter circle, a thick bar) build the composition and text sits in the spaces between them. One vertical or diagonal heading is allowed per page.

**Shape:** true circles and squares, square panels, fully round buttons, 2 px black borders, a hard 4 px offset shadow on the main button.

**Motion:** shapes slide in along straight lines or turn by 90 degrees; a pressed button drops into its shadow. Linear, short, mechanical.

**Signature move:** three shapes in red, blue and yellow form the hero, and the headline is aligned to their edges.

**Avoid:** gradients, soft shadows, a fourth colour, ornamental typefaces, long text set over shapes.

*Source: the style entry "Bauhaus" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder, MIT. Rewritten in our own words with our own tokens.*
