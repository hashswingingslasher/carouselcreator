# Next.js SaaS Architecture Research

**Project:** Multi-tenant Social Media Carousel Creator SaaS
**Stack:** Next.js (App Router) + Supabase + Stripe
**Researched:** 2026-03-23
**Sources:** Official Next.js docs (v16.2.1, last updated 2026-03-20), Supabase docs (training data, MEDIUM confidence), Stripe docs (training data, MEDIUM confidence)

---

## CRITICAL VERSION NOTE: middleware.ts is Deprecated

**Next.js v16.0.0 deprecated `middleware.ts` and renamed it to `proxy.ts`.**

All middleware code in this project must use `proxy.ts` (not `middleware.ts`). The exported function name changes from `middleware` to `proxy`. A codemod exists:

```bash
npx @next/codemod@canary middleware-to-proxy .
```

This affects every SaaS tutorial and blog post written before 2026 — they will all reference `middleware.ts`. Treat those references as outdated; use `proxy.ts` instead.

---

## 1. Next.js App Router SaaS Folder Structure

### Route Group Strategy

Route groups use `(folderName)` syntax. The folder name is excluded from the URL path. Use them to partition the app into sections that share layouts without affecting URLs.

**Recommended structure for this SaaS:**

```
app/
├── (marketing)/               # Public-facing pages, no auth required
│   ├── layout.tsx             # Marketing layout (nav, footer)
│   ├── page.tsx               # Landing page (/)
│   ├── pricing/
│   │   └── page.tsx           # /pricing
│   └── blog/
│       └── page.tsx           # /blog
│
├── (auth)/                    # Auth flow pages
│   ├── layout.tsx             # Auth layout (centered card, no nav)
│   ├── login/
│   │   └── page.tsx           # /login
│   ├── signup/
│   │   └── page.tsx           # /signup
│   └── callback/
│       └── route.ts           # /callback (Supabase auth callback)
│
├── (dashboard)/               # Protected dashboard (requires auth)
│   ├── layout.tsx             # Dashboard layout (sidebar, user nav)
│   ├── dashboard/
│   │   └── page.tsx           # /dashboard (home/overview)
│   ├── brand/
│   │   └── page.tsx           # /brand (brand profile management)
│   ├── carousels/
│   │   ├── page.tsx           # /carousels (list)
│   │   ├── new/
│   │   │   └── page.tsx       # /carousels/new (trigger n8n webhook)
│   │   └── [id]/
│   │       └── page.tsx       # /carousels/[id] (view/edit)
│   └── settings/
│       ├── page.tsx           # /settings
│       └── billing/
│           └── page.tsx       # /settings/billing (Stripe portal)
│
├── api/
│   ├── webhooks/
│   │   └── stripe/
│   │       └── route.ts       # POST /api/webhooks/stripe
│   └── n8n/
│       └── callback/
│           └── route.ts       # POST /api/n8n/callback (receive results)
│
└── layout.tsx                 # Root layout (html, body, providers)
```

### Key Structural Decisions

**Multiple root layouts via route groups.** Navigation between routes in different root layouts triggers a full page reload. For this SaaS, use a single root `app/layout.tsx` and let route groups share layouts without separate root layouts. The full reload penalty is not worth the complexity for two or three app sections.

**Route groups for layout, not URLs.** `/dashboard` is the URL regardless of which route group contains it. Route groups only affect which `layout.tsx` wraps the page.

**Co-locate API routes with their consumers.** `app/api/webhooks/stripe/route.ts` is clearly owned by the billing concern. Avoid a flat `app/api/` directory that becomes a dumping ground.

### Server vs Client Component Boundary

Default is Server Component. Add `'use client'` only when you need:
- `useState`, `useEffect`, or other hooks
- Browser event handlers (`onClick`, `onChange`)
- Client-only browser APIs

For this SaaS, most dashboard pages can be Server Components fetching data directly. Interactive carousel creator UI will be Client Components.

---

## 2. Supabase Auth + Row Level Security for Multi-Tenant SaaS

**Confidence: MEDIUM** — Based on Supabase docs patterns from training data. Verify against current Supabase v2 docs before implementation.

### Auth Setup with Next.js App Router

Supabase provides `@supabase/ssr` (the current package — `@supabase/auth-helpers-nextjs` is deprecated) for App Router integration.

