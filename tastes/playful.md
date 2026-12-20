# Playful

*Bright and bouncy*

**Feel:** a toy you want to press. Loud colour, chunky shapes, friendly and fast.

**Good for:** games, kids and family products, onboarding, consumer apps that should feel like fun rather than work.

**Type**
- Display: `ui-rounded, "SF Pro Rounded", "Nunito", "Arial Rounded MT Bold", system-ui, sans-serif`, heavy weight (800+), tight leading.
- Text: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.
- One highlighted word per heading may sit on a colour swatch or get a tilt.

**Colour** (saturated, with a dark ink to hold it together)
```css
--bg: #ff8cc6; --surface: #ffffff; --ink: #2b1245; --ink-2: #5a3d72;
--accent: #6ad13f; --accent-edge: #3a8f18; --pop-1: #ffc21a; --pop-2: #2f7df6; --pop-3: #ff7a1a;
```
The dark ink outlines and text keep contrast honest on bright fields.

**Layout:** big, chunky blocks stacked in one column on phones. The main action sits low, within thumb reach, and rewards appear centre stage.

**Shape:** big radii (20-34 px), pill buttons, thick 3 px outlines in the ink colour, a hard offset shadow under buttons (`0 6px 0 var(--accent-edge)`) that collapses when pressed. Stickers, badges, rounded icons.

**Motion:** springy. Buttons squash on press, rewards pop with overshoot (`cubic-bezier(.3, 1.6, .5, 1)`), confetti only for real wins. Keep it under 400 ms.

**Signature move:** the pressable button. Thick, raised, with a visible press-down; it makes the main action irresistible.

**Avoid:** emoji as icons, more than four bright colours at once, thin grey text, animating everything all the time, childish copy for adult tasks.
