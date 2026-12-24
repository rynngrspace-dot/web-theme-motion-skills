---
name: web-motion-router
description: Global unslop and motion-ownership rules for Next.js App Router + Tailwind projects using Lenis, GSAP, and Motion.
depends_on:
  - web-engineering-core
---

# Web Motion Router

## Single-Owner Animation Rules
- **Lenis**: Global smooth scroll provider; bypass when `prefers-reduced-motion: reduce`.
- **GSAP + @gsap/react**: Scoped scroll choreography (`useGSAP`, `ScrollTrigger.update`, `gsap.ticker` with `lagSmoothing(0)`).
- **Motion (`motion/react`)**: State transitions (`layoutId`, `AnimatePresence`, sheets/drawers, micro-rolls).
- **CSS / Tailwind**: Baseline hover, focus rings, Server Component-safe transitions.

## Anti-Slop Guardrails
- Max 1 hero motion moment per viewport; keep primary CTAs still and clickable.
- Avoid default neon glows, everywhere-tilt cards, uniform bento grids, and scroll-jacking on dense UI.
- Animate `transform`, `opacity`, and targeted `clip-path` only; call `ScrollTrigger.refresh()` after font/layout shifts.
- Always include App Router resilience (`not-found.tsx`, `error.tsx`, `global-error.tsx`, `loading.tsx`, `sitemap.ts`, `robots.ts`).