**Three Supabase client types — use the right one:**

| Client Type | Where Used | Creates |
|-------------|-----------|---------|
| `createBrowserClient()` | Client Components only | Browser-side client |
| `createServerClient()` | Server Components, Route Handlers, Server Actions | Server-side client (reads cookies) |
| `createServerClient()` with cookie write | Proxy/middleware (`proxy.ts`) | Session refresh client |

**`lib/supabase/server.ts`:**
```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // setAll called from Server Component — cookies() is read-only there
            // The proxy.ts middleware handles session refresh
          }
        },
      },
    }
  )
}
```

**`lib/supabase/middleware.ts` (helper for proxy.ts):**
```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  // Refresh session — must call getUser() to trigger token refresh
  const { data: { user } } = await supabase.auth.getUser()

  return { supabaseResponse, user }
}
```

### Row Level Security (RLS) Patterns

**Always enable RLS on every table.** Disabling RLS on a table with `anon` key access exposes all rows to any authenticated user.

```sql
-- Enable RLS on every table
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.brand_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.carousels ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.subscriptions ENABLE ROW LEVEL SECURITY;
```

**Core pattern: user-owned data.** The `auth.uid()` function returns the ID of the currently authenticated user from the JWT.

```sql
-- profiles: users can only read and update their own profile
CREATE POLICY "Users can view own profile"
  ON public.profiles FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
  ON public.profiles FOR UPDATE
  USING (auth.uid() = id);

-- Trigger to auto-create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.profiles (id, email, created_at)
  VALUES (new.id, new.email, now());
  RETURN new;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

**Carousels: scoped to user:**
```sql
CREATE POLICY "Users can view own carousels"
  ON public.carousels FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own carousels"
  ON public.carousels FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own carousels"
  ON public.carousels FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own carousels"
  ON public.carousels FOR DELETE
  USING (auth.uid() = user_id);
```

**Subscriptions table: written by service role only, read by user:**
```sql
-- Users can read their own subscription
CREATE POLICY "Users can view own subscription"
  ON public.subscriptions FOR SELECT
  USING (auth.uid() = user_id);

-- No INSERT/UPDATE/DELETE policies for users
-- Stripe webhook uses service role key (bypasses RLS)
-- This means only your webhook handler can write subscription data
```

### Schema for This SaaS

```sql
-- Core user profile (extends auth.users)
CREATE TABLE public.profiles (
  id          UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  email       TEXT NOT NULL,
  full_name   TEXT,
  avatar_url  TEXT,
  created_at  TIMESTAMPTZ DEFAULT now()
);

-- Brand profile (one per user for MVP)
CREATE TABLE public.brand_profiles (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  brand_name  TEXT NOT NULL,
  logo_url    TEXT,
  colors      JSONB DEFAULT '{}',
  fonts       JSONB DEFAULT '{}',
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);
-- One brand profile per user (for MVP)
CREATE UNIQUE INDEX brand_profiles_user_id_idx ON public.brand_profiles(user_id);

-- Stripe subscription sync
CREATE TABLE public.subscriptions (
  id                   UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id              UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL UNIQUE,
  stripe_customer_id   TEXT UNIQUE,
  stripe_subscription_id TEXT UNIQUE,
  plan                 TEXT NOT NULL DEFAULT 'free', -- 'free' | 'pro'
  status               TEXT NOT NULL DEFAULT 'active', -- Stripe status values
  current_period_end   TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT false,
  created_at           TIMESTAMPTZ DEFAULT now(),
  updated_at           TIMESTAMPTZ DEFAULT now()
);

-- Carousels
CREATE TABLE public.carousels (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id     UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  title       TEXT NOT NULL,
  status      TEXT NOT NULL DEFAULT 'pending', -- 'pending' | 'generating' | 'ready' | 'failed'
  slides      JSONB DEFAULT '[]',
  prompt      TEXT,
  webhook_job_id TEXT, -- n8n job reference
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);
```

### Service Role Key vs Anon Key

- **Anon key (`NEXT_PUBLIC_SUPABASE_ANON_KEY`):** Use in browser clients and server clients acting on behalf of a user. Subject to RLS.
- **Service role key (`SUPABASE_SERVICE_ROLE_KEY`):** Bypasses RLS entirely. Use ONLY in server-side code (webhook handlers, server actions that need cross-user operations). Never expose to client. Never prefix with `NEXT_PUBLIC_`.

```typescript
// For Stripe webhook handler — needs to write to subscriptions
// regardless of which user is "logged in"
import { createClient } from '@supabase/supabase-js'

