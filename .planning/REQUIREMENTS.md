# Requirements: Carousel Creator SaaS

**Defined:** 2026-03-23
**Core Value:** A user can go from idea → ready-to-post carousel in one click, without leaving the app.

## v1 Requirements

### Authentication

- [ ] **AUTH-01**: User can sign up with email and password
- [ ] **AUTH-02**: User can log in with email and password and stay logged in across sessions
- [ ] **AUTH-03**: User can log out from any page
- [ ] **AUTH-04**: User can reset password via email link

### Brand Setup

- [ ] **BRAND-01**: User completes onboarding with brand name and voice guidelines
- [ ] **BRAND-02**: User adds product description and target audience during onboarding
- [ ] **BRAND-03**: User sets brand colors and CTA text during onboarding
- [ ] **BRAND-04**: User can edit all brand details from a settings page after onboarding

### Templates

- [ ] **TMPL-01**: User can create a carousel template with a name, front page URL, content pages URL, and CTA page URL
- [ ] **TMPL-02**: User can view their saved templates and select one per generation
- [ ] **TMPL-03**: User can edit and delete existing templates
- [ ] **TMPL-04**: User can define image style options and select one per generation
- [ ] **TMPL-05**: User can upload custom base images to a template (used by n8n as design references)

### Generation

- [ ] **GEN-01**: User can input an idea, select a template and image style, and trigger generation
- [ ] **GEN-02**: App sends idea, selected template, image style, and brand context to n8n webhook (async)
- [ ] **GEN-03**: App shows a live loading/status state while n8n generates (30–120s async window)
- [ ] **GEN-04**: User sees the returned carousel images displayed as a preview alongside the generated post body
- [ ] **GEN-05**: User can save the carousel to their library or discard it

### Carousel Library

- [ ] **LIB-01**: User can view all saved carousels in a paginated history page
- [ ] **LIB-02**: Each saved carousel shows the original idea, template used, image style, and generation date
- [ ] **LIB-03**: User can delete a carousel from their library

### Payments

- [ ] **PAY-01**: Free tier enforces a monthly carousel generation limit; Pro tier unlocks higher limits
- [ ] **PAY-02**: App includes an upgrade flow to Pro via Stripe Checkout
- [ ] **PAY-03**: Stripe webhooks sync subscription status to the database in real time
- [ ] **PAY-04**: Pro subscribers can access Stripe Customer Portal to manage or cancel their subscription

### Landing Page

- [ ] **LAND-01**: Public landing page with outcome-first hero section and animated product demo
- [ ] **LAND-02**: Framer Motion entrance animations and scroll effects throughout the landing page

## v2 Requirements

### Authentication

- **AUTH-V2-01**: OAuth login (Google, GitHub)
- **AUTH-V2-02**: Email verification on signup

### Landing Page

- **LAND-V2-01**: Features section showcasing product capabilities

### Generation

- **GEN-V2-01**: Multiple brands per user account
- **GEN-V2-02**: Download generated carousel as a zip of images

### Payments

- **PAY-V2-01**: Annual billing option with discount

## Out of Scope

| Feature | Reason |
|---------|--------|
| Direct social media posting | n8n returns image URLs only; user posts manually by design |
| Multiple brands per user | One brand per account simplifies v1 data model |
| Building the n8n workflow | Integration only — we call the webhook, not build it |
| Dark mode | Light theme only by design decision |
| OAuth login | Email/password sufficient for v1; OAuth deferred to v2 |
| Mobile app | Web-first; mobile deferred |
| Testimonials / social proof | Not wanted on landing page |

## Traceability

Which phases cover which requirements.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| BRAND-01 | Phase 2 | Pending |
| BRAND-02 | Phase 2 | Pending |
| BRAND-03 | Phase 2 | Pending |
| BRAND-04 | Phase 2 | Pending |
| TMPL-01 | Phase 2 | Pending |
| TMPL-02 | Phase 2 | Pending |
| TMPL-03 | Phase 2 | Pending |
| TMPL-04 | Phase 2 | Pending |
| TMPL-05 | Phase 2 | Pending |
| GEN-01 | Phase 3 | Pending |
| GEN-02 | Phase 3 | Pending |
| GEN-03 | Phase 3 | Pending |
| GEN-04 | Phase 3 | Pending |
| GEN-05 | Phase 3 | Pending |
| LIB-01 | Phase 4 | Pending |
| LIB-02 | Phase 4 | Pending |
| LIB-03 | Phase 4 | Pending |
| PAY-01 | Phase 5 | Pending |
| PAY-02 | Phase 5 | Pending |
| PAY-03 | Phase 5 | Pending |
| PAY-04 | Phase 5 | Pending |
| LAND-01 | Phase 6 | Pending |
| LAND-02 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 27 total
- Mapped to phases: 27
- Unmapped: 0

---
*Requirements defined: 2026-03-23*
*Last updated: 2026-03-23 after roadmap creation — traceability complete*
