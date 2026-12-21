# design

**design is a free, open-source Claude Code plugin (and plain Agent Skill) that makes your agent design interfaces like a careful designer: it picks a look before it builds, keeps every visual decision in CSS variables, and checks its own work with screenshots on a phone and a desktop before it says it is done.**

For anyone who asks Claude Code for a web page, app screen, dashboard or small game and wants a result that works on the first try and does not look like the default template. MIT licensed. No scripts to run, no network calls; it is instructions plus a library of looks.

## See it

The same Christmas mini-game, built from one spec by four agents, each told a different taste (Blueprint, Playful, Elegant, Illustrated): **[kapr.jindraregal.com/4](https://kapr.jindraregal.com/4/)**. Same rules and text, four very different games. The games were made with an earlier, private draft of these tastes; the tastes in this repo are written again from scratch, so your results will not match them exactly.

Why taste matters when an agent builds the page, and how the experiment went: [Taste is the default you forgot to change](https://jindraregal.com/blog/taste-is-the-default-you-forgot-to-change).

## Install

As a Claude Code plugin, from a shell:

```bash
claude plugin marketplace add jindraregal/design-skill
claude plugin install design@jindraregal
```

Inside Claude Code: `/plugin marketplace add jindraregal/design-skill`, then `/plugin install design@jindraregal`. The marketplace `jindraregal` is the same one that ships [analyse-bottleneck](https://github.com/jindraregal/analyse-bottleneck); if you already added it, just run the install line.

As a plain Agent Skill (Claude Code, Codex, Cursor and others that read `SKILL.md`):

```bash
npx skills add jindraregal/design-skill
```

Or copy this folder to `~/.claude/skills/design/`.

## Use

Ask in plain words: "design a landing page for my bakery", "restyle this dashboard, Swiss grid taste", "review the mobile layout of this page". The skill loads when the task is about UI.

## What you get

- **The loop** ([SKILL.md](SKILL.md)): brief with real content and every state, a taste chosen before building, tokens first, the signature piece built first, then screenshots read whole, in detail, and fixed; the main task walked through in the browser.
- **14 usability rules** and [details](references/usability.md) on forms, errors, empty states, navigation, copy, accessibility and phones.
- **22 tastes** ([tastes/](tastes/index.md)): Blueprint, Playful, Elegant, Illustrated warm, Quiet utility, Swiss grid, Editorial serif, Terminal, Brutalist, Soft paper, Control room, Risograph, Minimal, Gradient glow, Bento grid, Cinematic, Bauhaus, Memphis, Pixel art, Y2K chrome, Dithered 1-bit, Hand-drawn doodle. Each has system font stacks (no web font downloads), colour tokens, layout, shapes, motion, one signature move and a list of things to avoid.
- **A review script** ([references/review.md](references/review.md)): Python Playwright screenshots at 390x844 and 1440x900, console errors, horizontal overflow and small tap targets.

## Where the tastes come from

Sixteen tastes are written from scratch for this skill: Blueprint, Playful, Elegant, Illustrated warm, Quiet utility, Swiss grid, Editorial serif, Terminal, Brutalist, Soft paper, Control room, Risograph, Minimal, Gradient glow, Bento grid and Cinematic. Their names are common design terms that belong to no one; the text and tokens are our own.

Six tastes take their idea from open libraries of styles. Their text and tokens are rewritten for this skill and no files are copied, but the credit belongs to the sources:

| Taste | Source | Licence |
|---|---|---|
| Bauhaus | "Bauhaus" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder | MIT |
| Memphis | "Memphis Design" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT |
| Pixel art | "Pixel Art" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT |
| Y2K chrome | "Y2K Aesthetic" in [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT |
| Dithered 1-bit | "dithered" in [open-design](https://github.com/nexu-io/open-design) by nexu-io | Apache-2.0 |
| Hand-drawn doodle | "doodle" in [open-design](https://github.com/nexu-io/open-design) | Apache-2.0 |

Licence texts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Requirements

Nothing for the instructions. For the screenshot step, Playwright in the project (`pip install playwright && playwright install chromium`, or the Node version); the agent can also use a Playwright MCP server.

## Also by the author

- [analyse-bottleneck](https://github.com/jindraregal/analyse-bottleneck): where the time and quota of your Claude Code runs went.
- All skills: [skills.jindraregal.com](https://skills.jindraregal.com)

## License

MIT, see [LICENSE](LICENSE). Credits for the adapted tastes: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
