# Observability

Status: **Locked decision, 21 Dec 2026.** Implementation tracked in [#34](https://github.com/LibreMiles/libremiles/issues/34).

LibreMiles is free, open-source, donations-only and privacy-first. Observability must therefore be free at our scale, must never collect balances, member IDs or page content, and must be usable by contributors — not locked to a single seat.

## Decision

**Better Stack free is the one place for errors, uptime, heartbeats, alerts and the public status page.** Instrumentation uses the **Sentry SDK** (mobile, extension, Edge Functions) pointed at Better Stack — there is no Sentry account. **Supabase native logs** remain the backend/platform investigation tool. Only structured warn/error events are shipped from Edge Functions to Better Stack for alerting and cross-service search.

Why this bundle:

- 100,000 exceptions/month, 90-day error retention, unlimited team members/viewers on free — contributor-friendly.
- 10 uptime monitors, 10 cron heartbeats, 1 status page, Slack/email alerts included.
- 3 GB logs/traces (3-day retention) and 30 GB metrics on free; EU data region.
- Sentry SDK + OpenTelemetry instrumentation stays portable: the backend can move to GlitchTip (errors) or Grafana Cloud/Axiom (logs) by changing DSN/endpoints, without rewriting instrumentation.

No session replay, tracing, profiling or product analytics. No continuous log streaming from user devices: the app/extension keep a local, redacted diagnostic ring buffer the user can export when reporting a bug; only scrubbed error events leave the device, disclosed in the privacy policy.

## One-place error architecture

Every error should be visible in Better Stack, tagged by `service` (`mobile`, `extension`, `edge-function`, `postgres`, `auth`, `api`, `storage`, `realtime`, `cron`) and `environment`.

### Captured directly by our code

- **Mobile app + Chrome extension:** Sentry SDK with Better Stack DSN; error boundary + unhandled-rejection capture; scrubbed `beforeSend`; no replay/tracing/analytics.
- **Edge Functions:** Sentry Deno SDK, shared wrapper around every handler, `defaultIntegrations: false`, per-request isolation scope, capture thrown errors and handled Supabase `{ error }` results, flush before responding. Tags: function name, region, execution ID, release.
- **Database/RPC errors:** captured where they surface — in the app or Edge Function that receives the PostgREST/RPC error — with Postgres/PostgREST error code and operation name only, never row data or query parameters.
- **pg_cron jobs:** each job writes a `job_runs` row and pings a Better Stack heartbeat on success; a scheduled checker reads `cron.job_run_details`/`job_runs` for failures or staleness and captures them as errors. Heartbeat absence catches jobs that never ran.
- **Availability:** Better Stack monitors for libremiles.com, Supabase Auth health, and a deep-health Edge Function (DB + Auth probe).

### Supabase platform errors

Supabase can push Postgres/Auth/Storage/Edge Functions/Realtime/API Gateway logs via **Log Drains**, but only on Pro/Team/Enterprise at **$60 per drain per month** plus usage, sending all logs unfiltered. Rejected under the no-pay constraint.

**Phase 2 (free, optional):** a Cloudflare Worker Cron — outside Supabase, so it still runs if Supabase is down — polls the Supabase Management API logs endpoint every 5–15 minutes with a scoped `analytics_logs_read` token, queries only error-level rows, dedupes by fingerprint, scrubs, and forwards summaries to Better Stack. Trade-offs: minutes of delay, 1-day log retention on Supabase Free, token custody in Cloudflare secrets. Build only if platform errors actually bite.

The Supabase Metrics API (Prometheus format, ~200 Postgres metrics) can be scraped later if database dashboards are needed; it is metrics, not errors, and credential scope must be checked before sharing any key.

## Signal-by-signal plan

| Signal | Tool | Retention target | Notes |
|---|---|---:|---|
| Mobile/extension/backend errors | Sentry SDK → Better Stack | 90 days | Errors only; no replay, tracing, profiling or product analytics |
| Backend/platform logs | Supabase Logs Explorer | 1 day Free / 7 days Pro | Postgres, API Gateway/PostgREST, Auth, Storage, Edge Functions, Realtime, poolers |
| Shipped warn/error events | Better Stack Logs via HTTPS/OTLP | 3 days on free | Only events needing alerts or cross-service search; info logs stay in Supabase |
| Durable job/sync audit | Supabase tables | 90 days | Expiry scans, reminder sends, feed publishes, sync outcome codes; aggregate where possible |
| Uptime | Better Stack monitors | n/a | libremiles.com, www, Supabase health/API endpoint, feed endpoint |
| Cron/job health | Better Stack heartbeats + Supabase job table | 90 days in DB | Alert on missed or failed expiry/reminder/feed jobs |
| Public status | Better Stack status page | n/a | Website/API only; never user-level data |
| Metrics | Supabase aggregate counters first | 90+ days | Sync success/failure by program + app version; reminder counts; no third-party product analytics |
| Traces | Deferred | n/a | Sampled backend-only OpenTelemetry traces only if latency debugging needs it |

## Logging rules (allowlist, not denylist)

Every log/error event may contain only:

- timestamp, environment, service/function, app/extension version, release
- level, event name, stable error code
- request/job ID, duration, HTTP status
- program slug (e.g. `air-india`) and sync step name
- coarse platform (iOS/Android/Chrome) and OS major version
- counts and buckets, not raw values

Never log:

- balances, points values, expiry dates tied to a user, member IDs, names, emails, phone numbers
- passwords, OTPs, tokens, cookies, auth headers, Supabase keys
- page HTML/text, screenshots, URLs with query strings, request/response bodies
- raw user IDs; if correlation is unavoidable, use a short-lived pseudonymous hash and document it in the privacy policy

Scrub in `beforeSend` on clients and in the shared backend logger. Add tests with fixture events containing fake secrets/balances to prove redaction.

## Cost guardrails

- No card on file where possible; spend caps/alerts before adding one.
- EU data region for Better Stack telemetry (cheaper than US/Singapore).
- Sample info logs; rate-limit error ingestion per release; drop known noisy third-party errors.
- Alert at 50% and 80% of free quotas: exceptions, log GB, monitors/heartbeats.
- Revisit paid tiers only when a quota or retention limit is actually hit.

## Alternatives considered

- **Sentry backend free:** 5,000 errors/month, 1 user, 30-day retention. Best crash-debugging depth, but the single seat and small quota fail an open-source project. We keep its SDK, not its backend.
- **Grafana Cloud free:** widest telemetry tier (50 GB logs/traces/profiles, 10k metric series, synthetics, alerting, 14-day retention) and an open-source, self-hostable stack. But 3 active users, no public status page, no cron heartbeats, mobile observability in private preview, and 2–5 days of dashboard/alert setup. **Runner-up and scale-up path** if log volume or dashboard needs outgrow Better Stack, or self-hosting/India telemetry residency becomes a requirement.
- **GlitchTip:** open-source, Sentry-SDK-compatible escape hatch for errors; hosted free is only 1,000 events/month and it does not cover uptime/logs/status.
- **Axiom free:** strongest pure logs (500 GB loading, 30-day retention) but effectively single-user and no error grouping/uptime/status.
- **New Relic / Honeybadger / OneUptime / SigNoz / ClickStack / OpenObserve / Datadog / Dash0:** each fails at least one binding constraint — single full user, small free bundle, paid monitors, paid/trial cloud, self-hosting burden, or no free status-page bundle.
- **Two-service DIY (Cloudflare + Supabase only):** Sentry SDK custom transport to a Supabase `error-ingest` Edge Function plus a Cloudflare Worker for uptime/status. Best data-residency story and $0, but 2–4 days to build grouping/alerting/status and maintain it, versus about half a day to wire Better Stack. Rejected for now; revisit if vendor minimisation outweighs maintenance.

## Implementation checklist

1. **Better Stack account:** EU region, no card if possible, quota alerts at 50%/80%, Slack + email alerts to a private ops channel.
2. **Projects/sources:** error project(s) and one HTTP/OTLP log source for shipped warn/error events; DSN and source token via env/secrets, never committed.
3. **Mobile:** `@sentry/react-native` via Expo config plugin, source-map upload in EAS/CI, error boundary, `beforeSend` allowlist scrubber, replay/tracing/profiling off, release tagging.
4. **Extension:** Sentry browser SDK in background + content contexts, scrubber, no page content or URLs with query strings.
5. **Edge Functions:** shared `_shared/observability.ts` wrapper (Sentry Deno SDK, `defaultIntegrations: false`, isolation scope per request, capture thrown + handled `{ error }`, flush before response, structured warn/error logger).
6. **Cron/jobs:** `job_runs` table, heartbeat ping on success for expiry scan, reminders, feed publish; checker for failed/stale runs.
7. **Monitors/status:** libremiles.com, www, Supabase Auth health, deep-health Edge Function; status page at status.libremiles.com at beta.
8. **Privacy:** privacy policy updated (error telemetry, fields, retention), redaction tests with fake secrets/balances, end-to-end verification that a test event contains no PII.
9. **Acceptance:** test errors from mobile, extension, one Edge Function and a failing cron job all visible in Better Stack tagged by service; Slack alert received; status page reflects a forced monitor failure.