const supabaseAdmin = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!, // server-only
)
```

---

## 3. Stripe Subscription Integration

**Confidence: MEDIUM** — Based on Stripe documentation patterns from training data. Verify Stripe SDK version and latest event names before implementation.

### Subscription Lifecycle Events to Handle

| Event | When | Action |
|-------|------|--------|
| `checkout.session.completed` | User completes checkout | Create subscription record, set plan to 'pro' |
| `customer.subscription.updated` | Plan change, renewal | Update status, current_period_end |
| `customer.subscription.deleted` | Cancellation processed | Set plan to 'free', clear subscription ID |
| `invoice.payment_succeeded` | Successful renewal | Update current_period_end |
| `invoice.payment_failed` | Failed payment | Update status to 'past_due' |

### Webhook Route Handler

```typescript
// app/api/webhooks/stripe/route.ts
import { headers } from 'next/headers'
import Stripe from 'stripe'
import { createClient } from '@supabase/supabase-js'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

// Service role client — bypasses RLS, safe on server only
const supabaseAdmin = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
)

export async function POST(request: Request) {
  // 1. Read raw body — CRITICAL: must use request.text(), not request.json()
  // Stripe signature verification requires the raw, unparsed body bytes
  const body = await request.text()
  const headersList = await headers()
  const signature = headersList.get('stripe-signature')

  if (!signature) {
    return new Response('Missing stripe-signature header', { status: 400 })
  }

  // 2. Verify webhook signature
  let event: Stripe.Event
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )
  } catch (err) {
    console.error('Webhook signature verification failed:', err)
    return new Response('Webhook signature verification failed', { status: 400 })
  }

  // 3. Handle events idempotently
  // Stripe may deliver the same event more than once — use upsert, not insert
  try {
    switch (event.type) {
      case 'checkout.session.completed': {
        const session = event.data.object as Stripe.Checkout.Session
        await handleCheckoutCompleted(session)
        break
      }
      case 'customer.subscription.updated': {
        const subscription = event.data.object as Stripe.Subscription
        await handleSubscriptionUpdated(subscription)
        break
      }
      case 'customer.subscription.deleted': {
        const subscription = event.data.object as Stripe.Subscription
        await handleSubscriptionDeleted(subscription)
        break
      }
      case 'invoice.payment_succeeded': {
        const invoice = event.data.object as Stripe.Invoice
        await handleInvoiceSucceeded(invoice)
        break
      }
      case 'invoice.payment_failed': {
        const invoice = event.data.object as Stripe.Invoice
        await handleInvoiceFailed(invoice)
        break
      }
      default:
        // Unhandled event type — return 200 to acknowledge receipt
        // Stripe will retry if you return non-2xx
        break
    }
  } catch (err) {
    console.error(`Error handling event ${event.type}:`, err)
    // Return 500 to trigger Stripe retry
    return new Response('Webhook handler failed', { status: 500 })
  }

  return new Response('OK', { status: 200 })
}

async function handleCheckoutCompleted(session: Stripe.Checkout.Session) {
  if (session.mode !== 'subscription') return

  // Retrieve the full subscription object
  const subscription = await stripe.subscriptions.retrieve(
    session.subscription as string
  )

  // The client_reference_id should be set to user's Supabase ID
  // when creating the checkout session
  const userId = session.client_reference_id
  if (!userId) throw new Error('No client_reference_id on checkout session')

  await supabaseAdmin
    .from('subscriptions')
    .upsert({
      user_id: userId,
      stripe_customer_id: session.customer as string,
      stripe_subscription_id: subscription.id,
      plan: 'pro',
      status: subscription.status,
      current_period_end: new Date(
        subscription.current_period_end * 1000
      ).toISOString(),
      cancel_at_period_end: subscription.cancel_at_period_end,
      updated_at: new Date().toISOString(),
    }, {
      onConflict: 'user_id'
    })
}

