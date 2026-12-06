# Project Context for AI Agents

## Overview

Personal homepage for **matiasbertuccio.dev.ar** — a minimalist, single-page static site built with semantic HTML5, inline CSS, and vanilla JavaScript. No frameworks, no build tools, no external files.

## Structure

```text
.
├── index.html
├── assets/
│   └── avatar.jpeg
└── AGENTS.md
```

Keep the tree minimal. Do not add files or directories unless authorized.

## Stack & Rules

- All CSS lives inside `<style>` in `index.html`; all JS lives inside `<script>` in `index.html`.
- No external CSS/JS files, frameworks, libraries, or build steps.
- Compatible with static hosting (GitHub Pages).
- Never invent personal data, experience, or credentials.

## Design

- **Layout:** Single centered column (`max-width: 48rem`), responsive across mobile, tablet, and desktop.
- **Typography:** `Inter` throughout, with `1px solid` dividers and subtle tag pills.
- **Navigation:** Fixed top bar using `var(--bg)` with no border or shadow (`Matias Bertuccio` on the left; `About`, `Work`, `Experience`, `Contact` on the right).
- **Hero:** Full viewport (`min-height: 100vh`).
- **Back-to-top:** Centered bottom button with `backdrop-filter: blur(12px)`.
- **Theme:** CSS variables (`--bg`, `--text-main`, `--text-body`, `--text-muted`, `--border`, `--tag-bg`) with `color-scheme: light dark` and `@media (prefers-color-scheme: dark)`.

## Sections

- **Hero (`#top`):** Avatar, `Matias Bertuccio`, and Back-End Developer intro.
- **About (`#about`):** Education (IFTS N° 4, GPA 8,39, legalized degree), languages, and technical interests.
- **Work (`#work`):** Projects, descriptions, and tech tags.
- **Experience (`#experience`):** Roles, responsibilities, and tech tags.
- **Contact (`#contact`):** LinkedIn, GitHub, Email, and CV.
- **Footer:** `© 2026 Matias Bertuccio — Buenos Aires, Argentina`.

## Workflow & Conventions

- Keep `scroll-margin-top: 5.5rem` on navigation-linked sections.
- Make small, scoped changes—one task at a time—without altering unrelated code or features.
- Keep JS simple, accessible, and non-intrusive.
- After each task: summarize changes, list modified files, note validations run and any open items, then stop.

## Git Policy

Repository and Git history belong strictly to the owner. Allowed: `git status`, `git log`, `git diff`, reading repo state, editing authorized files, and running validation commands. Prohibited: commits, amends, branches, rebases, merges, squashes, PRs, pushes, or changing Git history/config.
