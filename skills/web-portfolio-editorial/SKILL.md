---
name: web-portfolio-editorial
description: Swiss editorial and minimalist showcase patterns for creative portfolios and case-study archives.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Portfolio & Editorial Showcase Skill

## Theme & Typography
- Alabaster/ink (`#F7F5F0` / `#111110`) with one accent or quiet dark/light toggle; editorial serif + mono metadata.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/work/[slug]`, `/about`, `/contact`.
- Modules: `work`, `availability`, `contact`.

## Core Sections & Edge States
- Sections: Index/Hero -> Selected Plates -> Case Breakdown (Context, Constraints, Architecture, Outcome) -> Stack & Availability -> Contact.
- Edge states: Image aspect lock, reduced-motion instant reveals.

## Motion Budget
- Lenis + GSAP: `clip-path: inset()` plate wipes with subtle inner parallax.
- Motion: `SlotText` hover rolls, index filter `layoutId`, `AnimatePresence` dossier drawer.

## SEO & Security Profile
- JSON-LD & indexing: `Person` / `CreativeWork` + dynamic OG.
- Security (minimal): Sanitize contact form, no secrets in client.