async function handleSubscriptionUpdated(subscription: Stripe.Subscription) {
  // Look up user by stripe_customer_id
  const { data, error } = await supabaseAdmin
    .from('subscriptions')
    .select('user_id')
    .eq('stripe_customer_id', subscription.customer as string)
    .single()

  if (error || !data) return

  const plan = subscription.status === 'active' ? 'pro' : 'free'

  await supabaseAdmin
    .from('subscriptions')
    .update({
      status: subscription.status,
      plan,
      current_period_end: new Date(
        subscription.current_period_end * 1000
      ).toISOString(),
      cancel_at_period_end: subscription.cancel_at_period_end,
      updated_at: new Date().toISOString(),
    })
    .eq('user_id', data.user_id)
}

async function handleSubscriptionDeleted(subscription: Stripe.Subscription) {
  await supabaseAdmin
    .from('subscriptions')
    .update({
      plan: 'free',
      status: 'canceled',
      stripe_subscription_id: null,
      cancel_at_period_end: false,
      updated_at: new Date().toISOString(),
    })
    .eq('stripe_subscription_id', subscription.id)
}

async function handleInvoiceSucceeded(invoice: Stripe.Invoice) {
  if (!invoice.subscription) return
  const subscription = await stripe.subscriptions.retrieve(
    invoice.subscription as string
  )
  await supabaseAdmin
    .from('subscriptions')
    .update({
      status: subscription.status,
      current_period_end: new Date(
        subscription.current_period_end * 1000
      ).toISOString(),
      updated_at: new Date().toISOString(),
    })
    .eq('stripe_subscription_id', invoice.subscription as string)
}

async function handleInvoiceFailed(invoice: Stripe.Invoice) {
  if (!invoice.subscription) return
  await supabaseAdmin
    .from('subscriptions')
    .update({
      status: 'past_due',
      updated_at: new Date().toISOString(),
    })
    .eq('stripe_subscription_id', invoice.subscription as string)
}
```

### Creating a Checkout Session (Server Action)

```typescript
// app/actions/billing.ts
'use server'

import Stripe from 'stripe'
import { redirect } from 'next/navigation'
import { createClient } from '@/lib/supabase/server'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)

export async function createCheckoutSession() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) {
    redirect('/login')
  }

  // Get or create Stripe customer
  const { data: subscription } = await supabase
    .from('subscriptions')
    .select('stripe_customer_id')
    .eq('user_id', user.id)
    .single()

  let customerId = subscription?.stripe_customer_id

  if (!customerId) {
    const customer = await stripe.customers.create({
      email: user.email,
      metadata: { supabase_user_id: user.id },
    })
    customerId = customer.id
  }

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    client_reference_id: user.id, // Used to link back to Supabase user in webhook
    mode: 'subscription',
    payment_method_types: ['card'],
    line_items: [{
      price: process.env.STRIPE_PRO_PRICE_ID!,
      quantity: 1,
    }],
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing?success=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing?canceled=true`,
    allow_promotion_codes: true,
  })

  redirect(session.url!)
}

export async function createBillingPortalSession() {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) redirect('/login')

  const { data: subscription } = await supabase
    .from('subscriptions')
    .select('stripe_customer_id')
    .eq('user_id', user.id)
    .single()

  if (!subscription?.stripe_customer_id) {
    redirect('/settings/billing')
  }

  const portalSession = await stripe.billingPortal.sessions.create({
    customer: subscription.stripe_customer_id,
    return_url: `${process.env.NEXT_PUBLIC_APP_URL}/settings/billing`,
  })

  redirect(portalSession.url)
}
```

---

## 4. Proxy (Middleware) Patterns for Access Control

**File name:** `proxy.ts` in project root (next to `app/` directory). This was `middleware.ts` in Next.js v15 and earlier.

### Layered Auth Strategy

The official Next.js recommendation is a two-layer approach:

1. **Proxy (`proxy.ts`):** Fast, optimistic checks using cookie data. Handles redirects for clearly unauthenticated/unauthorized users. Do NOT do database queries here.
2. **Data Access Layer (DAL):** Secure, authoritative checks close to data. Called from Server Components, Server Actions, Route Handlers.

Never rely on Proxy as your sole security layer. A user could have a valid session cookie but a canceled subscription — Proxy won't catch this without a DB query, so the DAL must verify Pro access before returning Pro-gated data.

