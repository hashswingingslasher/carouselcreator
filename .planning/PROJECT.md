# Carousel Creator SaaS

## What This Is

A multi-tenant SaaS platform that lets users generate branded social media carousels from a text idea. Users input a topic, select a template and image style, and the system sends it to an n8n workflow that returns carousel image URLs and a post body — ready to download and post. The product handles auth, billing, brand management, and carousel history.

## Core Value

A user can go from idea → ready-to-post carousel in one click, without leaving the app.

## Requirements

### Validated

(None yet — ship to validate)

### Active

<!-- Auth & Multi-tenancy -->
- [ ] Users can sign up, log in, and log out via Supabase Auth
- [ ] Each user's data is fully isolated (row-level security in Supabase)
- [ ] Free + Pro subscription tiers managed via Stripe
- [ ] Stripe webhooks update subscription status in real time

<!-- Brand Setup -->
- [ ] User completes brand onboarding: brand name, voice guidelines, product, target audience, brand colors, CTA text
- [ ] One brand profile per user account

<!-- Template Management -->
- [ ] Users can create and manage carousel templates (front page URL, content pages URL, CTA page URL)
- [ ] Users can select an image design style per generation

<!-- Carousel Generation -->
- [ ] User inputs an idea, selects a template and image style, then triggers generation
- [ ] App sends idea + template + image style + brand context to n8n webhook
- [ ] n8n webhook returns carousel image URLs + post body text
- [ ] Generated carousel displayed on dashboard for review

<!-- Carousel Management -->
- [ ] User can save or delete a generated carousel
- [ ] Historical record of all carousels with their original idea and metadata

<!-- Frontend -->
- [ ] Public landing page (modern minimalist, light theme, Relume.io-inspired, with animations)
- [ ] Authenticated dashboard for carousel creation and history
- [ ] Deployed to Vercel via GitHub

### Out of Scope

- Direct social media posting — n8n returns image URLs only; user posts manually
- Multiple brands per user — one brand per account for v1; simplifies UX
- Building the n8n workflow — we integrate with it via webhook, we don't build it
- Dark mode — light theme only by design decision

## Context

- **Design reference:** Relume.io — modern minimalist, light theme, smooth animations
- **Auth + DB:** Supabase with row-level security for full tenant isolation
- **Payments:** Stripe subscription (Free + Pro), webhook-driven status sync
- **Generation engine:** External n8n workflow called via webhook; returns image URLs + post copy
- **Templates:** User-defined — each has a front page URL, content pages URL, and CTA page URL
- **Image styles:** User-selectable per generation (options TBD, populated during template setup phase)
- **Hosting:** Vercel, source on GitHub
- **Version control:** GitHub

## Constraints

- **Tech Stack:** Next.js (App Router) — Vercel deployment, strong Supabase + Stripe ecosystem
- **Integration:** n8n webhook is the generation boundary — we own everything before and after the call
- **Design:** Light theme only, minimalist aesthetic matching Relume.io style
- **Auth:** Supabase Auth only — no social login required for v1
- **Tenancy:** Single brand per user in v1 — multi-brand deferred

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Next.js (App Router) | Best Vercel/Supabase/Stripe fit; widely supported ecosystem | — Pending |
| One brand per user | Simplifies onboarding and data model for v1 | — Pending |
| n8n webhook boundary | We build the SaaS shell; generation logic lives in n8n | — Pending |
| Free + Pro tiers | Lower barrier to entry; monetize power users | — Pending |
| User-defined templates | More flexible than hardcoded; users own their brand assets | — Pending |
| Light theme only | Matches Relume.io design aesthetic; reduces design scope | — Pending |

---

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-03-23 after initialization*
