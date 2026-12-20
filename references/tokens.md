# Tokens

Name tokens by role, not by value: `--accent`, not `--blue-600`. A taste swap then changes only this block.

```css
:root {
  /* colour roles */
  --bg: #ffffff;          /* page */
  --surface: #f5f6f8;     /* cards, panels */
  --ink: #16181d;         /* main text */
  --ink-2: #4a4f5c;       /* secondary text, still 4.5:1 on --bg */
  --line: #dde0e6;        /* borders, dividers */
  --accent: #2456d6;      /* primary action, links, focus */
  --on-accent: #ffffff;   /* text on --accent */
  --danger: #c42b2b;
  --ok: #1f7a46;

  /* type */
  --font-text: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-display: var(--font-text);
  --font-mono: ui-monospace, Menlo, Consolas, monospace;
  --step-0: 1rem;         /* body, never below 16px */
  --step-1: 1.25rem;
  --step-2: 1.6rem;
  --step-3: clamp(2rem, 6vw, 3.2rem);
  --leading: 1.5;

  /* space: one scale, multiples of 4 */
  --s1: 4px; --s2: 8px; --s3: 12px; --s4: 16px; --s5: 24px; --s6: 32px; --s7: 48px; --s8: 72px;

  /* shape */
  --radius: 8px;
  --border: 1px;
  --shadow: 0 1px 2px rgb(0 0 0 / .06), 0 4px 12px rgb(0 0 0 / .06);

  /* motion */
  --fast: 120ms;
  --base: 220ms;
  --ease: cubic-bezier(.2, .7, .2, 1);

  /* layout */
  --measure: 68ch;
  --tap: 44px;
}

@media (prefers-reduced-motion: reduce) {
  :root { --fast: 0ms; --base: 0ms; }
}
```

Rules of thumb:

- At most one accent colour that means "act here". A second strong colour is for status only.
- Check every text/background pair you defined. `--ink-2` is the one that usually fails.
- Dark themes: do not invert. Lift surfaces slightly lighter than the background, keep text off pure white (around #ececec) and lower saturation of the accent.
- Pick 3 or 4 type sizes and live with them. If you need a fifth, a hierarchy problem is hiding somewhere.
