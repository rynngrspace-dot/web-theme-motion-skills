---
name: web-saas-dashboard
description: Dense workspace routing, security, and instant Motion micro-interactions for SaaS and multi-tenant apps.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# SaaS & Dashboard Skill

## Theme & Typography
- Neutral zinc/slate, high-contrast semantic states, compact UI sans + monospace IDs/timestamps.

## Routes & Feature Modules (`src/features/`)
- Routes: `/login`, `/register`, `/forgot-password`, `/onboarding`, `/app`, primary workspace routes, `/settings`, `/billing`.
- Modules: `auth`, `workspace`, `billing`, `settings`.

## Core Sections & Edge States
- Sections: Persistent Shell (Sidebar/Topbar/Command) -> KPI Strip -> Filterable Table/Canvas -> Detail Inspector -> Empty/Error/Permission States.
- Edge states: Skeleton loaders, access-denied banners, retryable mutations.

## Motion Budget
- Motion: Sub-200ms state cues, optimistic row updates, `AnimatePresence` toasts/dialogs.
- Avoid: Lenis smooth-scroll hijacking, decorative parallax, heavy scroll choreography.

## SEO & Security Profile
- JSON-LD & indexing: `noindex` on `/app`, public SEO only on marketing routes.
- Security (required): Strict session/ownership checks, CSRF/rate limit, tenant isolation.
