# Research Summary: Carousel Creator SaaS

**Synthesized:** 2026-03-23
**From:** 01-nextjs-saas-patterns.md, 02-carousel-saas-ux.md, 03-n8n-webhook-integration.md, 04-stripe-subscriptions.md

---

## Executive Summary

This is a Next.js 16 + Supabase + Stripe SaaS with an n8n-powered async generation backend. The architecture is well-understood and the stack has mature, documented patterns — the main risk is not complexity but the accumulation of small gotchas that each research file independently flagged. The most critical cross-cutting constraint is that carousel generation takes 30–120 seconds, which exceeds Vercel's 60-second serverless function limit. This single fact forces the entire backend into an async job/callback architecture: the generation route fires-and-forgets to n8n, stores a pending job in Supabase, and the client polls (or subscribes via Realtime) until the n8n callback marks the job complete.

Authentication and billing form a second cross-cutting layer. Supabase RLS is the data-layer security net, but it only works if the right client (anon vs. service role) is used in the right context. The Stripe webhook handler and the n8n callback handler are both unauthenticated server-to-server routes — both must use the service role key, and both must be excluded from auth middleware. Tier enforcement (free carousel limits) must happen in Server Actions and API routes, never in middleware (too slow) and never client-side only.

The UX research is unusually detailed and high-confidence. The loading experience — skeleton slides, cycling status messages, subtle progress bar — is not decoration; it measurably reduces perceived wait time for a 30–120 second operation and is load-bearing for user retention. Onboarding should be a maximum of 3 steps with brand name and voice as the only hard requirements before first generation.

---

## Key Findings by Research Area

### Stack and Architecture (01-nextjs-saas-patterns.md) — Confidence: HIGH/MEDIUM

- **Next.js 16 renamed `middleware.ts` to `proxy.ts`** and the exported function changes from `middleware` to `proxy`. Every tutorial written before 2026 references the old name. This will silently fail — no error is thrown, routes are simply unprotected.
- Use `@supabase/ssr`, not the deprecated `@supabase/auth-helpers-nextjs`.
- Three Supabase client types exist for a reason: browser client, server client (reads cookies), and service role client (bypasses RLS). Using the wrong one is the most common source of auth bugs.
- The two-layer auth model is mandatory: `proxy.ts` handles fast redirects for clearly unauthenticated users; the DAL (Data Access Layer) handles authoritative checks close to the data. Proxy alone is not a security layer.
- Auth checks in layouts are unreliable — layouts do not re-render on client-side navigation. Put checks in page components or DAL functions.
- Route groups: use `(marketing)`, `(auth)`, `(dashboard)` for layout partitioning. A single root `app/layout.tsx` avoids full-page reloads between sections.

### UX Patterns (02-carousel-saas-ux.md) — Confidence: HIGH

- **Loading state is the highest-risk UX surface.** Carousel generation takes 30–120s. Perceived wait time drops ~40% with semantic status messages vs. a spinner. Skeleton slides + cycling messages + subtle progress bar is the required pattern.
- Onboarding: brand name + voice (tone chip selector) are the only required fields before first generation. Everything else defers. 3 steps max: brand basics → optional enrichment → first generation.
- Template picker: visual card grid with ring-border selection state, not dropdowns. Style picker: chip buttons, max 6.
- History view: 3-column grid, numbered pagination (not infinite scroll — users return to find specific carousels).
- Auto-save on generation; no explicit save dialog.
- Empty state on history page is a conversion moment — illustration + copy + CTA to generator.
- Landing page H1 formula: outcome-first + timeframe. "Go from idea to carousel in 60 seconds." not "An AI carousel generator."
- Pricing: 2-tier Free/Pro, trial CTA ("Start Pro free for 7 days") dramatically outperforms "Subscribe."

### n8n Integration (03-n8n-webhook-integration.md) — Confidence: HIGH/MEDIUM

- **Async is mandatory, not optional.** Vercel Pro function limit is 60s; generation is 30–120s. The n8n "Respond to Webhook" node must be the second node in the workflow (immediately after the trigger) to return 202 within milliseconds. Placing it anywhere else defeats the purpose.
- Architecture: `POST /api/generate` creates a Supabase job row (status=pending), fires n8n (fire-and-forget with 8s abort timeout), returns `{jobId}` to client immediately. Client polls `/api/jobs/[jobId]` every 3s. n8n POSTs to `/api/webhooks/n8n-callback` when done.
- n8n webhook URL stability: use a custom path on the Webhook node (e.g., `/webhook/carousel-generate`) — the URL changes if the workflow is deleted and re-imported without a custom path.
- Image hosting: re-host n8n-generated images to Supabase Storage at callback time. n8n image URLs may expire; re-hosting provides permanence, CDN, and a controlled `remotePatterns` hostname for `next/image`.
- Stale job cleanup is required: a cron route that marks `status=pending AND created_at < now()-5min` as failed. Without this, users see a perpetual spinner if n8n crashes mid-execution.
- Max 2 retries when calling n8n (not more — risks duplicate generation if first request was received but response lost).

