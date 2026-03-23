# Roadmap: Carousel Creator SaaS

**Milestone:** v1
**Granularity:** Standard
**Created:** 2026-03-23
**Requirements covered:** 27/27

---

## Phases

- [ ] **Phase 1: Foundation** - Auth, database schema, RLS, Supabase client helpers, and proxy.ts auth chain
- [ ] **Phase 2: Brand & Templates** - Brand onboarding flow, brand profile editing, and template management
- [ ] **Phase 3: Generation** - Async n8n job pipeline, loading experience, result display, and stale job cleanup
- [ ] **Phase 4: Carousel Library** - Saved carousel history, pagination, and delete
- [ ] **Phase 5: Billing** - Stripe Checkout, Customer Portal, webhook sync, and tier limit enforcement
- [ ] **Phase 6: Landing Page** - Public marketing page with animated hero and pricing

---

## Phase Details

### Phase 1: Foundation
**Goal**: An authenticated user can sign up, log in, and securely reach their dashboard backed by an isolated Supabase profile
**Depends on**: Nothing
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04
**Success Criteria** (what must be TRUE):
  1. A new user can create an account with email and password and land on the dashboard
  2. A returning user can log in and stay logged in across browser sessions without re-authenticating
  3. A logged-in user can log out from any page and be redirected to the public area
  4. A user who has forgotten their password can receive a reset link and set a new password
**Plans**: TBD
**UI hint**: yes

### Phase 2: Brand & Templates
**Goal**: A logged-in user has a complete brand profile and at least one carousel template before they attempt their first generation
**Depends on**: Phase 1
**Requirements**: BRAND-01, BRAND-02, BRAND-03, BRAND-04, TMPL-01, TMPL-02, TMPL-03, TMPL-04, TMPL-05
**Success Criteria** (what must be TRUE):
  1. A new user is guided through a 3-step onboarding flow that captures brand name, voice, product, audience, colors, and CTA text — and the profile is persisted
  2. A user can return to a settings page and edit any field of their brand profile
  3. A user can create a named carousel template with front page, content pages, and CTA page URLs, and upload custom base images to it
  4. A user can view all their saved templates, select one as the active template, and edit or delete existing ones
  5. A user can define image style options and select one from the generation screen
**Plans**: TBD
**UI hint**: yes

### Phase 3: Generation
**Goal**: A user with a brand profile and template can submit an idea and receive a ready-to-review carousel within the async window
**Depends on**: Phase 2
**Requirements**: GEN-01, GEN-02, GEN-03, GEN-04, GEN-05
**Success Criteria** (what must be TRUE):
  1. A user can enter an idea, pick a template and image style, and submit for generation — the UI immediately confirms the job was received
  2. While the job is in progress (30–120s), the user sees skeleton slides, cycling status messages, and a progress indicator rather than a blank screen
  3. When n8n completes, the carousel images and generated post body appear in the result view without a page refresh
  4. A user can save the generated carousel to their library or discard it from the result view
  5. If n8n never calls back (crash or timeout), the job is automatically marked failed and the user sees a clear error state rather than a perpetual spinner
**Plans**: TBD
**UI hint**: yes

### Phase 4: Carousel Library
**Goal**: A user can browse, review, and manage all carousels they have previously saved
**Depends on**: Phase 3
**Requirements**: LIB-01, LIB-02, LIB-03
**Success Criteria** (what must be TRUE):
  1. A user can open a history page showing all their saved carousels in a paginated grid
  2. Each carousel card shows the original idea, the template used, the image style, and the generation date
  3. A user can permanently delete any saved carousel from the library
**Plans**: TBD
**UI hint**: yes

### Phase 5: Billing
**Goal**: Free users are limited to the monthly generation cap and can upgrade to Pro; Pro users can manage or cancel their subscription
**Depends on**: Phase 3
**Requirements**: PAY-01, PAY-02, PAY-03, PAY-04
**Success Criteria** (what must be TRUE):
  1. A free-tier user who has reached the monthly generation limit sees a clear upgrade prompt instead of being allowed to generate
  2. A free user can click upgrade, complete Stripe Checkout, and immediately gain Pro access without a page refresh or manual intervention
  3. When Stripe fires a subscription event, the user's tier in the database updates in real time so limits reflect their current plan
  4. A Pro user can open the Stripe Customer Portal to view, modify, or cancel their subscription, and sees a "plan ends on [date]" notice if they cancel mid-period
**Plans**: TBD

### Phase 6: Landing Page
**Goal**: Visitors arriving at the root URL see a conversion-optimized marketing page that clearly communicates the product's value and drives signups
**Depends on**: Phase 5
**Requirements**: LAND-01, LAND-02
**Success Criteria** (what must be TRUE):
  1. A visitor sees an outcome-first hero section with a product demo (or animated mock) that communicates the core value within 5 seconds of landing
  2. Every section of the page has entrance animations and scroll effects powered by Framer Motion that feel smooth and non-distracting on desktop
**Plans**: TBD
**UI hint**: yes

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/? | Not started | - |
| 2. Brand & Templates | 0/? | Not started | - |
| 3. Generation | 0/? | Not started | - |
| 4. Carousel Library | 0/? | Not started | - |
| 5. Billing | 0/? | Not started | - |
| 6. Landing Page | 0/? | Not started | - |

---

## Coverage Map

| Requirement | Phase |
|-------------|-------|
| AUTH-01 | Phase 1 |
| AUTH-02 | Phase 1 |
| AUTH-03 | Phase 1 |
| AUTH-04 | Phase 1 |
| BRAND-01 | Phase 2 |
| BRAND-02 | Phase 2 |
| BRAND-03 | Phase 2 |
| BRAND-04 | Phase 2 |
| TMPL-01 | Phase 2 |
| TMPL-02 | Phase 2 |
| TMPL-03 | Phase 2 |
| TMPL-04 | Phase 2 |
| TMPL-05 | Phase 2 |
| GEN-01 | Phase 3 |
| GEN-02 | Phase 3 |
| GEN-03 | Phase 3 |
| GEN-04 | Phase 3 |
| GEN-05 | Phase 3 |
| LIB-01 | Phase 4 |
| LIB-02 | Phase 4 |
| LIB-03 | Phase 4 |
| PAY-01 | Phase 5 |
| PAY-02 | Phase 5 |
| PAY-03 | Phase 5 |
| PAY-04 | Phase 5 |
| LAND-01 | Phase 6 |
| LAND-02 | Phase 6 |

**Total: 27/27 requirements mapped**

---

*Roadmap created: 2026-03-23*
*Last updated: 2026-03-23 after initial creation*
