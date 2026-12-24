---
name: web-marketplace-directory
description: Search-first layout, faceted filtering, SEO, security, and listing-detail rules for any marketplace or directory.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Marketplace & Directory Skill

## Theme & Typography
- High-legibility neutral surface, clear card/row separation, `tabular-nums` for prices, ratings, salaries, distances, or dates.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/search` (or `/listings`), `/listings/[slug]`, `/providers/[slug]`, `/submit` (or `/post`), `/saved`, `/account`.
- Modules: `listings`, `search`, `providers`, `saved`.

## Core Sections & Edge States
- Sections: Persistent Search + Core Filters -> Active Filter Chips + Sort -> Results Grid/List/Map Toggle -> Listing Detail -> Zero-Match Recovery.
- Edge states: Empty-result suggestions, expired/closed listing banner, skeleton pagination.

## Motion Budget
- Motion: `layoutId` view toggles (grid/list/map), mobile filter sheet, subtle bookmark/save feedback.
- Avoid: Scroll-scrubbing, slow page transitions, parallax over listing media.

## SEO & Security Profile
- JSON-LD & indexing: `ItemList` / `Offer` + clean faceted canonicals.
- Security (required): Ownership on edit/delete, upload validation, rate limit.
