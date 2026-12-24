---
name: web-learning-portal
description: Distraction-free content players, progress tracking, SEO, security, and curriculum navigation for courses and e-learning portals.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Learning, Course & LMS Skill

## Theme & Typography
- Calm, study-friendly light/dark surfaces, generous margins, high-contrast code/formula/media presentation.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/dashboard`, `/courses/[slug]`, `/learn/[courseSlug]/[lessonSlug]`, `/assessments`, `/progress`, `/account`.
- Modules: `courses`, `lessons`, `assessments`, `progress`.

## Core Sections & Edge States
- Sections: Outcome Summary & Prerequisites -> Module/Unit Curriculum Tree -> Distraction-Free Player -> Previous/Next & Mark-Complete Bar -> Quiz/Submission Panel -> Progress Overview.
- Edge states: Resume-where-you-left-off banner, upload retry/offline warning, locked prerequisite notice.

## Motion Budget
- Motion: Curriculum sidebar drawer, smooth progress bar updates, subtle completion checkmarks, quiz step transitions.
- Avoid: Scroll choreography inside lesson views, distracting animated backgrounds near study content.

## SEO & Security Profile
- JSON-LD & indexing: `Course` on public syllabus; `noindex` on `/learn`.
- Security (required): Enrollment gating, safe file uploads, auth.
