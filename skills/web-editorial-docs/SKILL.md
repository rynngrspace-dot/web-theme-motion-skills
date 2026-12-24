---
name: web-editorial-docs
description: Reading-first layout, navigation, SEO, and minimal motion patterns for blogs, publications, and technical documentation.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Editorial, Blog & Docs Skill

## Theme & Typography
- Reading canvas (`60-75ch` measure), quiet chrome, dedicated monospace for code blocks.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/[category]`, `/[slug]`, `/tags/[slug]`, `/search`, `/changelog`.
- Modules: `articles`, `search`, `toc`.

## Core Sections & Edge States
- Sections: Masthead/Search -> Featured & Index -> Reader (Metadata, TOC, Body, Callouts, Code Blocks) -> Prev/Next & Related Reads.
- Edge states: Empty search query, anchor offset compensation, print/selection cleanliness.

## Motion Budget
- CSS / Tailwind: Top reading progress bar, active TOC highlight, copy-code confirmation.
- Motion: Mobile TOC drawer, search command palette.

## SEO & Security Profile
- JSON-LD & indexing: `Article` / `TechArticle` + `BreadcrumbList` + `sitemap.ts`.
- Security (optional): Sanitize MDX/user comments if enabled.