### Proxy Implementation for This SaaS

```typescript
// proxy.ts (project root — next to app/)
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { updateSession } from '@/lib/supabase/middleware'

// Routes requiring authentication
const PROTECTED_PREFIXES = ['/dashboard', '/brand', '/carousels', '/settings']

// Routes only for unauthenticated users (redirect to dashboard if logged in)
const AUTH_ONLY_ROUTES = ['/login', '/signup']

export async function proxy(request: NextRequest) {
  const { supabaseResponse, user } = await updateSession(request)
  const { pathname } = request.nextUrl

  const isProtected = PROTECTED_PREFIXES.some(prefix =>
    pathname.startsWith(prefix)
  )
  const isAuthOnly = AUTH_ONLY_ROUTES.includes(pathname)

  // Unauthenticated user trying to access protected route
  if (isProtected && !user) {
    const loginUrl = new URL('/login', request.url)
    loginUrl.searchParams.set('next', pathname) // Preserve intended destination
    return NextResponse.redirect(loginUrl)
  }

  // Authenticated user trying to access login/signup
  if (isAuthOnly && user) {
    return NextResponse.redirect(new URL('/dashboard', request.url))
  }

  // Return Supabase's response to ensure session cookies are refreshed
  return supabaseResponse
}

export const config = {
  matcher: [
    // Run on all routes except static files, images, and API routes
    // that handle their own auth (Stripe webhook must NOT be intercepted)
    '/((?!api/webhooks|_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
}
```

### Plan-Based Access in Server Components (DAL Pattern)

For Pro-gated features, check subscription in the DAL — not in Proxy:

```typescript
// lib/dal/subscription.ts
import 'server-only'
import { cache } from 'react'
import { createClient } from '@/lib/supabase/server'
import { redirect } from 'next/navigation'

export const getSubscription = cache(async () => {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) return null

  const { data } = await supabase
    .from('subscriptions')
    .select('plan, status, current_period_end, cancel_at_period_end')
    .eq('user_id', user.id)
    .single()

  // Users without a subscription row are on the free plan
  return data ?? { plan: 'free', status: 'active' }
})

export const requireProPlan = cache(async () => {
  const subscription = await getSubscription()

  const isActive = subscription?.status === 'active' ||
    subscription?.status === 'trialing'
  const isPro = subscription?.plan === 'pro'

  if (!isActive || !isPro) {
    redirect('/settings/billing?upgrade=true')
  }

  return subscription
})
```

**Usage in a Pro-gated page:**
```typescript
// app/(dashboard)/carousels/new/page.tsx
import { requireProPlan } from '@/lib/dal/subscription'

export default async function NewCarouselPage() {
  // This redirects to billing if user is not Pro
  await requireProPlan()

  return <CarouselCreator />
}
```

### Free Tier Limits (Server Action Example)

For soft limits (e.g., Free = 3 carousels), check in the Server Action, not just the UI:

```typescript
// app/actions/carousels.ts
'use server'

import { createClient } from '@/lib/supabase/server'
import { getSubscription } from '@/lib/dal/subscription'
import { redirect } from 'next/navigation'

const FREE_CAROUSEL_LIMIT = 3

export async function createCarousel(formData: FormData) {
  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()

  if (!user) redirect('/login')

  const subscription = await getSubscription()
  const isPro = subscription?.plan === 'pro' &&
    subscription?.status === 'active'

  if (!isPro) {
    // Count existing carousels
    const { count } = await supabase
      .from('carousels')
      .select('*', { count: 'exact', head: true })
      .eq('user_id', user.id)

    if ((count ?? 0) >= FREE_CAROUSEL_LIMIT) {
      return { error: 'Free plan limit reached. Upgrade to Pro for unlimited carousels.' }
    }
  }

  // Proceed with creation
  const { data, error } = await supabase
    .from('carousels')
    .insert({
      user_id: user.id,
      title: formData.get('title') as string,
      prompt: formData.get('prompt') as string,
      status: 'pending',
    })
    .select()
    .single()

  if (error) return { error: error.message }

  // Trigger n8n webhook
  await triggerN8nWebhook(data.id, data.prompt)

  return { data }
}
```

---

## 5. Common Pitfalls and Gotchas

