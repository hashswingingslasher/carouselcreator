# Research: n8n Webhook Integration with Next.js

**Project:** Carousel Creator SaaS
**Researched:** 2026-03-23
**Scope:** n8n webhook patterns, async handling, payload structure, Supabase storage, image serving
**Confidence note:** Web search and WebFetch were unavailable in this session. All findings draw on training data (cutoff August 2025) plus official documentation patterns. Confidence levels are assigned per claim. Verify n8n version-specific details against your actual n8n instance.

---

## 1. n8n Webhook Response Modes

### The Core Problem

n8n Webhook nodes have two distinct response modes. Choosing the wrong one is the single most common integration mistake.

**Confidence: HIGH** — This is well-documented n8n core behavior.

### Mode A: "Last Node" / Synchronous

The Webhook node holds the HTTP connection open and responds with whatever data the last node in the workflow produces.

- Default behavior in most n8n versions
- Works only if n8n completes the full workflow before the caller's HTTP timeout
- Safe up to ~25-30 seconds for most HTTP clients
- **Fatal for your use case**: carousel generation takes 30-120s, which will time out the caller

### Mode B: "Respond to Webhook" Node (Recommended for your use case)

n8n provides a dedicated "Respond to Webhook" node that can be placed anywhere in the workflow — including at the very beginning — to send an immediate acknowledgment while the rest of the workflow continues asynchronously.

**Pattern:**
```
[Webhook trigger] → [Respond to Webhook: 202 Accepted] → [rest of generation workflow]
```

The "Respond to Webhook" node is configured with:
- **Response Code:** 202
- **Response Body:** `{ "jobId": "{{ $workflow.id }}-{{ $now }}" }` or a DB-assigned job ID
- **Respond With:** JSON

The workflow then continues in the background and POSTs results back to your app via an HTTP Request node (callback URL pattern).

**Confidence: HIGH** — "Respond to Webhook" node is a first-class n8n node, not a workaround.

### Timeout Reference

| Layer | Default Timeout | Configurable? |
|-------|----------------|---------------|
| n8n Cloud webhook execution | 3 minutes | Via workflow settings (Enterprise) |
| n8n self-hosted | No hard limit by default | Via `EXECUTIONS_TIMEOUT` env var |
| Vercel Serverless Functions | 10 seconds (Hobby), 60s (Pro), 300s (Enterprise) | Via `maxDuration` in vercel.json |
| Next.js `fetch()` default | No timeout (Node.js) | Must set `signal: AbortSignal.timeout(ms)` |
| Browser `fetch()` | No browser-enforced timeout | User navigation breaks it |

**Critical:** Your Next.js API route runs on Vercel. Even on the Pro plan, the 60-second function timeout is a hard ceiling. Carousel generation up to 120 seconds makes synchronous waiting impossible on Vercel. **You must use the async/callback pattern.**

---

## 2. Recommended Architecture: Job + Callback

### Overview

```
Browser → POST /api/generate → Supabase (create job row, status=pending)
                              → POST n8n webhook (fire-and-forget, include callbackUrl)
                              → return { jobId } immediately to browser

n8n workflow:
  Webhook → [acknowledge immediately: 202] → [run generation] → POST /api/webhook/n8n-callback

/api/webhook/n8n-callback:
  → validate secret
  → update Supabase job row (status=complete, imageUrls, postBody)
  → (browser polls or subscribes via Supabase Realtime)
```

### Why This Architecture

1. Vercel function timeout never triggers — your route returns in < 1s
2. No client-side hanging request — user sees "generating..." UI immediately
3. n8n can take as long as it needs
4. Supabase row is the single source of truth — survives browser refresh
5. Callback URL is authenticated — no open endpoint abuse

---

## 3. Request Payload Structure

### Next.js → n8n Payload

Design the payload to be self-contained. n8n should need nothing else from your database.

