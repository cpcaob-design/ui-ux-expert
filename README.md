# ui-ux-expert

A Claude skill that acts as a senior usability, UI and UX consultant. It checks apps and websites with a fixed method and returns a report with scores, findings and specific recommendations. The checks are based on Nielsen's heuristics, WCAG 2.2 AA, Apple HIG and Material Design, and also cover right-to-left interfaces.

## What it does

- **Audit** an existing product: a score for each area, findings by priority and a roadmap for fixes.
- **Build standard** before you build a screen or an app: colors, typography, components, states and acceptance criteria.
- **Re-check** after fixes: what was fixed, what is still open and a new score.

Reports are written in the language you write in.

## Install in Claude (web or desktop app)

1. Download [ui-ux-expert.zip](ui-ux-expert.zip). Do not extract it.
2. In Claude's settings, open the skills area (Customize, then Skills) and upload the file.
3. If you don't see that area, turn on code execution in the settings first.

## Install in Claude Code

Run these in a terminal, then start a new conversation:

```
claude plugin marketplace add cpcaob-design/ui-ux-expert
claude plugin install ui-ux-expert@ui-ux-expert
```

## Use

Ask in plain language and attach a link or screenshots. For example:

- "Run a usability audit of this website"
- "Write a UI/UX standard for a new task management app"
- "I fixed the findings, do a re-check"

## License

© 2026 cpcaob-design. Licensed under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/): you may use and share this skill with credit, but you may not distribute modified versions.