### Pitfall 1: Using `middleware.ts` Instead of `proxy.ts`

**What goes wrong:** Next.js v16+ silently ignores `middleware.ts`. Routes are not protected. No error is thrown.

**Prevention:** Always use `proxy.ts`. Check `package.json` for Next.js version. If starting a new project, it will use v16+. If upgrading from v15, run the codemod.

**Detection:** Deploy with `middleware.ts` and hit `/dashboard` without being logged in — you will not be redirected.

---

### Pitfall 2: Using `request.json()` in Stripe Webhook Handler

**What goes wrong:** Stripe signature verification (`stripe.webhooks.constructEvent`) requires the raw request body as a string or Buffer. If you call `request.json()`, the body is parsed and the raw bytes are lost. Signature verification fails with a 400.

**Prevention:** Always use `await request.text()` in Stripe webhook route handlers. Never use `request.json()`.

```typescript
// WRONG
const body = await request.json() // Destroys raw body

// CORRECT
const body = await request.text() // Preserves raw body for HMAC verification
```

---

### Pitfall 3: Relying on Proxy Alone for Authorization

**What goes wrong:** Proxy only performs optimistic checks from the session cookie. The cookie may say "user is Pro" but the subscription may have been canceled. Direct API calls, Server Actions, and prefetched routes all bypass or work around Proxy.

**Prevention:** Always re-verify authorization in Server Actions and Route Handlers that touch sensitive data. Proxy redirects the browser; your DAL protects your data.

From the official docs: "A matcher change or a refactor that moves a Server Function to a different route can silently remove Proxy coverage. Always verify authentication and authorization inside each Server Function rather than relying on Proxy alone."

---

### Pitfall 4: Auth Checks in Layouts Instead of Pages/DAL

**What goes wrong:** Layout components do not re-render on client-side navigation (partial rendering). An auth check in `app/(dashboard)/layout.tsx` runs on the initial load but NOT when the user navigates between dashboard pages. A stale session could persist.

**Prevention:** Do not put authoritative auth checks in layouts. Put them in:
- The Data Access Layer (`verifySession()` cached with `React.cache`)
- Individual page components or Server Actions

Layouts can fetch and display user data, but the security check must happen closer to the data.

---

### Pitfall 5: Exposing Service Role Key to the Client

**What goes wrong:** If `SUPABASE_SERVICE_ROLE_KEY` is prefixed with `NEXT_PUBLIC_` or used in a Client Component, it is exposed in the browser. The service role key bypasses all RLS — any user can read/write any data.

**Prevention:**
- Never prefix service role key with `NEXT_PUBLIC_`
- Only import service role client in files marked `'use server'` or containing `import 'server-only'`
- The webhook handler is a Route Handler (server-only by default) — safe to use service role key there

---

### Pitfall 6: Not Handling Stripe Webhook Idempotency

**What goes wrong:** Stripe retries webhook delivery if it does not receive a 2xx response within 30 seconds, and on subsequent failures. The same event may be delivered 2-3 times. If your handler inserts a row on `checkout.session.completed`, you get duplicate subscription rows.

**Prevention:** Always use `upsert` with a conflict key, never bare `insert`, for subscription writes. Index your conflict columns.

```typescript
// WRONG
await supabase.from('subscriptions').insert({ user_id, ... })

// CORRECT
await supabase.from('subscriptions').upsert({ user_id, ... }, { onConflict: 'user_id' })
```

---

### Pitfall 7: Supabase Session Not Refreshing

**What goes wrong:** Supabase JWT tokens expire. If `proxy.ts` does not call `supabase.auth.getUser()` (which refreshes the token and sets updated cookies), users get logged out mid-session or see stale auth state in Server Components.

**Prevention:** Always call `supabase.auth.getUser()` in the `updateSession` helper in `proxy.ts` — not `getSession()`. The `getSession()` method reads from the cookie cache and does not make a network request to refresh. `getUser()` validates the token with the Supabase server.

```typescript
// WRONG — Does not refresh token
const { data: { session } } = await supabase.auth.getSession()

// CORRECT — Refreshes token, validates with server
const { data: { user } } = await supabase.auth.getUser()
```

---

### Pitfall 8: Missing `client_reference_id` on Stripe Checkout Session