```typescript
// types/generation.ts

interface CarouselGenerationPayload {
  // Job tracking
  jobId: string;           // UUID, pre-created in your DB
  callbackUrl: string;     // https://yourdomain.com/api/webhooks/n8n-callback
  callbackSecret: string;  // HMAC secret for response validation

  // Generation inputs
  idea: string;            // User's topic/idea text

  template: {
    frontPageUrl: string;   // URL of front page template asset
    contentPageUrl: string; // URL of content page template asset
    ctaPageUrl: string;     // URL of CTA page template asset
  };

  imageStyle: string;      // e.g. "minimalist", "bold", "corporate"

  brand: {
    name: string;
    voice: string;          // e.g. "professional", "conversational"
    product: string;        // What the brand sells/does
    audience: string;       // Target audience description
    colors: {
      primary: string;      // Hex code
      secondary: string;    // Hex code
      accent?: string;
    };
    cta: string;            // e.g. "Book a free call"
  };
}
```

### Next.js API Route: POST /api/generate

```typescript
// app/api/generate/route.ts

import { createClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';
import { randomUUID } from 'crypto';

export const maxDuration = 10; // Keep short — this just creates the job and fires the webhook

export async function POST(req: NextRequest) {
  const supabase = createClient();

  // 1. Auth check
  const { data: { user }, error: authError } = await supabase.auth.getUser();
  if (authError || !user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  // 2. Parse and validate input
  const body = await req.json();
  const { ideaText, templateId, imageStyle } = body;
  if (!ideaText || !templateId || !imageStyle) {
    return NextResponse.json({ error: 'Missing required fields' }, { status: 400 });
  }

  // 3. Fetch brand profile and template (user owns both)
  const [brandResult, templateResult] = await Promise.all([
    supabase
      .from('brands')
      .select('*')
      .eq('user_id', user.id)
      .single(),
    supabase
      .from('templates')
      .select('*')
      .eq('id', templateId)
      .eq('user_id', user.id)
      .single(),
  ]);

  if (brandResult.error || templateResult.error) {
    return NextResponse.json({ error: 'Brand or template not found' }, { status: 404 });
  }

  // 4. Create a job row in Supabase (pending state)
  const jobId = randomUUID();
  const { error: insertError } = await supabase
    .from('carousel_jobs')
    .insert({
      id: jobId,
      user_id: user.id,
      status: 'pending',
      idea_text: ideaText,
      template_id: templateId,
      image_style: imageStyle,
    });

  if (insertError) {
    return NextResponse.json({ error: 'Failed to create job' }, { status: 500 });
  }

  // 5. Build payload for n8n
  const brand = brandResult.data;
  const template = templateResult.data;

  const payload: CarouselGenerationPayload = {
    jobId,
    callbackUrl: `${process.env.NEXT_PUBLIC_APP_URL}/api/webhooks/n8n-callback`,
    callbackSecret: process.env.N8N_CALLBACK_SECRET!,
    idea: ideaText,
    template: {
      frontPageUrl: template.front_page_url,
      contentPageUrl: template.content_page_url,
      ctaPageUrl: template.cta_page_url,
    },
    imageStyle,
    brand: {
      name: brand.name,
      voice: brand.voice,
      product: brand.product,
      audience: brand.audience,
      colors: brand.colors,
      cta: brand.cta,
    },
  };

  // 6. Fire n8n webhook (fire-and-forget)
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 8000); // 8s max for the fire

  try {
    const webhookRes = await fetch(process.env.N8N_WEBHOOK_URL!, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        // Optional: n8n Basic Auth header if your webhook requires it
        // 'Authorization': `Basic ${Buffer.from(`${N8N_USER}:${N8N_PASS}`).toString('base64')}`,
      },
      body: JSON.stringify(payload),
      signal: controller.signal,
    });

    if (!webhookRes.ok) {
      // n8n rejected the request — mark job as failed immediately
      await supabase
        .from('carousel_jobs')
        .update({ status: 'failed', error_message: `n8n rejected: ${webhookRes.status}` })
        .eq('id', jobId);

      return NextResponse.json({ error: 'Generation service unavailable' }, { status: 502 });
    }
  } catch (err) {
    // Network failure or timeout reaching n8n
    await supabase
      .from('carousel_jobs')
      .update({ status: 'failed', error_message: 'Webhook delivery failed' })
      .eq('id', jobId);

    return NextResponse.json({ error: 'Generation service unreachable' }, { status: 503 });
  } finally {
    clearTimeout(timeout);
  }

  // 7. Return job ID — client polls or subscribes
  return NextResponse.json({ jobId, status: 'pending' }, { status: 202 });
}
```

