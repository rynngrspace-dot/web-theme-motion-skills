---
name: web-institutional-portal
description: Accessibility-first information architecture, public records, SEO, and restrained motion for institutional and public portals.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Institutional, Civic & Nonprofit Skill

## Theme & Typography
- High-contrast WCAG AA/AAA palette, unmistakable hierarchy, legible type scale for diverse age groups and multilingual audiences.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/about`, `/programs`, `/announcements`, `/documents`, `/contact`, `/accessibility`, `/privacy`.
- Modules: `programs`, `announcements`, `documents`.

## Core Sections & Edge States
- Sections: Mission & Urgent Notice Banner -> Quick Access -> Deadlines & Announcements -> Transparency/Downloadable Records -> Leadership/Directory -> Contact/Office Hours.
- Edge states: Printable layouts, clear form error summaries, explicit external-link/PDF indicators.

## Motion Budget
- CSS / Tailwind + minimal Motion: Strict `prefers-reduced-motion` compliance; clean accordions, accessible focus rings, simple mobile menu drawer.
- Avoid: Lenis scroll hijacking, clipped/hidden text reveals, auto-playing carousels.

## SEO & Security Profile
- JSON-LD & indexing: `GovernmentOrganization` / `EducationalOrganization` + accessible PDFs.
- Security (optional): Strict form validation, CSP headers, audit logs.
