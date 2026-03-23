# Research: Stripe Subscription Integration

**Project:** Carousel Creator SaaS
**Focus:** Free + Pro tier model with Stripe + Supabase
**Researched:** 2026-03-23
**Overall confidence:** HIGH (Stripe API, Next.js App Router, Supabase RLS — all well-established patterns through Aug 2025)

---

## 1. Stripe Products + Prices Setup

### Free Tier Approach

**Recommendation:** Do NOT create a Stripe Product for Free. Free is just "no active subscription."

The canonical pattern for Free + Pro SaaS:
- One Stripe Product: "Pro"
- One (or more) Stripe Price objects attached to it: monthly and/or annual
- Free users exist in your DB with `subscription_tier = 'free'` and no Stripe Customer ID (or a Customer with no active subscription)

**Why not a free Stripe product:**
- Stripe free trials are time-limited; a permanent free tier is just "not subscribed"
- Creating a $0 subscription creates unnecessary webhook noise and complexity
- Simpler DB query: `tier = 'pro'` means they pay; everything else is free

### Stripe Dashboard Setup

```
Product: "Pro Plan"
  Price (monthly): $X/month — price_xxxxxxxxxxxxxxxx
  Price (annual):  $Y/year  — price_yyyyyyyyyyyyyyyy
```

Store price IDs in environment variables:
```env
STRIPE_PRO_MONTHLY_PRICE_ID=price_xxxxxxxxxxxxxxxx
STRIPE_PRO_ANNUAL_PRICE_ID=price_yyyyyyyyyyyyyyyy
```

### Stripe Customer Object

Create a Stripe Customer when the user upgrades (or at signup if you want to track free users in Stripe). Store `stripe_customer_id` on the user record in Supabase.

**Recommendation:** Create the Customer at upgrade time, not signup. Keeps Stripe clean and reduces API calls.

---

## 2. Checkout vs Elements vs Customer Portal

### Verdict: Stripe Checkout + Customer Portal

For a simple 2-tier SaaS, avoid Stripe Elements. Here is why:

| Option | When to Use | Verdict for This Project |
|--------|-------------|--------------------------|
| **Stripe Checkout** | Hosted payment page, fastest to ship | USE THIS for upgrades |
| **Stripe Elements** | Custom embedded payment UI in your app | Overkill — 3-5x more code, PCI scope increases |
| **Customer Portal** | Self-service billing management | USE THIS for subscription management |

### Stripe Checkout Flow

1. User clicks "Upgrade to Pro"
2. Server Action creates a Checkout Session with `mode: 'subscription'`
3. Redirect user to `session.url`
4. Stripe handles payment, sends webhooks
5. On success, redirect to `/dashboard?upgraded=true`

```typescript
// app/actions/billing.ts
'use server'

import Stripe from 'stripe'
import { createClient } from '@/lib/supabase/server'
import { redirect } from 'next/navigation'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function createCheckoutSession(priceId: string) {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) throw new Error('Not authenticated')

  // Get or create stripe_customer_id
  const { data: profile } = await supabase
    .from('profiles')
    .select('stripe_customer_id')
    .eq('id', user.id)
    .single()

  let customerId = profile?.stripe_customer_id

  if (!customerId) {
    const customer = await stripe.customers.create({
      email: user.email,
      metadata: { supabase_user_id: user.id },
    })
    customerId = customer.id

    await supabase
      .from('profiles')
      .update({ stripe_customer_id: customerId })
      .eq('id', user.id)
  }

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    mode: 'subscription',
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard?upgraded=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/pricing`,
    subscription_data: {
      metadata: { supabase_user_id: user.id },
    },
  })

  redirect(session.url!)
}
```

### Stripe Customer Portal Setup

The Customer Portal lets users manage their own subscription: cancel, change plan, update payment method, view invoices. Configure once in Stripe Dashboard under Billing > Customer Portal.

```typescript
// app/actions/billing.ts (continued)