**Important notes on this route:**
- `maxDuration = 10` is intentionally short — this should complete in < 3s
- The 8-second AbortSignal timeout prevents the Vercel function from hanging if n8n is slow to accept
- If n8n uses "Respond to Webhook" at the start (recommended), it will respond 202 almost instantly
- Never `await` the full n8n execution — only await n8n accepting the request

---

## 4. n8n Callback to Next.js

### Callback Receiver: POST /api/webhooks/n8n-callback

```typescript
// app/api/webhooks/n8n-callback/route.ts

import { createClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  // 1. Validate the secret — prevents anyone from poisoning your job results
  const secret = req.headers.get('x-n8n-secret');
  if (secret !== process.env.N8N_CALLBACK_SECRET) {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 });
  }

  const body = await req.json();
  const { jobId, status, imageUrls, postBody, errorMessage } = body;

  if (!jobId) {
    return NextResponse.json({ error: 'Missing jobId' }, { status: 400 });
  }

  // Use service role client here — no user session, this is a server-to-server call
  const supabase = createClient({ useServiceRole: true });

  if (status === 'complete') {
    await supabase
      .from('carousel_jobs')
      .update({
        status: 'complete',
        image_urls: imageUrls, // string[] — store as jsonb
        post_body: postBody,
        completed_at: new Date().toISOString(),
      })
      .eq('id', jobId);
  } else {
    await supabase
      .from('carousel_jobs')
      .update({
        status: 'failed',
        error_message: errorMessage ?? 'Unknown error from generation service',
      })
      .eq('id', jobId);
  }

  return NextResponse.json({ received: true });
}
```

### n8n Workflow: HTTP Request Node for Callback

In n8n, after generation completes, add an **HTTP Request** node:

```
Method: POST
URL: {{ $json.callbackUrl }}   (read from original webhook payload)
Headers:
  Content-Type: application/json
  x-n8n-secret: {{ $json.callbackSecret }}
Body (JSON):
{
  "jobId": "{{ $json.jobId }}",
  "status": "complete",
  "imageUrls": {{ JSON.stringify($json.generatedImageUrls) }},
  "postBody": "{{ $json.generatedPostBody }}"
}
```

---

## 5. Client-Side Status Polling vs Supabase Realtime

### Option A: Polling (Simple, Reliable)

```typescript
// hooks/useCarouselJob.ts

export function useCarouselJob(jobId: string | null) {
  const [job, setJob] = useState<CarouselJob | null>(null);
  const intervalRef = useRef<NodeJS.Timeout>();

  useEffect(() => {
    if (!jobId) return;

    const poll = async () => {
      const res = await fetch(`/api/jobs/${jobId}`);
      const data = await res.json();
      setJob(data);

      if (data.status === 'complete' || data.status === 'failed') {
        clearInterval(intervalRef.current);
      }
    };

    poll(); // immediate first check
    intervalRef.current = setInterval(poll, 3000); // then every 3s

    return () => clearInterval(intervalRef.current);
  }, [jobId]);

  return job;
}
```

Add `/api/jobs/[jobId]/route.ts` that queries Supabase by jobId with RLS (user must own the job).