**What goes wrong:** When `checkout.session.completed` fires, you need to know which Supabase user completed checkout. If `client_reference_id` is not set, you have a subscription in Stripe with no way to link it to a user in your database.

**Prevention:** Always set `client_reference_id: user.id` (Supabase UUID) when creating checkout sessions. Validate it is present in the webhook handler before proceeding.

---

### Pitfall 9: Forgetting to Disable RLS on the `subscriptions` Table for Reads

**What goes wrong:** The `subscriptions` table has RLS enabled, but only a SELECT policy for the user's own row. The webhook handler uses the service role key (bypasses RLS) so it can write. But a Server Action that tries to read subscription status using the anon key will fail silently if the SELECT policy is missing or misconfigured.

**Prevention:** Test RLS policies with the anon key explicitly. Create policies for every operation you need, in every role that needs it.

---

### Pitfall 10: n8n Webhook Callback Security

**What goes wrong:** The `POST /api/n8n/callback` route receives completed carousel data from n8n. If this route is unauthenticated, anyone can POST fake carousel results.

**Prevention:** Use a shared secret. Set a `WEBHOOK_SECRET` env var, include it as a header (`x-webhook-secret`) in the n8n HTTP request node, and verify it in the route handler. Alternatively, restrict n8n's IP via your hosting provider if possible.

```typescript
// app/api/n8n/callback/route.ts
export async function POST(request: Request) {
  const secret = request.headers.get('x-webhook-secret')
  if (secret !== process.env.N8N_WEBHOOK_SECRET) {
    return new Response('Unauthorized', { status: 401 })
  }
  // ... process carousel result
}
```

---

## 6. Environment Variables Checklist

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=           # Safe to expose — public
NEXT_PUBLIC_SUPABASE_ANON_KEY=      # Safe to expose — public (RLS enforces security)
SUPABASE_SERVICE_ROLE_KEY=          # SECRET — server only, bypasses RLS

# Stripe
STRIPE_SECRET_KEY=                  # SECRET — server only
STRIPE_WEBHOOK_SECRET=              # SECRET — for webhook signature verification
STRIPE_PRO_PRICE_ID=                # Price ID for Pro plan (not secret, but not public)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY= # Safe to expose — for Stripe.js on client

# App
NEXT_PUBLIC_APP_URL=                # e.g. https://yourapp.com — for redirect URLs

# n8n
N8N_WEBHOOK_URL=                    # n8n webhook trigger URL
N8N_WEBHOOK_SECRET=                 # SECRET — for verifying n8n callbacks
```

---

## 7. Recommended Package Versions (as of 2026-03)

| Package | Recommended | Notes |
|---------|------------|-------|
| `next` | `^16.x` | App Router stable, proxy.ts (not middleware.ts) |
| `@supabase/supabase-js` | `^2.x` | Current major version |
| `@supabase/ssr` | `^0.x` | Replaces deprecated `@supabase/auth-helpers-nextjs` |
| `stripe` | `^14.x` | Latest SDK, check for v15 before starting |
| `zod` | `^3.x` | Schema validation for forms and webhooks |
| `typescript` | `^5.x` | Required for full Next.js type inference |

**Do not use `@supabase/auth-helpers-nextjs`** — it is deprecated. Use `@supabase/ssr` instead.

---

## 8. Data Access Layer Summary

The recommended pattern for this stack:

```
Request
  └── proxy.ts (optimistic redirect: logged in? correct plan tier from cookie?)
        └── Layout (fetch display data, no auth gates)
              └── Page Component
                    └── DAL function (verifySession + fetch data, authoritative)
                          └── Supabase Server Client (with RLS)
                                └── Database (RLS as final guard)
```

Every layer protects against a different failure mode. None should be skipped.

---

**Confidence Summary:**

| Area | Confidence | Source |
|------|------------|--------|
| Next.js App Router patterns | HIGH | Official docs v16.2.1 (2026-03) |
| proxy.ts (middleware rename) | HIGH | Official docs v16.2.1 |
| Supabase Auth / RLS patterns | MEDIUM | Training data — verify against current @supabase/ssr docs |
| Stripe webhook patterns | MEDIUM | Training data — verify event names and SDK API |
| n8n integration | LOW | General webhook patterns — verify n8n specifics |
