# Terminal

*Console and code*

**Feel:** a hacker's console. Direct, honest, a bit retro, made for people who live in the shell.

**Good for:** developer tools, CLIs with a website, status pages, logs, AI agent dashboards.

**Type**
- Everything: `ui-monospace, "SF Mono", "JetBrains Mono", "Cascadia Code", Menlo, Consolas, monospace`.
- Hierarchy through brightness and brackets, not size: `[ OK ]`, `>`, `#`, `--flag`.

**Colour** (pick one phosphor)
```css
--bg: #0b0f0c; --surface: #111812; --ink: #c8f5d2; --ink-2: #7fae8a; --line: #24352a;
--accent: #4cff7a; --on-accent: #0b0f0c; --warn: #ffb02e; --danger: #ff5c57;
```
Amber variant: --ink #ffd9a0, --accent #ffb02e. A light "paper terminal" variant uses black on #f4f1e8.

**Layout:** one column of fixed width (80-100 characters), sections stacked like command output, the most useful command first.

**Shape:** character grid alignment, box-drawing borders (or 1 px lines), no radius, a blinking block cursor in one place only, commands in copyable blocks with a prompt sign.

**Motion:** typing out short lines, a cursor blink, instant state changes. Never slow typewriter effects for content people need to read.

**Signature move:** the real command. Show what to type and what comes back, copyable in one click.

**Avoid:** scanline overlays that hurt readability, neon glow on body text, fake hacker jargon, green on black for long paragraphs.