**Polling interval guidance:**
- 3 seconds is a reasonable default — not too aggressive, still feels responsive
- Back off exponentially after 60 seconds if still pending (generation may have silently failed)
- Stop polling after 3 minutes — show "this is taking longer than expected" message

### Option B: Supabase Realtime (Better UX, More Setup)

Supabase Realtime can push database changes to the client via WebSocket when the job row updates.

```typescript
// In your component:
useEffect(() => {
  if (!jobId) return;

  const channel = supabase
    .channel(`job-${jobId}`)
    .on(
      'postgres_changes',
      {
        event: 'UPDATE',
        schema: 'public',
        table: 'carousel_jobs',
        filter: `id=eq.${jobId}`,
      },
      (payload) => {
        setJob(payload.new as CarouselJob);
      }
    )
    .subscribe();

  return () => { supabase.removeChannel(channel); };
}, [jobId]);
```

**Realtime requires:**
- Realtime enabled on the `carousel_jobs` table in Supabase dashboard
- The table must be added to the Supabase Realtime publication
- RLS policies must allow the user to select their own rows

**Recommendation for v1:** Start with polling. It is simpler to debug and has no additional Supabase configuration. Upgrade to Realtime in a later phase when you want better UX.

---

## 6. n8n Webhook Security

### Authentication Options

**n8n Cloud / Self-hosted: Header Auth (Recommended)**

Configure the Webhook node to require a header credential. In n8n: set "Authentication" to "Header Auth", with header name `x-api-key` and a secret value.

In your Next.js fetch call, add:
```typescript
headers: {
  'Content-Type': 'application/json',
  'x-api-key': process.env.N8N_WEBHOOK_SECRET!,
}
```

Store `N8N_WEBHOOK_SECRET` in `.env.local` and Vercel environment variables.

**Alternatively: Basic Auth**

n8n also supports Basic Auth on webhook nodes. Less common for API integrations but works.

**What NOT to do:** Leave the webhook URL unauthenticated with no secret. Anyone who discovers the URL can trigger arbitrary generation on your behalf, consuming your n8n credits.

### Callback Security (your app receiving from n8n)

Use a shared secret in a custom header (as shown in the callback receiver above). This is simpler than HMAC signing for this use case since n8n's HTTP Request node makes HMAC generation complex without custom code.

For higher security, generate a per-job callback secret, store it in the DB alongside the job, and validate it on receipt. This prevents replay attacks.

---

## 7. Error Handling and Retry Patterns

### Retry Logic for the n8n Webhook Call

Do not implement automatic retries in your API route — if n8n is down, you want to fail fast and surface that to the user rather than retry silently. However, a single retry after a short delay is reasonable:

```typescript
async function callN8nWebhook(payload: CarouselGenerationPayload, attempt = 1): Promise<Response> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 8000);

  try {
    const res = await fetch(process.env.N8N_WEBHOOK_URL!, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
      signal: controller.signal,
    });
    return res;
  } catch (err) {
    if (attempt < 2) {
      await new Promise(resolve => setTimeout(resolve, 1000));
      return callN8nWebhook(payload, attempt + 1);
    }
    throw err;
  } finally {
    clearTimeout(timeout);
  }
}
```

**Max 2 attempts.** More than 2 risks triggering duplicate generations if n8n accepted the first request but the response was lost.

### Idempotency Guard in n8n

Pass `jobId` in the payload and have n8n check if it has already processed that job (via a Supabase or Redis lookup node). This prevents duplicate carousel generation if a network retry delivers the request twice.

### Stale Job Cleanup

Jobs can get stuck in `pending` if n8n crashes mid-execution or the callback fails to deliver. Implement a cleanup mechanism:

- A Supabase Edge Function or a cron route (`/api/cron/expire-jobs`) that runs every 5 minutes
- Query: `carousel_jobs WHERE status = 'pending' AND created_at < now() - interval '5 minutes'`
- Mark as `failed` with `error_message = 'Generation timed out'`

This is important for good UX — otherwise users see a perpetual spinner.

