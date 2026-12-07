# Lunar Crew Safety

A single-file HTML and CSS presentation deck outlining an integrated engineering solution for long-duration lunar crew safety. Built with zero JavaScript and zero external frameworks, all layout, scroll-snapping, and styling live inside `index.html`.

## Overview

The presentation walks through a layered safety architecture across six full-viewport (`100vh`) slides:

1. **Solution Overview** — Scope of the integrated safety architecture covering dust mitigation, surface sensing, landing separation, materials selection, and storm sheltering.
2. **Target Hazard Profile** — Core lunar environmental threats: abrasive electrostatic dust, space radiation, micrometeoroids, and extreme terrain/thermal swings.
3. **Active Dust Defense (01–03)** — Electrodynamic Dust Shield (EDS), Lunar Dust level sensor and Effects on Surfaces (LDES), and SCALPSS plume-surface stereo cameras, each with expandable `<details>` technical evidence.
4. **Materials & Radiation Defense (04–05)** — DMEMS dust-tolerant materials testing and Artemis radiation storm sheltering strategies, with expandable technical evidence.
5. **Design Constraints — By the Numbers** — Key operating parameters including atmospheric/magnetic shielding (`0`), lunar EDS demonstration (`2025`), shadowed crater lows (`−203°C / −334°F`), and lunar night duration (`~14.8 days`).
6. **Layered Defense & Verification Plan** — System-level defense summary and a six-part barrier and validation matrix.

## Features

- **Pure HTML & CSS**: No JavaScript, CSS preprocessors, or runtime dependencies.
- **Scroll-Snap Deck**: Full-screen sections with CSS `scroll-snap-type` and a fixed top anchor navigation bar (`#slide-1` through `#slide-6`).
- **Native Disclosures**: Expandable `<details>` and `<summary>` technical evidence panels without scripting.
- **Accessible Dark Space Theme**: High-contrast deep navy canvas, slate cards, cyan and amber highlights, tabular numerals, and `prefers-reduced-motion` support.

## Usage

### Open Directly

Open `index.html` directly in any modern web browser—no build step is required.

### Local Development

```bash
npm install
npm run dev
```

### Production Build

```bash
npm run build
```

This outputs the static site to `dist/index.html`.

## Deploying to Vercel via GitHub

1. Push this repository to GitHub.
2. Import the repository in Vercel.
3. Vercel automatically detects `vercel.json`, runs `npm run build`, and serves the `dist` output directory.