export async function createPortalSession() {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) throw new Error('Not authenticated')

  const { data: profile } = await supabase
    .from('profiles')
    .select('stripe_customer_id')
    .eq('id', user.id)
    .single()

  if (!profile?.stripe_customer_id) throw new Error('No billing account')

  const session = await stripe.billingPortal.sessions.create({
    customer: profile.stripe_customer_id,
    return_url: `${process.env.NEXT_PUBLIC_APP_URL}/dashboard/billing`,
  })

  redirect(session.url)
}
```

Add a "Manage Billing" button in the dashboard that calls `createPortalSession()`.

**Customer Portal Stripe Dashboard config (required before first use):**
- Enable: Cancel subscriptions, Pause subscriptions, Update payment methods, Download invoices
- Business information: your app name, privacy policy URL, terms URL

---

## 3. Webhook Events to Handle

### Critical Events

| Event | When It Fires | What to Sync |
|-------|---------------|--------------|
| `customer.subscription.created` | New subscription activated | Set tier to pro, store subscription_id, current_period_end |
| `customer.subscription.updated` | Plan change, renewal, trial end, cancel scheduled | Re-sync status, period_end, cancel_at_period_end |
| `customer.subscription.deleted` | Subscription fully cancelled/expired | Downgrade to free tier |
| `invoice.payment_failed` | Payment failed, subscription at risk | Set payment_status to failed, trigger dunning email |
| `invoice.payment_succeeded` | Successful renewal | Update current_period_end, reset payment_status |
| `checkout.session.completed` | Checkout finished | Fallback sync if subscription webhook delayed |

### Webhook Handler Pattern

```typescript
// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe'
import { headers } from 'next/headers'
import { createServiceClient } from '@/lib/supabase/service'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function POST(req: Request) {
  const body = await req.text()
  const signature = headers().get('stripe-signature')!

  let event: Stripe.Event

  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch {
    return new Response('Webhook signature verification failed', { status: 400 })
  }

  const supabase = createServiceClient() // service role — bypasses RLS

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated': {
      const subscription = event.data.object as Stripe.Subscription
      await syncSubscription(supabase, subscription)
      break
    }

    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription
      await supabase
        .from('subscriptions')
        .update({
          status: 'canceled',
          tier: 'free',
          stripe_subscription_id: null,
          current_period_end: null,
        })
        .eq('stripe_customer_id', subscription.customer as string)
      break
    }

    case 'invoice.payment_failed': {
      const invoice = event.data.object as Stripe.Invoice
      await supabase
        .from('subscriptions')
        .update({ payment_status: 'failed' })
        .eq('stripe_customer_id', invoice.customer as string)
      break
    }

    case 'invoice.payment_succeeded': {
      const invoice = event.data.object as Stripe.Invoice
      if (invoice.subscription) {
        const sub = await stripe.subscriptions.retrieve(
          invoice.subscription as string
        )
        await syncSubscription(supabase, sub)
      }
      break
    }
  }

  return new Response('ok', { status: 200 })
}