---

## 8. Storing Carousel Results in Supabase

### Recommended Schema

```sql
-- carousel_jobs table
CREATE TABLE carousel_jobs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  template_id UUID REFERENCES templates(id),
  status      TEXT NOT NULL DEFAULT 'pending'  -- pending | complete | failed
                CHECK (status IN ('pending', 'complete', 'failed')),
  idea_text   TEXT NOT NULL,
  image_style TEXT NOT NULL,

  -- Results (null until complete)
  image_urls  JSONB,          -- string[] of carousel image URLs from n8n
  post_body   TEXT,           -- generated post copy

  -- Metadata
  error_message TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);

-- RLS: users only see their own jobs
ALTER TABLE carousel_jobs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can read own jobs"
  ON carousel_jobs FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own jobs"
  ON carousel_jobs FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Service role bypass for callback (no user session)
-- Handled by Supabase service_role key automatically bypassing RLS
```

### image_urls Field

Store as `JSONB` (an array of strings). This allows querying, indexing, and easy retrieval:

```sql
-- Example stored value:
-- ["https://n8n-generated.s3.amazonaws.com/abc/slide1.png", "...slide2.png"]
```

Access in TypeScript:
```typescript
const imageUrls: string[] = job.image_urls as string[];
```

---

## 9. Image Serving and next/image Considerations

### The Problem

`next/image` uses a built-in image optimization proxy. By default, it only allows images from your own domain plus a small allowlist. External image URLs from n8n will be blocked with a "hostname not allowed" error unless explicitly configured.

**Confidence: HIGH** — This is a hard requirement in Next.js, not an optional setting.

### next.config.js Remote Patterns (Next.js 13+)

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      // Add whatever storage host n8n uses to store generated images
      {
        protocol: 'https',
        hostname: '**.amazonaws.com', // if n8n stores in S3
      },
      {
        protocol: 'https',
        hostname: '**.supabase.co',   // if you proxy/store in Supabase Storage
      },
      {
        protocol: 'https',
        hostname: 'your-n8n-instance.com', // if n8n serves directly
      },
    ],
  },
};

