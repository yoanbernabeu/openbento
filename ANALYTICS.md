# Supabase Analytics (OpenBento)

OpenBento can track:

- **Inbound traffic**: page views on the exported bento page
- **Outbound traffic**: clicks on blocks (links / social)

This is done via two Supabase Edge Functions:

- `openbento-analytics-track` (public write endpoint - handles auth securely server-side)
- `openbento-analytics-admin` (admin read endpoint, protected by a token)

## 🔐 Security

**No API keys are exposed in the exported code!**

The analytics system uses Supabase Edge Functions which handle authentication server-side with the `SERVICE_ROLE_KEY`. The client only needs the Supabase project URL - no `anonKey` is required or exposed.

## 1) Provision Supabase

1. Create a Supabase project
2. Install the Supabase CLI: https://supabase.com/docs/guides/cli
3. Get:
   - `SUPABASE_PROJECT_REF` (project ref)
   - `SUPABASE_SERVICE_ROLE_KEY` (Settings → API → Service role key)
   - Pick an `OPENBENTO_ANALYTICS_ADMIN_TOKEN` (any strong random string)

## 2) Create tables + deploy functions

From the repo root:

```bash
SUPABASE_PROJECT_REF=xxxx \
SUPABASE_SERVICE_ROLE_KEY=... \
OPENBENTO_ANALYTICS_ADMIN_TOKEN=... \
npm run analytics:supabase:init
```

This will:

- Apply the migration in `supabase/migrations/`
- Set Edge Function secrets
- Deploy the Edge Functions

## 3) Enable analytics in the builder

In the Builder sidebar:

1. Go to **Analytics (Supabase)**
2. Toggle **Enable analytics**
3. Paste your **Supabase Project URL** (example: `https://xxxx.supabase.co`)

> **Note:** The `anonKey` field is deprecated and no longer required. Only the project URL is needed.

When you export, the generated page will automatically send `page_view` and `click` events via the Edge Function.

## 4) View analytics (admin)

In the builder, click **Analytics** in the top bar (it opens `/analytics`) and paste your `OPENBENTO_ANALYTICS_ADMIN_TOKEN`.

The token is kept in the browser session only, and the dashboard calls:

`{SUPABASE_URL}/functions/v1/openbento-analytics-admin?siteId=...&days=...&includeEvents=1`

with the `x-openbento-admin-token` header. This works in any build (dev server, Docker, static hosting), because the token is verified by the Edge Function.

> The **database password** field only appears with `npm run dev`: the Vite dev server queries Postgres directly. It is not needed otherwise, and it is not available in a production build.

Redeploy `openbento-analytics-admin` after pulling this change: `includeEvents=1` is what returns the raw events the dashboard renders. Without it the endpoint still answers with the aggregates only.