### Stripe Subscriptions (04-stripe-subscriptions.md) — Confidence: HIGH

- Free tier is "no subscription row" or a row with `tier='free'` — do NOT create a $0 Stripe product.
- Use Stripe Checkout (hosted) + Customer Portal. Avoid Stripe Elements for a simple 2-tier model — 3–5x more code, increases PCI scope, no benefit here.
- Create Stripe Customer at upgrade time, not signup.
- Webhook events to handle: `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_succeeded`, `invoice.payment_failed`. The `syncSubscription()` helper handles created+updated with a single upsert keyed on `stripe_customer_id`.
- `cancel_at_period_end: true` means the user cancelled but is still active until period end. Must sync this field and surface "Your plan ends on [date]" in the UI.
- Tier limits in a single config object (`TIER_LIMITS`), enforced in Server Actions and API routes. Never in middleware (too slow for DB calls) and never client-side.
- Link webhook data to user via `profiles.stripe_customer_id` lookup. Set `client_reference_id: user.id` on checkout sessions as a backup.

---

## Cross-Cutting Conflicts and Tensions

**1. Schema inconsistency between research files.**
`01-nextjs-saas-patterns.md` uses a `carousels` table with slides stored as JSONB. `03-n8n-webhook-integration.md` uses a `carousel_jobs` table with `image_urls` as JSONB and `post_body` as TEXT. These are different models. The roadmap must decide: one table for both job tracking and results, or separate `jobs` and `carousels` tables that reference each other. The jobs model from file 03 is more correct for async generation but needs reconciling with the carousels model from file 01.

**2. Stripe webhook handler code differs between files.**
`01-nextjs-saas-patterns.md` uses `client_reference_id` on the checkout session to link back to the user in the `checkout.session.completed` event. `04-stripe-subscriptions.md` links via `profiles.stripe_customer_id` lookup in `customer.subscription.created`. Both are valid but they represent different primary linking strategies. File 04's approach (subscription events as primary source of truth, `checkout.session.completed` as fallback) is more robust and should be preferred.

**3. `proxy.ts` vs `middleware.ts` in file 04.**
`04-stripe-subscriptions.md` includes example middleware code that still uses `middleware.ts` and `createMiddlewareClient` from the deprecated `@supabase/auth-helpers-nextjs`. This is outdated — it conflicts with the explicit warning in file 01. Use `proxy.ts` with `@supabase/ssr` as documented in file 01.

**4. Generation route location.**
File 01 suggests `/carousels/new` as the generation trigger page. File 03 puts the generation logic in `/api/generate`. These are not mutually exclusive (the page submits to the API route) but the route structure needs to be explicit in the plan.

---

## Critical Gotchas (ordered by likelihood of causing silent failures)

1. **`proxy.ts` not `middleware.ts`** — Next.js 16 silently ignores the old file. No error. Routes appear to work until someone hits a protected route unauthenticated.

2. **Stripe webhook: `request.text()` not `request.json()`** — Parsing the body before HMAC verification destroys the raw bytes. Signature verification fails with 400 on every webhook, silently breaking all billing state syncs.

3. **n8n callback uses no user session** — Must use Supabase service role client. Using the standard `createClient()` (cookie-based) in the callback handler will fail to write rows because RLS blocks it with no active user session.

4. **n8n "Respond to Webhook" node placement** — If placed after any long-running node, n8n holds the HTTP connection open until it reaches that node. Must be the second node.

5. **Vercel function timeout on generation route** — Even setting `maxDuration = 10`, if n8n is slow to acknowledge the initial request, the route can still timeout. The 8-second AbortSignal on the n8n fetch call is essential.

6. **`next/image` `remotePatterns`** — Must be configured before displaying any carousel images. The hostname won't be known until n8n's image storage is confirmed. Use a wildcard pattern initially.

7. **RLS on `subscriptions` table** — The table has RLS enabled but no INSERT/UPDATE policy for users. Webhook handler bypasses this via service role key. But the SELECT policy for users must exist or server-side subscription reads silently return null (user appears stuck on free tier even after paying).

8. **Stale pending jobs** — If n8n crashes or the callback fails to deliver, jobs stay in `pending` forever. Users see a perpetual spinner. A cron cleanup job is not optional.

9. **n8n webhook URL changing on re-import** — If the workflow is deleted and re-created without a custom path, the URL changes and all generation requests will 404 silently (no user-visible error unless error handling is in place).

10. **Auth checks in layouts** — Layouts don't re-render on client-side navigation. Any gate in a layout can be bypassed by navigating directly to a sub-route. Security checks belong in the DAL.

---

## Implications for Roadmap

### Suggested Phase Structure

**Phase 1: Foundation**
Core infrastructure with no business logic. Ship `proxy.ts`, Supabase client helpers (browser + server + service role), RLS policies, database schema (resolved from tension above), and the `proxy.ts` → DAL → page auth chain. Stripe and n8n are out of scope. Goal: authenticated user can reach a dashboard that reads their profile from the database.