module.exports = nextConfig;
```

**You won't know the exact hostname until you know where n8n stores the images.** Use a wildcard pattern initially (e.g., `**.amazonaws.com`) and tighten it once confirmed.

### CORS Considerations

If you display images from an external domain using `<img>` tags (not `next/image`), CORS is not a concern — the browser fetches the image resource directly, which is not subject to CORS for `<img>`.

CORS matters only if you:
- Fetch the image via JavaScript (`fetch(imageUrl)`)
- Draw it to a `<canvas>` element
- Try to read pixel data from it

For a display-and-download flow:
- `<Image src={imageUrl} />` — no CORS issue, but requires `remotePatterns`
- `<a href={imageUrl} download>` — works for same-origin only; cross-origin download requires a proxy

### Download Pattern for Cross-Origin Images

If you want users to download carousel images with a "Download" button:

```typescript
// app/api/download/route.ts — proxy the image through your server
export async function GET(req: NextRequest) {
  const url = req.nextUrl.searchParams.get('url');
  if (!url) return new Response('Missing url', { status: 400 });

  // Validate that url matches expected n8n storage domain
  const allowed = process.env.N8N_IMAGE_DOMAIN!;
  if (!new URL(url).hostname.endsWith(allowed)) {
    return new Response('Forbidden', { status: 403 });
  }

  const imageRes = await fetch(url);
  const blob = await imageRes.blob();

  return new Response(blob, {
    headers: {
      'Content-Type': imageRes.headers.get('Content-Type') ?? 'image/png',
      'Content-Disposition': 'attachment; filename="carousel.png"',
    },
  });
}
```

**Gotcha:** Proxying large images through Vercel Serverless Functions counts against your bandwidth and function execution time. For high volume, consider proxying through Vercel Edge Functions instead, or store images in Supabase Storage at callback time.

### Recommendation: Re-host Images in Supabase Storage

When n8n returns image URLs, copy them into Supabase Storage at callback time. Benefits:
1. You control the domain — no `remotePatterns` configuration needed after initial setup
2. Images survive even if n8n's storage changes or expires
3. Supabase Storage has built-in CDN
4. Downloads work cleanly from a consistent origin

```typescript
// In your callback handler, after receiving imageUrls from n8n:
async function rehosteImages(jobId: string, userId: string, imageUrls: string[]) {
  const supabaseAdmin = createClient({ useServiceRole: true });
  const storedUrls: string[] = [];

  for (const [i, url] of imageUrls.entries()) {
    const imageRes = await fetch(url);
    const buffer = await imageRes.arrayBuffer();
    const ext = url.split('.').pop() ?? 'png';
    const path = `${userId}/${jobId}/slide-${i + 1}.${ext}`;

    await supabaseAdmin.storage
      .from('carousels')
      .upload(path, buffer, {
        contentType: imageRes.headers.get('Content-Type') ?? 'image/png',
        upsert: true,
      });

    const { data } = supabaseAdmin.storage
      .from('carousels')
      .getPublicUrl(path);

    storedUrls.push(data.publicUrl);
  }

  return storedUrls;
}
```

Then store `storedUrls` instead of the original n8n URLs in `carousel_jobs.image_urls`.

---

## 10. n8n MCP Server Capabilities

n8n has introduced MCP (Model Context Protocol) support. As of mid-2025:

**Confidence: MEDIUM** — MCP server in n8n was in active development in 2025; verify against your n8n version.

### What n8n MCP Can Do

n8n can act as an MCP **server** — exposing n8n tools (workflows triggered as tools) to AI agents. It can also act as an MCP **client** — calling external MCP servers from within a workflow.

**For your use case (calling n8n from Next.js):**
- MCP is not the right transport. MCP is designed for AI agent → tool communication, not app → workflow.
- Your integration is a standard HTTP webhook — which is the correct and supported pattern.

**What is programmatic via the n8n API:**
- Creating/updating workflows: `POST /api/v1/workflows`
- Triggering executions: `POST /api/v1/workflows/{id}/run`
- Reading execution results: `GET /api/v1/executions/{id}`
- Managing credentials (limited)

**What requires the n8n UI:**
- Visual workflow building
- Configuring credentials with OAuth flows
- Setting up webhook URLs (though these are deterministic once a workflow is created)
- Debugging execution visually

**Recommendation:** Don't use the n8n REST API for your carousel app. The webhook → callback pattern is simpler, more decoupled, and survives n8n upgrades/migrations. The n8n API requires an API key and is more tightly coupled to n8n internals.

---

## 11. Environment Variables Required

```bash
# .env.local

# n8n webhook URL — set when the n8n workflow is deployed
N8N_WEBHOOK_URL=https://your-n8n-instance.app.n8n.cloud/webhook/carousel-generate

# Secret n8n requires on incoming requests (Header Auth value)
N8N_WEBHOOK_SECRET=your-secret-here

# Secret your callback endpoint requires from n8n
N8N_CALLBACK_SECRET=another-secret-here

# Your app's public URL — used to build the callback URL
NEXT_PUBLIC_APP_URL=https://yourapp.com

