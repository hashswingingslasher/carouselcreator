# Project State: Carousel Creator SaaS

**Last updated:** 2026-03-23
**Session:** Initial roadmap creation

---

## Project Reference

**Core Value:** A user can go from idea to ready-to-post carousel in one click, without leaving the app.

**Current Focus:** Phase 1 — Foundation (not yet started)

---

## Current Position

| Field | Value |
|-------|-------|
| Milestone | v1 |
| Current Phase | 1 — Foundation |
| Current Plan | None (planning not yet started) |
| Phase Status | Not started |
| Overall Progress | 0/6 phases complete |

```
Progress: [          ] 0%
Phase 1 [--] Phase 2 [--] Phase 3 [--] Phase 4 [--] Phase 5 [--] Phase 6 [--]
```

---

## Phase Summary

| Phase | Name | Status |
|-------|------|--------|
| 1 | Foundation | Not started |
| 2 | Brand & Templates | Not started |
| 3 | Generation | Not started |
| 4 | Carousel Library | Not started |
| 5 | Billing | Not started |
| 6 | Landing Page | Not started |

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Phases complete | 0/6 |
| Requirements mapped | 27/27 |
| Plans written | 0 |
| Plans complete | 0 |

---

## Accumulated Context

### Key Decisions Locked

- **proxy.ts not middleware.ts** — Next.js 16 breaking change; the old filename is silently ignored, routes appear unprotected with no error.
- **Async job architecture for generation** — Vercel 60s function limit vs. 30–120s n8n execution requires fire-and-forget + polling pattern. Generation route returns `{jobId}` immediately.
- **Service role key in webhook/callback handlers** — Stripe webhook handler and n8n callback handler both run without a user session; they must use the Supabase service role client to bypass RLS.
- **Images re-hosted to Supabase Storage** — n8n-returned image URLs may expire; re-host at callback time for permanence, CDN, and controlled `next/image` `remotePatterns`.
- **Two-table data model preferred** — Separate `carousel_jobs` (async tracking) and `carousels` (permanent library) tables. Job row references carousel row on completion.
- **Stripe Customer created at upgrade time, not signup** — Avoid creating $0 Stripe products for free tier.
- **Tier limits enforced in Server Actions and API routes** — Never in middleware (too slow for DB calls) and never client-side.
- **Polling for generation status in v1** — 3-second polling via `/api/jobs/[jobId]`; Realtime upgrade deferred to v2.
- **Stale job cron is required** — Jobs stuck in `pending` after 5 minutes are marked failed to prevent perpetual spinners.

### Open Questions (from research)

1. **One table or two?** `carousel_jobs` + `carousels` vs. single table. Two-table model preferred per research; confirm before Phase 1 schema.
2. **Free tier limit?** Research used 5 carousels/month as example. Actual limit TBD by user.
3. **n8n response payload shape?** Must confirm `{imageUrls: string[], postBody: string}` structure before building Phase 3 callback handler.
4. **n8n image storage host?** Determines `remotePatterns` config and re-hosting necessity.
5. **Pro trial?** "7-day free trial" vs. direct subscription — affects Stripe Checkout session config.
6. **n8n instance type?** Cloud (30s limit risk) vs. self-hosted — affects reliability of async window.

### Architecture Notes

- Route groups: `(marketing)`, `(auth)`, `(dashboard)`
- Auth chain: `proxy.ts` handles fast redirects → DAL handles authoritative checks close to data
- Auth checks in page components or DAL, never in layouts
- `@supabase/ssr` only — not the deprecated `@supabase/auth-helpers-nextjs`
- Three Supabase client types: browser client, server client (reads cookies), service role (bypasses RLS)
- Stripe: use `request.text()` not `request.json()` before HMAC verification in webhook handler
- n8n: "Respond to Webhook" node must be the second node in the workflow (immediately after trigger)

### Blockers

None currently.

### Todos

- Confirm free tier carousel limit before Phase 5 planning
- Confirm n8n response payload shape before Phase 3 planning
- Confirm n8n instance type (cloud vs. self-hosted)
- Confirm whether Pro trial period is wanted

---

## Session Continuity

**To resume:** Run `/gsd:plan-phase 1` to begin planning Phase 1 (Foundation).

**Next action:** Plan Phase 1 — set up auth, database schema, RLS, Supabase client helpers, and the proxy.ts auth chain.

---

*State initialized: 2026-03-23*
