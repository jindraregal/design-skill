# Usability details

## Structure and navigation

- Order sections by how often people need them, not by how the data is stored.
- Navigation with up to 5 items on a phone: bottom tab bar. More: a short list plus "More".
- Keep a person's place: the URL holds the current view, filters and selection, so reload and back work.
- Name each page by what the person gets there, and show that name as the page heading.
- Depth costs. Two taps to anything frequent; deeper only for rare settings.

## Forms

- Ask only what you need now. Every field must earn its place.
- One column. Labels sit above fields and stay visible; placeholder text disappears on typing, so it cannot replace a label.
- Use the right input type and `autocomplete` so phones show the right keyboard and can fill it in.
- Group related fields under a short heading; mark the optional ones, not the required ones.
- Validate when the person leaves a field or submits, not on every keystroke. Put the message under the field.
- The submit button says what will happen ("Create account"), stays visible, and shows progress while sending.

## Feedback and errors

- After an action, show the result where the person is looking: the row changes, a short toast confirms, the counter updates.
- Error messages: what went wrong, in the person's words, and the next step. Never only a code.
- Network failure: keep the input, offer "Try again", tell them nothing was lost if that is true.
- Long tasks: show progress with a real number when you have one; otherwise say what is happening.

## Empty, loading, offline

- Empty: one sentence on what goes here, one button to start. An illustration only if it helps.
- Loading: skeletons in the shape of the real content for waits over ~300 ms; nothing for shorter waits.
- Offline (PWA): say so calmly, show the cached data with its age, queue changes and say they are queued.

## Copy

- Short words, active voice, sentence case.
- Front-load: the key word first in headings, buttons and list items.
- Numbers as numerals, with units. Dates the way the audience writes them.
- Pick one word for each concept and use it everywhere in the product.

## Accessibility

- Semantic HTML first: `button` for actions, `a` for navigation, headings in order, `label` tied to inputs.
- Visible focus style on everything interactive; never `outline: none` without a replacement.
- Colour is never the only signal: add an icon, text or pattern.
- Images that carry meaning have `alt`; decorative ones have `alt=""`.
- Test with zoom at 200% and with the keyboard alone.

## Phones

- Design at 390 px first. Check 360 px for squeeze and 430 px for gaps.
- Primary action within thumb reach; sticky bottom bar for long forms.
- Respect `env(safe-area-inset-*)` for notches and the home indicator.
- No hover-only information. Long-press is a bonus, not the only way.
- Prevent zoom-on-focus by keeping input text at 16 px.