# n8n image storage domain — for remotePatterns and download proxy validation
N8N_IMAGE_DOMAIN=s3.amazonaws.com
```

All must be added to Vercel as environment variables (Settings > Environment Variables) for production and preview deployments.

---

## 12. Gotchas and Pitfalls

### Pitfall 1: n8n Cloud Free Tier Timeouts

n8n Cloud free tier has stricter execution time limits than paid plans. If you're testing on free tier, workflow executions may be killed at 30 seconds. **Always test on the tier you'll use in production.**

### Pitfall 2: n8n Webhook URL Changes on Workflow Re-import

If the n8n workflow is deleted and re-imported, the webhook URL changes (new workflow ID). Use the "custom path" option on the n8n Webhook node to set a stable path like `/webhook/carousel-generate` that doesn't change. Or use the "named" webhook path which is tied to the path string, not the workflow ID.

### Pitfall 3: Double Delivery

If your Next.js retry logic fires twice and n8n processes both, you get two carousel generations for one job. Mitigate with:
1. n8n workflow checking if `jobId` already exists in Supabase before generating
2. `idempotencyKey` logic in your webhook call

### Pitfall 4: n8n "Respond to Webhook" Node Placement

If "Respond to Webhook" is placed after a long-running node rather than before it, n8n still holds the HTTP connection open until it reaches that node. Place it as the **second node** (immediately after the Webhook trigger) to get a near-instant 202 response.

### Pitfall 5: Vercel Cold Start Delaying Callback Receipt

If the callback hits your Next.js app during a Vercel cold start, it adds 500ms-2s of latency. This is fine — the n8n HTTP Request node has its own timeout. But ensure n8n's callback timeout is set to at least 10 seconds.

### Pitfall 6: next/image "hostname not allowed"

You will see this error in the browser console the first time you display carousel images. It does not break rendering of normal `<img>` tags, but breaks `next/image`. Ensure `remotePatterns` is configured before you need to display images.

### Pitfall 7: RLS Blocking the Callback

The callback route uses no user session — it's a server-to-server call. If you use the standard `createClient()` (which relies on the user's auth cookie), it will not have permission to update any rows (RLS will block). Always use the service role client in your callback handler. Store the service role key only in server-side environment variables, never in `NEXT_PUBLIC_*` variables.

### Pitfall 8: Storing Raw n8n Image URLs Without Re-hosting

n8n-generated images may be stored in temporary locations or on n8n's own infrastructure. URLs can expire. If a user views their carousel history 30 days later, the images may be gone. **Re-host to Supabase Storage at callback time** (see Section 9).

---

## 13. Summary Recommendations

| Decision | Recommendation | Reason |
|----------|---------------|--------|
| Response mode | Async (Respond to Webhook immediately, callback when done) | Vercel 60s limit; generation takes 30-120s |
| Client polling | Start with 3s polling; upgrade to Supabase Realtime later | Simpler for v1 |
| Image storage | Re-host in Supabase Storage at callback time | URL permanence, controlled domain, CDN |
| n8n auth | Header Auth on the Webhook node | Simple, effective, widely supported |
| Callback auth | Shared secret in `x-n8n-secret` header | Prevents poisoning; easy to implement in n8n |
| Retry policy | Single retry, max 2 attempts | Avoids duplicate generation |
| Stale job cleanup | Cron that marks pending jobs >5min as failed | Essential for good UX |
| n8n MCP | Not applicable — use webhook/callback | MCP is for AI agent tooling, not app integrations |

---

## Sources

**Confidence note:** Web access was unavailable during this research session. The following are the authoritative sources to verify against:

- n8n Webhook node docs: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/
- n8n Respond to Webhook node: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/
- Vercel function timeout limits: https://vercel.com/docs/functions/runtimes#max-duration
- Next.js remotePatterns (images): https://nextjs.org/docs/app/api-reference/components/image#remotepatterns
- Supabase Realtime: https://supabase.com/docs/guides/realtime
- Supabase Storage: https://supabase.com/docs/guides/storage
- n8n MCP support: https://docs.n8n.io/advanced-ai/mcp/

**HIGH confidence claims:** Vercel timeout limits, Next.js remotePatterns requirement, Supabase RLS behavior, n8n "Respond to Webhook" node existence and placement semantics.

**MEDIUM confidence claims:** n8n MCP status (verify against your n8n version), n8n Cloud free tier timeout specifics, n8n webhook URL stability with custom paths.

**LOW confidence claims:** n8n Cloud free tier execution limit of 30 seconds (verify in current n8n pricing/docs).
