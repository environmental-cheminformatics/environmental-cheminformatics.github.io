# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is the GitHub Pages site for **Environmental Cheminformatics** (`environmental-cheminformatics.github.io`) — an organization that applies cheminformatics tools to environmental and human-health problems, helping companies lacking in-house cheminformatics expertise automate and solve their challenges.

The site is built with **Astro** (static output) and deployed to GitHub Pages via GitHub Actions.

## Commands

```bash
npm install        # install dependencies (first time / after pulling)
npm run dev        # dev server at http://localhost:4321 with hot reload
npm run build      # production build → dist/
npm run preview    # preview the dist/ build locally
```

## Deployment

Pushing to `main` triggers the GitHub Actions workflow at `.github/workflows/deploy.yml`, which builds with `withastro/action` and deploys via `actions/deploy-pages`. **GitHub Pages source must be set to "GitHub Actions"** in repo Settings → Pages (not "Deploy from branch").

## Architecture

```
src/
  layouts/Layout.astro      # HTML shell, global CSS vars, DM Sans font, scroll-reveal utility class
  components/
    Logo.astro              # brand SVG logo — props: variant ('dark'|'light'), size, iconOnly
    Navbar.astro            # fixed frosted-glass nav bar
    ToolCard.astro          # reusable tool card with icon, badge, title, description
  pages/
    index.astro             # landing page — hero, values, tools, research, CTA, footer
```

Astro is configured in `astro.config.mjs` with `site: 'https://environmental-cheminformatics.github.io'` and no `base` (org/user sites use root). No framework integration (React/Vue) is needed; all components are `.astro` files.

### Landing page sections

`index.astro` is structured as six full-width sections in order:

| Section | ID | Background | Purpose |
|---|---|---|---|
| Hero | — | `--navy` + dot grid | Headline, tagline, two CTAs |
| Values | `#about` | `--frost` | Three value-prop cards |
| Tools | `#tools` | white | Three `<ToolCard>` instances |
| Research strip | `#research` | `--navy` | Two-column text + logo |
| CTA | `#contact` | `--forest` | Contact / partnership prompt |
| Footer | — | `--navy` | Logo, tagline, copyright |

### Design patterns

**Hero background** — Two layered CSS backgrounds: a radial gradient glow at the top (`rgba(74,144,217,0.18)`) and a 28 × 28 px dot grid (`rgba(116,198,157,0.07)`), both over `--navy`. Do not replace this with a solid colour.

**Frosted-glass navbar** — Uses `backdrop-filter: blur(12px)` on a semi-transparent `rgba(27,42,74,0.88)` background. This requires the navbar to be `position: fixed` so the page scrolls beneath it.

**Scroll-reveal** — Global `.reveal` utility in `Layout.astro` sets `opacity: 0` and `translateY(28px)`. An `IntersectionObserver` script in `index.astro` adds `.visible` when elements enter the viewport, triggering the transition. Stagger delay classes `.reveal-delay-1/2/3` offset siblings by 0.1 s increments.

**Hero entrance animations** — Hero elements use `@keyframes fadeDown` with staggered `animation-delay` (0 s → 0.5 s) so content cascades in on load, separate from the scroll-reveal system.

## Brand identity

All UI work must follow the brand prototype at `environmental_cheminformatics_brand_prototype.html` (canonical reference). Below is the complete system extracted from it.

### Tagline
> Tools for a healthier planet

### Typography
- **Font**: `DM Sans` (weights 400, 500, 600) loaded from Google Fonts, fallback `system-ui, sans-serif`
- Import: `https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,600&display=swap` (use the `opsz` axis format — the old `wght`-only URL omits optical sizing)
- H1: 28px / weight 500 / color Navy / line-height 1.2
- H2: 18px / weight 500 / color Forest
- Body: 14px / color Text-secondary / line-height 1.7
- Label/tag: 11px / weight 500 / uppercase / letter-spacing 0.1em / color Cerulean

### Color system

| Token            | Hex       | Role              |
|------------------|-----------|-------------------|
| `--navy`         | `#1b2a4a` | Primary / text    |
| `--forest`       | `#2d6a4f` | Brand green       |
| `--leaf`         | `#74c69d` | Accent green      |
| `--cerulean`     | `#185fa5` | Data blue         |
| `--cerulean-light`| `#4a90d9`| Interactive blue  |
| `--frost`        | `#e8edf5` | Page background   |
| `--surface`      | `#f4f6fa` | Card / surface    |
| `--muted-navy`   | `#8aa4c8` | Subdued text      |
| `--text-primary` | `#1b2a4a` | Body headings     |
| `--text-secondary`| `#4a5568`| Body copy         |
| `--text-tertiary`| `#718096` | Captions / meta   |
| `--border`       | `rgba(0,0,0,0.09)` | Subtle dividers |

### Radius & spacing
- `--radius-md`: 8px (badges, small elements)
- `--radius-lg`: 12px (cards, nav bar, logo containers)

### Logo / icon mark
The logo is an SVG molecular/leaf hybrid: an organic drop path (representing a molecule + leaf) with circles at nodes connected by lines, representing a chemical graph. The SVG `viewBox` is `0 0 52 52`. Key stroke colors:
- Outer organic path: `--leaf` on dark bg, `--forest` on light bg
- Central atom ring: `--frost` / `--navy`
- Side atom rings + bonds: `--cerulean` / `--cerulean-light`

Always reproduce the logo as inline SVG (not an img tag) so it scales without a separate asset.

### Component patterns

**Navbar** — `background: --navy`, height 52px, `border-radius: --radius-lg`. Brand name in `--frost`, nav links in `--muted-navy`, CTA button in `--forest` with `--frost` text.

**Tool cards** — `background: --surface`, `border: 0.5px solid --border`, `border-radius: --radius-lg`, padding 20px. Icon box is 32×32px with `border-radius: 8px`. Badges use `badge-green` (`#e8f4ee` bg / `--forest` text) or `badge-blue` (`#e6f1fb` bg / `--cerulean` text).

**Section labels** — 11px / weight 500 / uppercase / letter-spacing 0.08em / `--text-tertiary`.

**Page title / category label** — 13px / weight 500 / uppercase / letter-spacing 0.1em / `--cerulean`.

### GitHub Pages + static files

Jekyll is **not required** by GitHub Pages — it is optional. Adding an empty `.nojekyll` file at the repo root bypasses Jekyll entirely and serves files as-is. We chose Astro + GitHub Actions instead, which means `.nojekyll` is not needed (the Actions workflow handles the build). The Pages source in repo Settings must be set to **GitHub Actions** (not "Deploy from branch") for the workflow to work.

### Dark vs light logo variants
- **Dark container** (`--navy` bg): wordmark uses `--frost` + `--leaf`, tag in `--muted-navy`
- **Light container** (`--surface` bg): wordmark uses `--navy` + `--forest`, tag in `--cerulean`