async function syncSubscription(
  supabase: ReturnType<typeof createServiceClient>,
  subscription: Stripe.Subscription
) {
  const customerId = subscription.customer as string
  const priceId = subscription.items.data[0].price.id

  const tier =
    priceId === process.env.STRIPE_PRO_MONTHLY_PRICE_ID ||
    priceId === process.env.STRIPE_PRO_ANNUAL_PRICE_ID
      ? 'pro'
      : 'free'

  await supabase
    .from('subscriptions')
    .upsert(
      {
        stripe_customer_id: customerId,
        stripe_subscription_id: subscription.id,
        status: subscription.status,
        tier,
        price_id: priceId,
        current_period_start: new Date(
          subscription.current_period_start * 1000
        ).toISOString(),
        current_period_end: new Date(
          subscription.current_period_end * 1000
        ).toISOString(),
        cancel_at_period_end: subscription.cancel_at_period_end,
        payment_status: 'ok',
      },
      { onConflict: 'stripe_customer_id' }
    )
}
```

**Critical webhook setup notes:**
- Use `stripe.webhooks.constructEvent()` with raw body — middleware that parses JSON first will break signature verification
- The route must NOT be behind auth middleware
- Use a Supabase service role client (bypasses RLS) in webhook handlers — webhooks are not user-authenticated requests
- Return `200` quickly; do heavy work async or via queue if needed (Stripe retries on non-2xx for up to 3 days)

### Local Webhook Testing

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

This gives you a local `STRIPE_WEBHOOK_SECRET` for development.

---

## 4. Supabase Schema

### Tables

#### profiles (extends auth.users)

```sql
create table public.profiles (
  id uuid references auth.users(id) on delete cascade primary key,
  email text,
  stripe_customer_id text unique,
  created_at timestamptz default now()
);
```

#### subscriptions

```sql
create table public.subscriptions (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade,
  stripe_customer_id text unique not null,
  stripe_subscription_id text unique,
  tier text not null default 'free' check (tier in ('free', 'pro')),
  status text not null default 'active',
  -- Stripe subscription statuses: active, trialing, past_due, canceled, unpaid, paused
  price_id text,
  current_period_start timestamptz,
  current_period_end timestamptz,
  cancel_at_period_end boolean default false,
  payment_status text default 'ok' check (payment_status in ('ok', 'failed')),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
```

**Design decision:** Separate `subscriptions` table (not embedding on `profiles`) for:
- Clean separation of billing concerns
- Easier to query tier without joining profile data
- Simpler upsert from webhook handler (key on `stripe_customer_id`)

### Linking webhook data to user_id

The webhook fires with a Stripe Customer ID. You need `user_id` to update the subscriptions table. Two approaches:

**Option A (recommended):** Look up `user_id` via `profiles.stripe_customer_id`

```typescript
const { data: profile } = await supabase
  .from('profiles')
  .select('id')
  .eq('stripe_customer_id', customerId)
  .single()
// use profile.id as user_id
```

**Option B:** Embed `supabase_user_id` in Stripe Customer metadata (set at Customer creation time, read from `subscription.metadata` or `customer.metadata`).

Use Option A — it's the authoritative source. Option B is a useful backup.

### RLS Policies

```sql
-- profiles: users can only read/update their own row
alter table public.profiles enable row level security;

create policy "Users can view own profile"
  on public.profiles for select
  using (auth.uid() = id);

create policy "Users can update own profile"
  on public.profiles for update
  using (auth.uid() = id);

-- subscriptions: users can only read their own subscription
alter table public.subscriptions enable row level security;

create policy "Users can view own subscription"
  on public.subscriptions for select
  using (auth.uid() = user_id);

-- No insert/update policy for users — only service role (webhooks) writes here
```

**Critical:** The webhook handler uses the Supabase service role key, which bypasses RLS. Never expose the service role key to the client.

### Trigger: auto-create profile on signup

```sql
create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.profiles (id, email)
  values (new.id, new.email);

  insert into public.subscriptions (user_id, stripe_customer_id, tier, status)
  values (new.id, 'pending_' || new.id, 'free', 'active');
  -- stripe_customer_id gets updated when user actually upgrades

  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

**Alternative to placeholder `stripe_customer_id`:** Make `stripe_customer_id` nullable and handle the null case in queries. Either approach works; nullable is cleaner.

---

## 5. Enforcing Usage Limits

### Usage Limits Definition

Define limits in a single config object — the canonical source of truth:

```typescript
// lib/config/tiers.ts
export const TIER_LIMITS = {
  free: {
    carousels_per_month: 5,
    templates: 3,
  },
  pro: {
    carousels_per_month: Infinity, // or a high number like 1000
    templates: Infinity,
  },
} as const

export type Tier = keyof typeof TIER_LIMITS
```

### Server Action Enforcement Pattern

Check limits in Server Actions before expensive operations. Do NOT rely on client-side checks.

```typescript
// lib/subscriptions/get-user-tier.ts
import { createClient } from '@/lib/supabase/server'

export async function getUserTier(): Promise<'free' | 'pro'> {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return 'free'

  const { data } = await supabase
    .from('subscriptions')
    .select('tier')
    .eq('user_id', user.id)
    .single()

  return (data?.tier as 'free' | 'pro') ?? 'free'
}
```

```typescript
// app/actions/carousels.ts
'use server'

import { getUserTier } from '@/lib/subscriptions/get-user-tier'
import { TIER_LIMITS } from '@/lib/config/tiers'
import { createClient } from '@/lib/supabase/server'

export async function generateCarousel(input: CarouselInput) {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) throw new Error('Not authenticated')

  const tier = await getUserTier()
  const limit = TIER_LIMITS[tier].carousels_per_month

  // Count this month's carousels
  const startOfMonth = new Date()
  startOfMonth.setDate(1)
  startOfMonth.setHours(0, 0, 0, 0)

  const { count } = await supabase
    .from('carousels')
    .select('*', { count: 'exact', head: true })
    .eq('user_id', user.id)
    .gte('created_at', startOfMonth.toISOString())

  if (count !== null && count >= limit) {
    return {
      error: 'limit_reached',
      message: `Free plan allows ${limit} carousels per month. Upgrade to Pro for unlimited.`,
    }
  }

  // Proceed with generation...
}
```

### API Route Enforcement (if needed)

For any API routes that trigger generation:

```typescript
// app/api/generate/route.ts
import { createClient } from '@/lib/supabase/server'
import { getUserTier } from '@/lib/subscriptions/get-user-tier'

export async function POST(req: Request) {
  const supabase = createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return Response.json({ error: 'Unauthorized' }, { status: 401 })

  const tier = await getUserTier()
  // same limit check as server action
}
```

### Middleware: Protect Premium Routes

For routes that are entirely Pro-only (e.g., advanced settings pages), use middleware:

```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })
  const { data: { session } } = await supabase.auth.getSession()

  // Protect all /dashboard routes
  if (req.nextUrl.pathname.startsWith('/dashboard')) {
    if (!session) {
      return NextResponse.redirect(new URL('/login', req.url))
    }
  }

  return res
}

export const config = {
  matcher: ['/dashboard/:path*'],
}
```

**Do not** do tier checks in middleware — middleware runs on every request and hitting Supabase for subscription status on every request is too slow. Do tier checks at the action/API level.

### UI: Limit Indicators

Show the usage limit in the UI so users know where they stand:

```typescript
// app/dashboard/page.tsx (Server Component)
async function DashboardPage() {
  const supabase = createClient()
  const tier = await getUserTier()
  const limit = TIER_LIMITS[tier].carousels_per_month

  const startOfMonth = new Date()
  startOfMonth.setDate(1)
  const { count } = await supabase
    .from('carousels')
    .select('*', { count: 'exact', head: true })
    .eq('user_id', user.id)
    .gte('created_at', startOfMonth.toISOString())

  return (
    <UsageBadge
      used={count ?? 0}
      limit={limit}
      tier={tier}
    />
  )
}
```

---

## 6. Customer Portal Setup

### What the Customer Portal Handles (Automatically)

Once configured in Stripe Dashboard, the Customer Portal provides:
- Cancel subscription (immediate or at period end)
- Update payment method (card, bank)
- View and download invoices
- View upcoming invoice
- Switch between monthly/annual (if configured)

### Configuration Checklist (Stripe Dashboard → Billing → Customer Portal)

- [x] Allow customers to cancel subscriptions — YES
- [x] Cancellation behavior — "Cancel at end of billing period" (not immediate)
- [x] Allow customers to update subscriptions — YES (if offering monthly/annual)
- [x] Allow customers to update payment methods — YES
- [x] Invoice history — YES
- [x] Set your privacy policy and terms of service URLs
- [x] Set your business name and support contact

### Triggering the Portal from Your App

```typescript
// app/dashboard/billing/page.tsx
import { createPortalSession } from '@/app/actions/billing'

export default function BillingPage() {
  return (
    <form action={createPortalSession}>
      <button type="submit">Manage Billing</button>
    </form>
  )
}
```

The `createPortalSession` Server Action (defined in section 2) handles the redirect.

### Handling Cancel at Period End

When a user cancels via the portal, Stripe fires `customer.subscription.updated` with `cancel_at_period_end: true`. The subscription stays `active` until the period ends, then fires `customer.subscription.deleted`.

Your sync function already handles this — `cancel_at_period_end` is synced to the DB. Show users a "Your Pro plan ends on [date]" notice when `cancel_at_period_end = true` and `tier = 'pro'`.

---

## 7. Environment Variables

```env
# Stripe
STRIPE_SECRET_KEY=sk_live_...           # sk_test_... for dev
STRIPE_PUBLISHABLE_KEY=pk_live_...      # pk_test_... for dev
STRIPE_WEBHOOK_SECRET=whsec_...         # from `stripe listen` in dev, from Stripe Dashboard in prod
STRIPE_PRO_MONTHLY_PRICE_ID=price_...
STRIPE_PRO_ANNUAL_PRICE_ID=price_...    # optional if monthly-only

# App
NEXT_PUBLIC_APP_URL=https://yourapp.com # http://localhost:3000 in dev
```

---

## 8. Stripe Library Version

Use the official `stripe` npm package. As of 2025, the current major version is v14/v15.

```bash
npm install stripe
npm install -D @types/stripe  # usually bundled with stripe package now
```

The `stripe` package ships TypeScript types built-in — no separate `@types/stripe` needed from v10+.

---

## 9. Testing Stripe Locally

### Test Card Numbers

| Scenario | Card Number |
|----------|-------------|
| Success | 4242 4242 4242 4242 |
| Requires auth (3DS) | 4000 0025 0000 3155 |
| Payment declined | 4000 0000 0000 9995 |
| Payment fails after trial | 4000 0000 0000 0341 |

Use any future expiry date, any 3-digit CVC, any ZIP.

### Stripe CLI for Webhook Testing

```bash
# Install
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward webhooks to local dev server
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Trigger specific events for testing
stripe trigger customer.subscription.created
stripe trigger invoice.payment_failed
```

---

## 10. Architecture Summary

```
User clicks "Upgrade"
  → Server Action: createCheckoutSession()
    → stripe.checkout.sessions.create()
    → redirect to Stripe-hosted checkout page
      → User pays
        → Stripe fires: checkout.session.completed
                        customer.subscription.created
          → /api/webhooks/stripe (our handler)
            → syncSubscription()
              → upsert to subscriptions table (service role)
                → User tier updated to 'pro'

User generates a carousel
  → Server Action: generateCarousel()
    → getUserTier() → 'pro'
    → TIER_LIMITS[tier] → unlimited
    → proceed with n8n webhook call

User clicks "Manage Billing"
  → Server Action: createPortalSession()
    → stripe.billingPortal.sessions.create()
    → redirect to Stripe Customer Portal

User cancels in portal
  → Stripe fires: customer.subscription.updated (cancel_at_period_end: true)
  → Stripe fires: customer.subscription.deleted (at period end)
    → /api/webhooks/stripe → tier downgraded to 'free'
```

---

## Key Decisions for This Project

| Decision | Recommendation | Rationale |
|----------|---------------|-----------|
| Free tier in Stripe | No — just "no subscription" | Simplest, no webhook noise |
| Checkout vs Elements | Stripe Checkout | Fastest to ship, PCI handled by Stripe |
| Portal self-service | Yes — use Customer Portal | No need to build cancel/manage flows |
| Subscription table | Separate from profiles | Clean billing separation, easier upsert |
| Tier enforcement | Server Actions + API routes | Never trust client; middleware too slow for DB calls |
| Usage counting | Monthly carousel count query | Simple, accurate, reset-free |

---

## Pitfalls

| Pitfall | Prevention |
|---------|------------|
| JSON-parsing middleware breaking webhook signature verification | Ensure `/api/webhooks/stripe` reads raw body; exclude from body-parser middleware |
| Using anon Supabase key in webhook handler | Always use service role client for webhook DB writes |
| Checking tier client-side only | All limit checks must be server-side |
| Not handling `cancel_at_period_end` | User thinks they're still Pro after cancelling; sync this field |
| Missing `invoice.payment_succeeded` handler | current_period_end won't update on renewal |
| Hardcoding price IDs | Use env vars; price IDs differ between test and live mode |
| Forgetting to set `STRIPE_WEBHOOK_SECRET` | Webhooks will always 400; use `stripe listen` output for local dev |

---

## Sources

- Stripe API reference: https://stripe.com/docs/api (HIGH confidence — official)
- Stripe Checkout docs: https://stripe.com/docs/payments/checkout (HIGH confidence — official)
- Stripe Customer Portal docs: https://stripe.com/docs/billing/subscriptions/customer-portal (HIGH confidence — official)
- Stripe webhook events reference: https://stripe.com/docs/api/events/types (HIGH confidence — official)
- Stripe CLI docs: https://stripe.com/docs/stripe-cli (HIGH confidence — official)
- Supabase RLS docs: https://supabase.com/docs/guides/auth/row-level-security (HIGH confidence — official)
- Next.js App Router Server Actions: https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations (HIGH confidence — official)
- stripe npm package: https://github.com/stripe/stripe-node (HIGH confidence — official)
