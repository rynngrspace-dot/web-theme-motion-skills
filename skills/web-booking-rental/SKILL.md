---
name: web-booking-rental
description: Availability-first scheduling, slot/duration pickers, deposit flows, SEO, security, and motion rules for venues, rentals, and services.
depends_on:
  - web-motion-router
  - web-engineering-core
---

# Booking, Scheduling & Rental Skill

## Theme & Typography
- Adapt mood to the domain: warm/editorial for hospitality & dining, crisp/utilitarian for sports courts, clinics, & equipment rentals. Always use `tabular-nums` for rates, durations, and deposits.

## Routes & Feature Modules (`src/features/`)
- Routes: `/`, `/browse` (or `/courts`, `/vehicles`, `/services`, `/menu`), `/[slug]`, `/book`, `/book/confirmed`, `/location`, `/policies`.
- Modules: `resources`, `availability`, `booking`, `payments`.

## Core Sections & Edge States
- Sections: Quick Availability Bar -> Resource/Offering Cards -> Gallery & Rules/Add-ons -> Multi-Step Booking Summary -> Confirmation Ticket/QR/Receipt.
- Edge states: Slot already taken / concurrent booking conflict, timezone clarity, deposit vs. full-pay breakdown, reschedule/cutoff deadline.

## Motion Budget
- Lenis + GSAP: Optional light reveals on brand/hero bands only—never lock or delay the availability bar.
- Motion: Step transitions inside `/book`, live price/duration cues, mobile slot picker sheet, gallery lightbox.

## SEO & Security Profile
- JSON-LD & indexing: `Event` / `LocalBusiness` / `Product`.
- Security (required): Atomic slot locking, server-side rate/deposit calculation, webhook verification.
