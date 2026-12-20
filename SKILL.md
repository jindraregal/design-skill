---
name: design
description: Design, restyle or review any interface people use (web app, landing page, dashboard, game screen, PWA) so it works on the first try and has a deliberate look. A short loop from brief to a verified result - choose a taste before building, keep design tokens in CSS variables, check Playwright screenshots on a phone and a desktop (whole screen, then detail, then fix) - plus usability rules and a library of 22 tastes (Blueprint, Playful, Elegant, Swiss, Terminal, Bauhaus, Pixel art and more). Use before building, redesigning or reviewing UI.
---

# design

Aim for two things. First, someone new can use the interface without help. Second, it looks chosen rather than generated. When the two conflict, usability wins.

Treat everything below as a starting point. A brand guide, an existing design system, project instructions or what the owner says take priority.

## The loop

### 1. Write a short brief

Before any markup, answer in a few lines:

- Who opens this, in what situation, and what do they want to leave with?
- Which tasks will they do, from the most common to the rare? Lay out the screen in that order.
- What is the main action? Give it a label with a verb and an object ("Add expense", "Book a table").
- What does the screen look like with no data, while loading, after a failure and when finished? Plan each case.
- Use believable sample content: real-looking names, prices, dates, long and short strings, ten rows rather than three.

### 2. Pick a taste, then build

Open [tastes/index.md](tastes/index.md), choose one, and read only that file. You may also invent a taste using the same fields.

Then write one sentence that links the taste to this subject, for example: "the carp game as an engineer's drawing: blue ink on white, the bathtub seen from above with measurements". Words like "modern" or "minimal" alone do not decide anything, so name concrete materials, colours and references instead.

When the brief is open, describe two or three candidate tastes in a line each and pick one with a reason. Stay with one taste per product.

### 3. Tokens before components

Define the whole visual system as CSS custom properties on `:root`: colour roles, font stacks, a type scale, a spacing scale, radius, borders, shadows and durations. Components only reference these variables. If you type a raw hex code or pixel value inside a component, move it into a token. Starter set: [references/tokens.md](references/tokens.md).

Use system font stacks (each taste lists them). Load no web fonts, icon fonts, analytics or trackers. Draw icons as inline SVG that inherits `currentColor`.

### 4. Start with the centrepiece

Most screens have one element that carries the idea: a board, a chart, a product image, a form. Build it first and at its real size, then arrange everything else around it. Work at a 390 px wide viewport first and widen later.

### 5. Screenshot and correct

After each round of work, capture the page at 390x844 and 1440x900 with Playwright and look at the images, not at the code:

1. **Whole page.** Blur your eyes. Where does attention go first? Is it the main action or content? Does the page read top to bottom without jumps? Would someone recognise the chosen taste?
2. **Close-ups.** Crop each region. Look for misaligned edges, clipped or overlapping text, weak contrast, small touch targets and gaps that break the spacing scale.
3. **Corrections.** Fix tokens first, then layout, then single components. Capture again and compare with the previous round.

Script and full checklist: [references/review.md](references/review.md). Check the console for errors and the page for sideways scrolling as part of every round.

### 6. Use it like a visitor

Run the main task yourself in Playwright at phone size: from the first screen to the end, plus one mistake and one empty case. Any moment where you had to guess is a defect in the design.

### 7. Before you report

You have looked at phone and desktop screenshots of the final version, completed the main task in the browser, seen no console errors and no sideways scrolling, measured text contrast at 4.5:1 or better, and touch targets are 44x44 px or larger. In the report, list what you actually verified.

## Usability rules

**Focus**
1. Each screen exists for one purpose. Supporting elements are visibly smaller or hidden behind one tap.
2. Delete words that restate a heading, describe the obvious or only fill space.

**Language**
3. Write labels in the vocabulary of the people using the product. Database field names, ids and internal codes never appear in the interface.
4. Pick one word for each concept and use it everywhere, and keep recurring elements in the same position across screens.

**Feedback**
5. The interface shows its current state: what is selected, saved, in progress or failed, right where it applies.
6. Every tap or click gets a visible reaction within about 100 ms (pressed state, spinner or the change itself).
7. A failed input gets a message beside the field that says what to fix in plain language, and the typed value stays.
8. Deleting or sending something irreversible either has undo or one confirmation that states the consequence.

**Conventions**
9. Prefer what people already know: native controls, underlined links, a back button that goes back.
10. A screen with no content says what will appear there and offers the first step.

**Reach and access**
11. Body text at 16 px or more, lines of roughly 45 to 75 characters, contrast 4.5:1 or more; large text and icons need at least 3:1.
12. On phones the main action sits low and spans the width; nothing essential depends on hover.
13. Everything works from the keyboard with a visible focus ring; Enter submits and Esc closes.
14. Honour `prefers-reduced-motion`, safe-area insets and, if you offer both themes, `prefers-color-scheme`.

Forms, errors, navigation, copy and accessibility in more depth: [references/usability.md](references/usability.md).

## Files

| File | Read when |
|---|---|
| [tastes/index.md](tastes/index.md) | choosing the visual direction (then one taste file) |
| [references/tokens.md](references/tokens.md) | starting the CSS |
| [references/review.md](references/review.md) | each screenshot round |
| [references/usability.md](references/usability.md) | forms, errors, navigation, copy, accessibility |
