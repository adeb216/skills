---
name: design-system-skill
description: >-
  Design system tokens, layout recipes, and reference screenshots for an
  enterprise fleet operations platform. Use when building new pages, features,
  prototypes, components, or UI mockups; when picking colors, typography,
  spacing, shadows, or border-radius; when rendering status tags or
  state-driven UI; or when asked for a "new page", "prototype", "rollout UI",
  "approval modal", or "design tokens".
---

# FleetOps Design System

Tokens + golden reference prototypes for a fleet operations platform. Copy this folder to any project's `.cursor/skills/` or `.claude/skills/` to share with a team.

## Files in this skill

- `tokens.css` — all design tokens as CSS custom properties (colors, type, spacing, elevation, shape)
- `recipes/*.html` — 5 golden reference prototypes, one per layout pattern (open in a browser to verify)
- `screenshots/` — add your own app screenshots here (see setup instructions below)
- `preview.html` — browsable catalog of all tokens and status tags
- `SKILL.md` — this file

## Screenshots setup (highly recommended)

**Adding screenshots of your live app dramatically improves output accuracy.** The `screenshots/` folder ships empty — populate it before first use.

### Why this matters

AI agents produce better code when they can visually reference the real app's layout, spacing, and component placement. Without screenshots, agents rely solely on the recipe HTML and token values. With screenshots, they can cross-reference their output against the actual production UI.

### How to add screenshots

**Option A — Manual capture:**
1. Navigate through your app's key pages
2. Take a screenshot of each major surface (dashboard, listing, detail, wizard, form)
3. Save as numbered PNGs into `screenshots/` using the naming convention below

**Option B — Automated via Playwright:**
Ask your AI agent:
> "Use Playwright to navigate to [your app URL], walk through the main user flows (dashboard, listing, detail, create wizard, form editor), and save a screenshot of each page to `screenshots/` in this skill folder."

This works with both Playwright MCP and `npx playwright` scripts. The agent will navigate, wait for content, and capture each page automatically.

### Naming convention

Use `NN-surface-name.png` format:

```
screenshots/
├── 01-dashboard.png
├── 02-rollouts-list.png
├── 03-rollout-detail.png
├── 04-create-wizard-step1.png
├── 05-create-wizard-step2.png
├── 06-packages-detail.png
├── 07-approval-modal.png
├── 08-form-editor.png
└── ...
```

### After adding screenshots

Update this table so the agent knows what each screenshot shows:

| File | Surface | Key patterns |
|------|---------|-------------|
| `screenshots/01-dashboard.png` | Dashboard | *(describe what's visible)* |
| `screenshots/02-listing.png` | Entity listing | *(describe what's visible)* |
| *(add rows as needed)* | | |

## How to use this skill

When asked to prototype or build a page:

1. **View the relevant screenshots first** (if populated). Study layout, spacing, colors, and component placement thoroughly before writing any code.
2. If there is ANY ambiguity about which screens to mimic, **ask the user for clarification before proceeding.**
3. Identify which recipe is closest (dashboard, listing, wizard, detail, form)
4. **Read that recipe file** — it is the structural source of truth for code
5. Adapt the structure, swapping in real content/data
6. Use `tokens.css` for all colors, spacing, shadows, radii — never hardcode hex values

## Token quick reference

### Brand

| Token | Hex | Use |
|---|---|---|
| `--color-brand` | #0071DC | Primary actions, links, active states |
| `--color-brand-dark` | #004F9A | Selected menu items, dark CTAs |
| `--color-brand-minimum` | #E6F1FC | Selected backgrounds, light blue |

### Neutrals

| Token | Hex | Use |
|---|---|---|
| `--color-text-primary` | #2E2F32 | Body text |
| `--color-text-secondary` | #46474A | Secondary text |
| `--color-text-subtle` | #74767C | Muted text |
| `--color-border` | #E3E4E5 | Universal border/divider |
| `--color-surface` | #FFFFFF | Cards, panels |
| `--color-surface-page` | #F5F6F7 | Page background |
| `--color-surface-muted` | #F8F8F8 | Subtle surfaces |

### Status (bg / fg / border triplets)

| Status | Tokens prefix | Maps to |
|---|---|---|
| Success | `--color-status-success-*` | completed, certified, successful |
| Error | `--color-status-error-*` | failed, cancelled, uncertified |
| Info | `--color-status-info-*` | active, in_progress, stable |
| Pending | `--color-status-pending-*` | scheduled, queued, pending |
| Pending approval | `--color-status-pending-approval-*` | pending_approval (teal) |
| Paused | `--color-status-paused-*` | paused, suspended (purple) |
| Superseded | `--color-status-superseded-*` | superseded, paused tags (amber) |

## Status tag pattern

This is the most critical UI pattern. Use status tokens to render tags consistently.

```html
<span style="
  background: var(--color-status-info-bg);
  color: var(--color-status-info-fg);
  box-shadow: inset 0 0 0 1px var(--color-status-info-border);
  padding: 2px 10px;
  border-radius: var(--radius-xs);
  font-size: var(--font-size-caption);
  font-weight: var(--font-weight-semibold);
  font-family: var(--font-family-mono);
">
  STABLE
</span>
```

Status keys (snake_case): `stable`, `certified`, `uncertified`, `scheduled`, `pending`, `pending_approval`, `queued`, `active`, `in_progress`, `paused`, `superseded`, `successful`, `completed`, `cancelled`, `failed`, `default`.

## Layout rules

- Desktop only — no responsive breakpoints, 250px fixed sidebar
- Page title: `font-size: 1.5rem`, `font-weight: 700`, `line-height: 36px`
- Cards: `border-radius: var(--radius-md)` (12px), `box-shadow: var(--shadow-card)`
- Every border/divider: `var(--color-border)` (#E3E4E5)
- Inputs: `border-radius: var(--radius-sm)` (8px)
- Version badges: `font-family: var(--font-family-mono)`, pill-shaped with border

## Recipe index

| Recipe file | Use when | Example pages |
|---|---|---|
| `recipes/dashboard.html` | Overview with metrics + quick actions | Dashboard |
| `recipes/listing.html` | Collection of entities with filters | Rollouts, Approvals, Rollout Plans |
| `recipes/wizard.html` | Multi-step creation flow with stepper | Create Rollout (5 steps) |
| `recipes/detail.html` | Sidebar list + detail panel with tabs | Packages, Endpoints |
| `recipes/form.html` | Editing a complex entity with overview rail | Edit Rollout Plan, Create Rollout Plan |

## Category accents

Six colors differentiating entity categories. Used for 4px left-border stripes on cards.

| Type | Accent | BG |
|---|---|---|
| Rollout Plan | `--color-category-rollout-plan` (#004F9A) | `--color-category-rollout-plan-bg` |
| Stage Progression | `--color-category-stage-progression` (#004D5F) | `--color-category-stage-progression-bg` |
| Prod Release | `--color-category-prod-release` (#7A1A56) | `--color-category-prod-release-bg` |
| Package Cert | `--color-category-package-cert` (#962300) | `--color-category-package-cert-bg` |
| Stable Designation | `--color-category-stable-designation` (#3B1E4C) | `--color-category-stable-designation-bg` |
| General | `--color-category-general` (#000) | `--color-category-general-bg` |
