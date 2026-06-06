# Design System Skill for AI Coding Agents

A packaged design system that teaches AI coding agents (Cursor, Claude Code, Copilot, etc.) to produce on-brand UI prototypes on the first try.

## The idea

AI agents write better front-end code when they can reference real design tokens and layout patterns — not just prose descriptions. This skill packages a production design system as:

1. **CSS tokens** — every color, font size, spacing step, shadow, and radius as custom properties
2. **Golden recipe HTML files** — 5 layout patterns extracted from a production app, each self-contained and openable in a browser
3. **Screenshots** (user-supplied) — real app screenshots for visual cross-referencing

When an agent reads this skill, it produces output that uses correct tokens, follows established layout patterns, and matches the real app's look and feel.

## Quick start

### 1. Install

Copy this folder into your project's AI skill directory:

```bash
# For Cursor
cp -r design-system-skill/ your-project/.cursor/skills/design-system/

# For Claude Code
cp -r design-system-skill/ your-project/.claude/skills/design-system/
```

### 2. Add screenshots (highly recommended)

The `screenshots/` folder ships empty. **Populating it is the single biggest accuracy boost.**

**Manual:** Navigate your app, screenshot each key page, save as `01-dashboard.png`, `02-listing.png`, etc.

**Automated:** Ask your AI agent:
> "Use Playwright to navigate to [app URL], walk through the main user flows, and save a screenshot of each page to `screenshots/` in this skill folder."

After adding screenshots, update the reference table in `SKILL.md` so the agent knows what each file shows.

### 3. Use it

Ask your agent to build something:

> "Prototype a new fleet health dashboard"

The agent will read `SKILL.md`, pick the closest recipe, reference your tokens, and produce on-brand output.

## What's included

```
├── SKILL.md                           # Skill instructions + token reference tables
├── tokens.css                         # All design tokens as CSS custom properties
├── recipes/
│   ├── dashboard.html                 # Metrics overview + quick actions
│   ├── listing.html                   # Filterable entity card list
│   ├── wizard.html                    # Multi-step creation flow with stepper
│   ├── detail.html                    # Sidebar list + detail split view
│   └── form.html                      # Form editor with overview rail
├── screenshots/                       # Add your own app screenshots here
│   └── .gitkeep
├── preview.html                       # Visual catalog of all tokens + status tags
└── example-output/
    └── fleet-health-dashboard.html    # Example page built using this skill
```

## Adapting for your own design system

1. **Replace `tokens.css`** — swap in your own brand colors, font stack, spacing scale, and shadows
2. **Rebuild the recipes** — for each layout pattern in your app, create a self-contained HTML file that uses `var(--token)` references from your `tokens.css`
3. **Update `SKILL.md`** — adjust the token quick-reference tables and recipe index to match your files
4. **Add screenshots** — capture your app's key pages and update the screenshot reference table

The recipe-based approach works because AI agents replicate code structure better than they interpret prose descriptions or screenshots alone. Screenshots add visual grounding; recipes provide the structural blueprint.

## Example output

Open `example-output/fleet-health-dashboard.html` in a browser to see what this skill produces — a KPI dashboard with metric cards, a data table, sparkline trends, and status tags, all built using the design system tokens.

## Why this approach works

| Approach | Agent accuracy | Maintenance |
|----------|---------------|-------------|
| Prose descriptions ("use 12px radius, blue primary...") | Low | High — drifts silently |
| Screenshots only | Medium | Medium — PNGs aren't diffable |
| **Tokens + recipe HTML + screenshots** | **High** | **Low — HTML is diffable, tokens are single-source** |

The key insight: agents are better at adapting existing code than generating from descriptions. Give them working HTML with token references and they'll produce consistent, on-brand output.
