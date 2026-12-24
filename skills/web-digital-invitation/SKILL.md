---
name: web-digital-invitation
description: Multi-tenant event and wedding invitation architecture, RSVP flow, SEO, and tactile motion rules for Next.js App Router.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Digital Invitation Skill

## Theme & Typography
- Tactile stationery (warm linen/cream or refined evening palette); readable serif headlines + clear sans logistics.

## Routes & Feature Modules (`src/features/`)
- Routes: `/u/[slug]` (dynamic event), `/rsvp/confirmed`, optional venue/info view, `/privacy`.
- Modules: `invitation`, `rsvp`, `guestbook`.

## Core Sections & Edge States
- Sections: Hosts/Header -> Date & Countdown -> Run-of-Show -> Venue/Map/Dress Code -> RSVP Form (headcount, notes, deadline) -> Gift/Registry Info.
- Edge states: Expired RSVP deadline, duplicate submission guard, low-bandwidth media fallback.

## Motion Budget
- Motion: Staggered entrance, RSVP sheet/confirmation state, mobile drag-to-dismiss.
- Avoid: Long pinned scroll sections that delay venue pin or RSVP access.

## SEO & Security Profile
- JSON-LD & indexing: `Event` + dynamic OG per `/u/[slug]` (or `noindex` for private events).
- Security (optional): Duplicate RSVP guard, slug validation, rate limit.
