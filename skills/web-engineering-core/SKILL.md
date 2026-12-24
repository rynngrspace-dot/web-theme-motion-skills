---
name: web-engineering-core
description: Shared Next.js App Router engineering standards covering SEO optimization, scalable folder structure, unslop code quality, and optional security guardrails.
---

# Web Engineering Core Skill

Pair this with `web-motion-router` and one category skill (`web-landing-page`, `web-ecommerce`, `web-booking-rental`, etc.).

## 1. Best Folder Structure (Scalable Feature-First)
```text
src/
├── app/
│   ├── (marketing)/          # Public SEO pages (landing, about, pricing)
│   ├── (app)/                # Authenticated workspaces / dashboards
│   ├── api/                  # Route handlers (webhooks, health, external APIs)
│   ├── layout.tsx            # Minimal root shell, fonts, metadata base
│   ├── globals.css           # Design tokens & Tailwind config
│   ├── sitemap.ts            # Dynamic sitemap generation
│   ├── robots.ts             # Crawler rules
│   ├── not-found.tsx         # 404 recovery
│   └── error.tsx             # Route error boundary
├── features/                 # Domain-driven modules (scale cleanly per feature)
│   └── <feature-name>/
│       ├── components/       # Feature-scoped UI (Server by default, leaf "use client")
│       ├── actions.ts        # Server Actions (validation + mutation + revalidatePath)
│       ├── queries.ts        # Server-only read functions (cached/DB calls)
│       ├── schemas.ts        # Zod schemas shared by forms & server actions
│       └── types.ts          # Domain TypeScript types
├── components/
│   ├── ui/                   # Pure reusable primitives (Button, Input, Modal)
│   ├── layout/               # Shared header, footer, shell
│   └── motion/               # Lenis provider, GSAP hooks, Motion wrappers
└── lib/
    ├── db.ts                 # Database client singleton (Prisma/Supabase/etc.)
    ├── env.ts                # Validated environment variables (Zod)
    ├── seo.ts                # Metadata & JSON-LD builders
    └── utils.ts              # Small pure helpers (cn, formatters)
```

## 2. Scalable Code & App Router Boundaries
- **Server Components by default:** Fetch data, read DB/cookies, and render shells on the server. Push `"use client"` strictly to interactive leaves (forms, filters, drawers, Lenis/GSAP/Motion).
- **URL as state:** Store shareable UI state (search query, filters, sort, pagination, active tab, booking date) in URL `searchParams`—not ephemeral `useState`.
- **Colocation over over-abstraction:** Keep feature-specific helpers inside `features/<name>/`. Only promote a component to `components/ui/` after it is reused in 2+ features.
- **Explicit data flow:** Separate `queries.ts` (reads), `actions.ts` (writes), and `schemas.ts` (validation). Never import `db.ts` directly inside client components.

## 3. Unslop Code Standards (Clean Code, Not Just Clean UI)
- **No dead abstractions:** Do not wrap native HTML/CSS/fetch in unnecessary custom factories, context providers, or 5-layer indirection.
- **No giant god files:** Split components once they mix layout, data fetching, and heavy client state.
- **Strict TypeScript:** Avoid `any`, unsafe `as` casts, and silent fallbacks (`|| {}`). Parse external inputs with Zod at the boundary.
- **No noisy boilerplate comments:** Only comment *why* a non-obvious constraint exists.
- **Real error handling:** Never swallow errors with empty `catch {}`. Return typed result objects from Server Actions.
- **Single-responsibility hooks:** Keep `useEffect` minimal; prefer derived state during render and `useGSAP` for GSAP cleanup.

## 4. SEO Optimization
- **Per-route metadata:** Export `metadata` or `generateMetadata` with unique `title`, `description`, `alternates.canonical`, and Open Graph/Twitter fields.
- **Social previews:** Provide `opengraph-image.tsx` for high-share routes.
- **Structured data (JSON-LD):** Inject clean, escaped JSON-LD matching the route (`Product`, `Event`, `FAQPage`, `Article`, `Organization`, `BreadcrumbList`).
- **Crawl & Core Web Vitals:** Maintain `sitemap.ts` + `robots.ts`, semantic headings, `next/image` with explicit `sizes` and `priority` only on hero LCP, zero CLS.

## 5. Security Code (Optional — Apply Per Template Needs)
- **Validation & sanitization:** Validate all Server Action/API payloads with Zod; sanitize/escape user-authored Markdown/HTML.
- **Auth & authorization:** Verify session and resource ownership in every Server Action/query.
- **Secrets & env:** Never expose secret keys with `NEXT_PUBLIC_`; validate env vars in `lib/env.ts`.
- **Payments & webhooks:** Verify webhook signatures cryptographically, enforce idempotency, compute totals server-side.
- **Abuse & transport:** Rate limiting, safe redirect allowlists, `HttpOnly`/`Secure`/`SameSite` cookies, CSP headers where applicable.
