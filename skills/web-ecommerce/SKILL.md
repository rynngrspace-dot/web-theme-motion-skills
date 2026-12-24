---
name: web-ecommerce
description: Architecture, merchandising UX, routes, SEO, security, and motion rules for Next.js App Router e-commerce storefronts.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# E-Commerce Skill

## Theme & Typography
- Utility light or low-friction catalog surfaces; clear borders, `tabular-nums` for prices/stock.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/collections/[slug]`, `/products/[slug]`, `/cart`, `/checkout`, `/checkout/success`, `/checkout/cancel`, `/account`, `/privacy`, `/terms`, `/refund-or-cancellation`.
- Modules: `catalog`, `cart`, `checkout`, `orders`.

## Core Sections & Edge States
- Sections: Search/Nav + Cart Badge -> Faceted Filter Grid -> PDP (Gallery, Variants, Stock, Specs, Shipping/Returns) -> Cart/Checkout Summary -> Trust/Support Footer.
- Edge states: Out-of-stock/variant guards, quantity skeletons, payment error recovery.

## Motion Budget
- Motion: `layoutId` category/sort pills, slide-over cart drawer, crisp gallery swaps.
- Avoid: Heavy scroll-scrubbing, pinned story sections blocking purchase actions, slow route transitions.

## SEO & Security Profile
- JSON-LD & indexing: `Product` + `Offer` + `BreadcrumbList`.
- Security (required): Server-side price calc, webhook signature verification, idempotency, auth & ownership.
