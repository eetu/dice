# Security

dice is a self-hosted, **intentionally public, no-auth** party app: anyone who
can reach it can create a game, and anyone with a game's short code can join it.
The threat model is deliberately small — there are no accounts, no personal data,
and nothing to protect but the fun. It must not become a foothold (no RCE, no
path traversal, no secret leakage) and must degrade gracefully under abuse.

## Trust boundaries

- **No login in front.** dice has no accounts and reads no identity from a proxy,
  because guests join without logging in. Deploy it without an auth proxy.
- **Per-game secret token.** Create/join return a `token` that authenticates the
  WebSocket and every action. It's never serialized into snapshots
  (`#[serde(skip)]`), so it isn't leaked to other players; only the public
  `playerId` is. Guessing another player's token (UUID v4) is infeasible. The one
  place a token is written outside the process is the optional restart-persistence
  file (`DICE_STATE_FILE`, off by default): it must include tokens so clients can
  resume after a graceful restart, so the file is written `0600` and must live on
  a non-public path (a mounted volume in prod, never a web-served directory).
- **CSP.** The backend sets `default-src 'self'` with `script-src 'self'
  'unsafe-inline'`, `img-src 'self' data: blob:` (canvas dice textures + QR data
  URLs), and `connect-src 'self'` (same-origin WebSocket). Fonts are self-hosted
  (`font-src 'self' data:`), so the app makes **no third-party requests** at
  runtime. `'unsafe-inline'` is required for SvelteKit's inline bootstrap script
  (no stable hash across bumps); it's an accepted, low-risk trade-off here because
  the app renders **no user-supplied HTML** (Svelte auto-escapes every
  interpolation; there is no `{@html}`), so there's no injection sink to exploit. No `unsafe-eval` /
  `wasm-*` (three.js + cannon-es are plain JS). `frame-ancestors 'none'`,
  `object-src 'none'`.
- **No database, no filesystem writes from input.** Game state is in memory only.
  The only path built from a request is the SPA static path, which is
  canonicalized and checked to stay under `STATIC_DIR` (no `..` escape).

## Abuse / DoS resistance

Because the endpoint is un-authed and public, the backend self-limits so one
source can't deny the service to everyone (defense-in-depth — a distributed DDoS
is still the edge's job):

- **Per-IP rate limits** — a token bucket on `POST /api/games` (default 10/min),
  `.../join` (60/min) and `/api/client-error` (6/min); over budget → **429**. This
  is the main defense against one client filling `DICE_MAX_ROOMS` and 503-ing the
  whole service.
- **The error-report endpoint is the only other un-authed write**, so it's kept
  deliberately narrow: 1 KiB body cap (route-scoped, vs the global 16 KiB), a
  closed `kind` enum (anything else → **400**, never recorded — it's a metric
  attribute, so an open set would let anyone mint label values), and every text
  field stripped of control characters and truncated to 200 chars before logging
  (no log injection, no unbounded ingest).
- **WebSocket caps** — per-IP (`DICE_WS_PER_IP`, default 24) and global
  (`DICE_MAX_WS`, 20000) concurrent-connection limits; over the cap the handshake
  is refused with **429**. A per-connection inbound-message budget
  (`DICE_WS_MSGS_PER_SEC`, 20) drops floods and closes a socket that sustains
  them — neutralizing the broadcast amplification where one client message fans a
  snapshot to the whole room. WS frames are capped at 16 KiB.
- **Body + memory caps** — request bodies are capped at 16 KiB (**413**), and
  rooms / players / dice / history / TTL are all bounded, so total memory has a
  ceiling regardless of traffic.
- **Client-IP trust** — per-IP limits key on the real client IP. `DICE_TRUST_PROXY`
  gates whether `X-Forwarded-For` / `X-Real-IP` are believed: **on** behind a
  trusted proxy (else all clients collapse into one bucket), **off** when directly
  exposed (else the header is forgeable to dodge limits). `X-Real-IP` is believed
  first, so the proxy must overwrite the one a client sends. See
  [Self-hosting](docs/self-hosting.md#put-it-on-the-internet).

## Secrets

dice has no API keys, database or upstream services, so it needs none to run. If
telemetry is on and the collector asks for a credential, it goes in
`OTEL_EXPORTER_OTLP_HEADERS`. `.env` (local settings) is gitignored. Containers
run as a non-root UID (1000).

## Accepted risks

- **Room-code guessing.** Codes are 5 chars of a 30-symbol alphabet (~24M
  combos). With few live rooms and a TTL, blindly guessing an active game is
  impractical — and the payoff is joining a dice game. Accepted; revisit only if
  games ever hold anything sensitive.
- **Distributed abuse.** Per-IP limits + global caps (above) stop a single source
  from exhausting memory or connections, but a large botnet spread across many IPs
  can still fill `DICE_MAX_ROOMS` / `DICE_MAX_WS` up to their ceilings (the app
  degrades to 503/429, it doesn't fall over). Defending against a real distributed
  DDoS is the edge's job (Traefik rate-limit / in-flight-req middleware, upstream
  scrubbing) — the in-app guards are the floor, not the whole story.

## Out of scope

- Multi-tenant hardening, moderation, or defenses against a determined hostile
  user in your own game (it's a casual party app).
- Persistence or abuse forensics. (Error *telemetry* is in scope and opt-in: the
  browser can report why it failed to start via `POST /api/client-error`, which is
  rate limited per IP, body-capped at 1 KiB, accepts only a closed `kind` enum,
  and sanitizes + truncates every text field before it's logged. It exists to make
  bug reports actionable, not to identify users — no IDs and no correlation. Each
  report is one line in the server's log, with the page's URL, which includes the
  game's code, and the browser's User-Agent. It leaves the server only when an OTLP
  endpoint is configured.)

## Reporting

Personal project — flag issues privately to the maintainer rather than opening a
public issue with exploit detail.