*Rationale:* Every subsequent phase depends on auth working correctly. This is also where the `proxy.ts` gotcha must be caught — better in phase 1 than buried in phase 3.

**Phase 2: Onboarding and Brand Setup**
3-step onboarding flow, brand profile creation, brand profile editing in settings. No generation yet. Goal: user completes onboarding and has a saved brand profile.

*Rationale:* Generation in phase 3 requires brand context in the payload. Building brand setup first means phase 3 can immediately pull real data.

**Phase 3: Generation Core (async job pipeline)**
The entire n8n integration: `POST /api/generate`, job row creation, n8n fire-and-forget, n8n callback receiver, client polling hook, loading UI (skeleton + status messages + progress bar), result display. Stale job cron included in this phase. Goal: user can generate a carousel end-to-end.

*Rationale:* This is the hardest phase technically (async architecture, multiple moving parts, image hosting). It should be built and tested before billing is added so failures are easier to isolate.

**Phase 4: History and Library**
Carousel history grid, pagination, search/filter, card actions (download, regenerate, delete), empty state. Goal: user can manage their carousel library.

*Rationale:* Requires completed jobs from phase 3. Can be developed with seeded data if phase 3 is blocked.

**Phase 5: Billing and Subscriptions**
Stripe Checkout, Customer Portal, webhook handler, tier limit enforcement in Server Actions, usage display in UI. Free plan carousel limit (5/month). Goal: free users can upgrade; Pro users have unlimited generation.

*Rationale:* Billing is the last phase because it requires everything else to be working. Tier limits enforce against the generation action from phase 3. Billing is also the phase most likely to have real-world testing complexity (Stripe CLI, webhook forwarding).

**Phase 6: Landing Page and Marketing**
Public landing page, pricing page, blog placeholder. Outcome-focused H1, hero demo, feature sections, FAQ. Goal: pre-auth conversion surface is live.

*Rationale:* Separating marketing from product allows independent iteration. The landing page has no dependencies on phases 1–5 except that pricing must match the Stripe products.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Next.js App Router patterns | HIGH | Official docs v16.2.1 confirmed |
| `proxy.ts` rename | HIGH | Official docs; confirmed breaking change |
| Supabase auth + RLS | MEDIUM | Training data; verify against current `@supabase/ssr` docs before implementation |
| Stripe integration | HIGH | Official Stripe docs; well-established patterns |
| n8n webhook/callback | HIGH | Core n8n behavior; verify "Respond to Webhook" node name/location in your n8n version |
| n8n MCP | LOW | Active development in 2025; not applicable to this use case anyway |
| UX patterns | HIGH | Consistent across multiple reference tools (Canva, Midjourney, Linear, Vercel, Runway) |
| Image re-hosting | MEDIUM | Pattern is sound; exact Supabase Storage upload API may need verification |

**Overall: MEDIUM-HIGH.** The architecture is solid. The main risk is Supabase-specific API details (client construction, Realtime setup, Storage upload) that were drawn from training data rather than live docs. Verify `@supabase/ssr` client creation patterns before starting phase 1.

---

## Open Questions for Planning

1. **Data model: one table or two?** Is a `carousel_jobs` table (async job tracking) separate from a `carousels` table (permanent user library), or is one table sufficient? Answer determines schema for phases 1, 3, and 4.

2. **What are the free tier limits?** File 04 uses 5 carousels/month as an example. What are the actual limits? Carousel count only, or also template count?

3. **What does n8n return?** The payload structure (Section 3 of file 03) assumes `imageUrls` is an array of image URLs and `postBody` is a string. Does the actual n8n workflow return this shape? Must be confirmed before building the callback handler.

4. **Where does n8n store images?** This determines `remotePatterns` configuration and whether re-hosting is strictly necessary (it is recommended, but the hostname must be known).

5. **Polling vs. Realtime for generation status?** File 03 recommends starting with 3-second polling and upgrading to Supabase Realtime later. Is polling acceptable for v1 UX, or is Realtime required in phase 3?

6. **n8n instance:** Cloud or self-hosted? Cloud free tier has stricter execution time limits (possibly 30 seconds — unverified). If generation can exceed 30 seconds, the paid Cloud tier or self-hosted n8n is required.

7. **Pro trial?** The UX research recommends "Start Pro free for 7 days" as the CTA. Is a Stripe trial period planned, or is it a direct subscription?

8. **Annual pricing?** File 04 sets up both monthly and annual price IDs. Is annual billing in scope for v1?

---

## Sources (aggregated)

- Next.js docs v16.2.1 (official, 2026-03-20) — HIGH confidence
- Supabase `@supabase/ssr` docs — MEDIUM confidence (training data)
- Stripe API reference, Checkout, Customer Portal, webhook events — HIGH confidence (official, training data through Aug 2025)
- n8n Webhook and Respond to Webhook nodes docs — HIGH confidence for core behavior; MEDIUM for version-specific details
- UX analysis: Canva, Adobe Express, Midjourney, Runway, Linear, Vercel, Framer, Loom, ElevenLabs — HIGH confidence (established patterns)
- NNG research on perceived wait time — HIGH confidence
