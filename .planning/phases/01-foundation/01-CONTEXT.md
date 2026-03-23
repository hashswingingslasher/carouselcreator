# Phase 1: Foundation - Context

**Gathered:** 2026-03-23
**Status:** Ready for planning

<domain>
## Phase Boundary

Email/password authentication, Supabase user profile creation, Row Level Security policies, Supabase client helpers (browser, server, service role), and the `proxy.ts` auth chain. This phase ends when an authenticated user can reach their dashboard and an unauthenticated user cannot.

</domain>

<decisions>
## Implementation Decisions

### Auth Page Layout
- **D-01:** Centered card layout — single form card centered on the page, not split-screen or full-page
- **D-02:** Subtle gradient background behind the card (not plain white or gray)
- **D-03:** Card uses box shadow only — no visible border
- **D-04:** Text logo at the top of the card — no icon/image asset needed (placeholder for real logo later)
- **D-05:** Account toggle link (e.g. "Don't have an account? Sign up →") sits below the card, not inside it
- **D-06:** Subtle "← Back to home" link above or below the card on all auth pages, linking to the public landing page

### Auth Error UX
- **D-07:** Inline errors below the specific field that failed — not a card-level banner, not toasts
- **D-08:** Server-level errors (wrong password, email already taken) also surfaced inline under the relevant field where possible; if no specific field applies, use a form-level inline message

### Auth Interactions
- **D-09:** Submit button shows a spinner and is disabled while the auth request is in flight — prevents double-submit
- **D-10:** Sign-up page includes a password strength bar that updates as the user types (color shifts red → green)
- **D-11:** After a successful password reset, redirect to /login with a success message confirming the change (do not auto-login)

### Architecture (Locked from Research)
- **D-12:** `proxy.ts` (not `middleware.ts`) handles all auth-based redirects — Next.js 16 breaking change; old filename is silently ignored
- **D-13:** `@supabase/ssr` exclusively — not `@supabase/auth-helpers-nextjs` (deprecated)
- **D-14:** Three Supabase client types: browser client, server client (reads cookies), service role (bypasses RLS)
- **D-15:** Auth checks belong in page components or the DAL — never in layouts
- **D-16:** Route groups: `(marketing)` for public pages, `(auth)` for sign-up/login/reset, `(dashboard)` for protected app

### Claude's Discretion
- Post-signup redirect behavior (new user → dashboard vs. onboarding): Claude decides based on what makes a clean Phase 1 boundary (Phase 2 handles brand onboarding)
- profiles table schema fields beyond `id` and `email`: Claude decides standard fields (e.g. `created_at`, `subscription_tier` with default `free`)
- Card border radius, button style, spacing: Claude decides, consistent with a modern SaaS aesthetic

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements
- `.planning/REQUIREMENTS.md` — AUTH-01, AUTH-02, AUTH-03, AUTH-04 define the acceptance criteria for this phase

### Architecture Decisions
- `.planning/STATE.md` §Key Decisions Locked — contains the locked architecture choices (proxy.ts, @supabase/ssr, client types, auth chain pattern) with rationale

### No external specs
No external ADRs, design docs, or third-party specs beyond the above — all decisions are captured in CONTEXT.md and STATE.md.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None — greenfield project. No existing components, hooks, or utilities.

### Established Patterns
- None yet. Phase 1 establishes the baseline patterns for all subsequent phases.

### Integration Points
- Phase 1 outputs: `proxy.ts`, Supabase client helpers (`lib/supabase/`), `profiles` table with RLS, and auth route group pages
- These become the foundation that every downstream phase imports and builds on

</code_context>

<specifics>
## Specific Ideas

- The centered card + gradient aesthetic should feel polished but not over-designed — this is a tool for creators, not a portfolio site
- Password strength bar is specifically on the sign-up page only (not login/reset)
- "Back to home" link should be subtle (muted text, small size) so it doesn't compete with the primary auth action

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 01-foundation*
*Context gathered: 2026-03-23*
