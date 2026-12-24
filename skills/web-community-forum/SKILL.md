---
name: web-community-forum
description: Thread hierarchy, composer ergonomics, SEO, security, and instant feedback patterns for forums and community platforms.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Community, Forum & Feed Skill

## Theme & Typography
- Low-fatigue light/dark parity, quiet hairline borders, compact UI sans + comfortable reading measure + mono for timestamps/code/IDs.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/topics/[slug]`, `/threads/[slug]`, `/new`, `/search`, `/u/[username]`, `/notifications`, `/guidelines`.
- Modules: `threads`, `replies`, `moderation`, `search`.

## Core Sections & Edge States
- Sections: Feed Controls -> Thread Row -> Reader + Replies -> Composer -> Related/Recommended Threads -> Report/Moderation Actions.
- Edge states: Locked/archived thread banner, draft autosave, empty topic CTA, edit/delete confirmation.

## Motion Budget
- Motion: Optimistic vote/reply transitions, collapsible reply branches, queued toast confirmations.
- Avoid: Lenis smooth-scroll hijacking, decorative parallax, heavy entrance staggers on long feeds.

## SEO & Security Profile
- JSON-LD & indexing: `DiscussionForumPosting` / `QAPage`.
- Security (required): XSS sanitization, auth ownership, rate limit.
