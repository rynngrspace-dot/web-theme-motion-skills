---
name: web-company-profile
description: Architecture, trust sections, SEO, and restrained motion rules for company profiles and agencies in Next.js App Router.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Company Profile Skill

## Theme & Typography
- Architectural grid, restrained brand accent, authoritative serif or geometric sans.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/about`, `/services`, `/work` (or `/cases/[slug]`), `/contact`, `/privacy`, `/terms`.
- Modules: `cases`, `services`, `inquiry`.

## Core Sections & Edge States
- Sections: Positioning Hero -> Verifiable Metrics/Clients -> Capabilities & Scope -> Process/Timeline/SLA -> Case Proof -> Direct Inquiry & Office Info.
- Edge states: Form validation, response-time expectations, 404/error recovery.

## Motion Budget
- Lenis + GSAP: Hairline dividers, subtle section reveals, anchor navigation.
- Motion: Filter tabs on case archive, inquiry confirmation state.

## SEO & Security Profile
- JSON-LD & indexing: `Organization` + `LocalBusiness`.
- Security (optional): Rate-limit contact form, Zod validation.
