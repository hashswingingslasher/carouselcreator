# Phase 1: Foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-03-23
**Phase:** 01-foundation
**Areas discussed:** Auth page style

---

## Auth page style

| Option | Description | Selected |
|--------|-------------|----------|
| Centered card | Single form card centered on a plain/gradient background | ✓ |
| Split-screen | Left: branding/illustration. Right: auth form | |
| Full-page minimal | Logo + form only, no card | |

**User's choice:** Centered card

---

## Auth background

| Option | Description | Selected |
|--------|-------------|----------|
| Subtle gradient | Soft brand-color gradient behind the card | ✓ |
| Plain light gray | Flat neutral background | |
| White | Pure white | |

**User's choice:** Subtle gradient

---

## Auth error UX

| Option | Description | Selected |
|--------|-------------|----------|
| Inline below the field | Red helper text under the specific field that failed | ✓ |
| Error banner in card | Red alert bar at top of card | |
| Both | Field-level inline + card-level banner for server errors | |

**User's choice:** Inline below the field

---

## Password strength indicator

| Option | Description | Selected |
|--------|-------------|----------|
| Yes — strength bar | Colored bar below password field, red → green | ✓ |
| No — keep it simple | Validate on submit only | |
| Claude's discretion | Use standard stack approach | |

**User's choice:** Yes — strength bar (on sign-up page)

---

## Post-reset redirect

| Option | Description | Selected |
|--------|-------------|----------|
| Login page with success message | Redirect to /login with confirmation | ✓ |
| Dashboard directly | Auto-login after reset | |
| Claude's discretion | No preference | |

**User's choice:** Login page with success message

---

## Submit button loading state

| Option | Description | Selected |
|--------|-------------|----------|
| Button spinner | Spinner replaces text, button disabled | ✓ |
| Full form disabled | All fields + button grayed out | |
| Claude's discretion | Handle as appropriate | |

**User's choice:** Button spinner

---

## Back to home link

| Option | Description | Selected |
|--------|-------------|----------|
| Yes — subtle back link | Small muted link to public landing page | ✓ |
| No — standalone auth pages | No escape hatch | |
| Claude's discretion | No preference | |

**User's choice:** Yes — subtle back link

---

## Card border style

| Option | Description | Selected |
|--------|-------------|----------|
| Box shadow only | Card floats via shadow, no hard border | ✓ |
| Border + subtle shadow | 1px border + light shadow | |
| Claude's discretion | Match what looks best with gradient | |

**User's choice:** Box shadow only

---

## Logo treatment

| Option | Description | Selected |
|--------|-------------|----------|
| Text logo only | App name as styled text | ✓ |
| Icon + text | Small icon/SVG beside app name | |
| Claude's discretion | Use placeholder, swap later | |

**User's choice:** Text logo only

---

## Account toggle link placement

| Option | Description | Selected |
|--------|-------------|----------|
| Below the card | Muted text beneath the card | ✓ |
| Inside the card bottom | Inside card with separator | |
| Claude's discretion | No preference | |

**User's choice:** Below the card

---

## Claude's Discretion

- Post-signup redirect (new user after first signup)
- profiles table schema fields beyond id/email
- Card border radius, button style, spacing

## Deferred Ideas

None
