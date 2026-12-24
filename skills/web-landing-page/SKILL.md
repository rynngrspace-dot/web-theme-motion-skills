---
name: web-landing-page
description: Architecture, theme, sections, SEO, and motion budget for flagship product or campaign landing pages in Next.js App Router.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Landing Page Skill

## Theme & Typography
- High-contrast editorial or crisp dark hardware; expressive display + clean sans + mono metrics.
- Keep `app/layout.tsx` minimal; group route under `(marketing)`.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, optional `/pricing` (or anchor), `/privacy`, `/terms`.
- Modules: `lead-capture`, `pricing`, `faq`.

## Core Sections & Edge States
- Sections: Hero (1 value prop, 1 proof visual, 1 CTA) -> Credibility Strip -> Problem/Mechanism/Outcome -> Interactive Proof/Comparison -> FAQ -> Closing CTA -> Compact Footer.
- Edge states: Validation/submit feedback, offline/retry fallback.

## Motion Budget
- Lenis + GSAP: 1 controlled pin/scrub sequence or scrubbed SVG line draw.
- Motion: Accordion FAQ, modal/waitlist drawer, `layoutId` toggle.

## SEO & Security Profile
- JSON-LD & indexing: `FAQPage` + `Organization` + crisp OG.
- Security (optional): Rate-limit lead/waitlist forms, honeypot/turnstile, Zod validation.
