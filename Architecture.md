# 🏗️ Architecture

*Every honeypot lies for a living — this is the part of the app that has to tell the truth.*

This page covers the stack, project layout, the REST API, and the
cross-cutting security essentials (CSRF, headers, secrets at rest, FIPS
alignment). Everything feature-specific has its own page — split out so
a long single document doesn't get harder to search as this app grows:

| Page | Covers |
|---|---|
| [🔐 Authentication & RBAC](Authentication-RBAC) | Login/sessions/TOTP/WebAuthn/OIDC, the company-membership RBAC model, Impersonate |
| [🍯 Honeypot Management](Honeypot-Management) | Provisioning, VPN connectivity, the Config tab, the data model, how events arrive, syslog targets |
| [📝 Audit Log](Audit-Log) | Hash-chain integrity, retention, export, SIEM forwarding |
| [🔔 Notifications](Notifications) | Rules, scope, wording, the SSRF guard on webhooks |
| [⏱️ Scheduling](Scheduling) | Scheduled tasks, maintenance windows, the calendar |
| [🌐 REST API](REST-API) | Tokens, every endpoint, what is still web-only |
| [⚙️ Configuration](Configuration) | Every `.env` variable and Settings tab |

## 🧱 Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.15 (image `python:3.15.3-slim`, pinned by digest) | fuzzing (Atheris) still runs on 3.14 until Atheris ships 3.15 wheels |
| Web framework | FastAPI | async, OpenAPI schema for free |
| Templates / UI | Jinja2 + [htmx](https://htmx.org) 4.0.2 (vendored locally) | no SPA build, no CDN; Swagger UI 5.36.0 and xterm.js 6.0.0 vendored the same way |
| Database | PostgreSQL 18 (`postgres:18.7`), or TimescaleDB 2.32.3 on it, or your own PostgreSQL | via `asyncpg` + SQLAlchemy 2.1 (async); picked with [Compose profiles](Installation#-what-runs-compose-profiles) |
| Migrations | Alembic | async engine |
| Task queue / broker | Redis (`redis:8.12.2`) | broker + result backend for [Celery](https://docs.celeryq.dev/); also backs the login rate limiter |
| Background tasks | Celery + Celery Beat | one `worker`, exactly one `beat` — never scale `beat` past 1 replica |
| Auth: passwords | [`argon2-cffi`](https://github.com/hynek/argon2-cffi) | argon2id |
| Auth: LDAP | [`ldap3`](https://github.com/cannatag/ldap3) | pure Python |
| Auth: OIDC | [`Authlib`](https://authlib.org/) | discovery, auth-code flow, ID token validation |
| Auth: TOTP | [`pyotp`](https://github.com/pyauth/pyotp) + [`qrcode`](https://github.com/lincolnloop/python-qrcode) | RFC 6238 |
| Auth: WebAuthn/passkeys | [`webauthn`](https://github.com/duo-labs/py_webauthn) | ceremony verification |
| Outbound HTTP | [`httpx2`](https://github.com/pydantic/httpx2) | notifications, GeoIP download, remote logo, OIDC (via Authlib); the maintained successor of httpx, TLS verified against the system trust store |
| Reverse proxy (optional) | [Caddy](https://caddyproxy.com/) | automatic HTTPS, TLS 1.3, HTTP/3; Compose profile `caddy` |
| Packaging | [`uv`](https://docs.astral.sh/uv/) | `uv.lock` is committed |
| Containers | Docker (multi-stage) + Compose | |

Carried over almost entirely — stack, layout, and most of the auth code
— from [debcontrol](https://github.com/sparkycz1/debcontrol), a sister
project for Debian fleets. See [CLAUDE.md](https://github.com/sparkycz1/honeypot-shelf/blob/main/CLAUDE.md) for the exact
"what was reused vs. what's different" ledger.

```mermaid
flowchart LR
    Honeypot[["OpenCanary honeypot<br/>(a Raspberry Pi)"]]
    Browser["Browser<br/>htmx, no SPA build"]
    Web["web<br/>FastAPI"]
    DB[("PostgreSQL")]
    Redis[("Redis<br/>broker + result backend")]
    Worker["worker<br/>Celery"]
    Beat["beat<br/>Celery Beat scheduler"]

    Worker -->|"SSH: read OpenCanary's own log"| Honeypot
    Browser <-->|HTTP| Web
    Web <--> DB
    Beat -->|"periodic sweeps, incl. the log poll"| Redis
    Redis --> Worker
    Worker <--> DB
```

Unlike debcontrol's `Machine`, a `Honeypot` starts producing events with
no forwarder or push setup on its side at all — `web`/`worker` reach out
over SSH and read whatever's new in OpenCanary's own log. See
[Honeypot Management](Honeypot-Management#-how-events-arrive-an-ssh-poll-nothing-pushed).

### TimescaleDB

The same schema runs on PostgreSQL and TimescaleDB (that is what lets
[switching](Installation#switching-between-postgresql-and-timescaledb)
copy the data table by table). When the database has the `timescaledb`
extension,
[`app/db/timescale.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/db/timescale.py)
adds, idempotently, as the last step of the `migrate` service
(`python -m app.db.timescale` after `alembic upgrade head`; nothing on
PostgreSQL):

| Table | Hypertable chunks | Compressed after |
|---|---|---|
| `honeypot_events` (OpenCanary events) | 1 day | **30 days** |
| `honeypot_monitoring_samples` | 1 day | 7 days |
| `honeypot_reachability_samples` (availability) | 1 day | 7 days |

- **Hypertables**: existing rows are moved into chunks the first time.
  The primary keys are `(id, <time column>)` on both databases, since a
  hypertable needs the time column in every unique index.
- **Compression** (TimescaleDB's columnstore, segmented by honeypot,
  newest first). Events wait a month: the Events page searches recent
  events by source address and alert type, which compressed chunks would
  slow down.
- **Retention stays the app's own** (Settings, per honeypot, audited).
  The nightly purges first drop whole chunks: events older than the event
  retention; samples older than the longest retention any honeypot has
  (skipped while some honeypot keeps its history forever). Then they
  delete what is left (the rest of the oldest day, a shorter per-honeypot
  retention) row by row, as on PostgreSQL. No TimescaleDB retention job
  is used; the audit entry says how many chunks went.

> [!NOTE]
> debcontrol also keeps daily continuous aggregates for its status page.
> Nothing in Honeypot Shelf reads per-day availability, and the
> Dashboard's daily trend has its own rollup (`CompanySnapshot`), so
> there are none here.

> [!TIP]
> **A newer TimescaleDB image updates the extension by itself.** A new
> image leaves an existing database on its old extension version until
> `ALTER EXTENSION timescaledb UPDATE` runs, and that has to be the first
> statement of a session. Since 0.87.1 the `migrate` service does it on a
> connection of its own before anything else (`migrate` log:
> *extension updated 2.31.0 -> 2.32.0*). On your own PostgreSQL, where the
> app's role may not own the extension, it only logs the command for an
> administrator to run in a fresh `psql -X` session.

`scripts/restore.sh` uses `timescaledb_pre_restore()` /
`timescaledb_post_restore()`. Settings → Checks & retention and `GET
/api/v1/settings` (`timescaledb`) show the version and the compression
ages.

## 📂 Project structure

```
app/
  audit.py        the single audit-log write path (hash chaining, verification)
  audit_syslog.py forwarding audit entries to syslog
  auth/           login (local/LDAP/OIDC), sessions, TOTP, WebAuthn, per-user API tokens,
                  company scoping (app/auth/scope.py) — see Authentication & RBAC
  core/           config (pydantic-settings), logging, encryption, CSRF, editable app settings
  db/             SQLAlchemy models + async session
  i18n/           translations (locales/en.json, locales/cs.json)
  scheduling/     scheduled-task actions, cron parsing, target scoping
  schemas/        Pydantic schemas for forms and the API
  services/       logic shared between routes (events, status, GeoIP, notifications, ...)
  ssh/            everything that talks to a honeypot over SSH
  tasks/          Celery app (beat schedule, fork-safety hook) + the job bodies
  web/            FastAPI routers, Jinja2 templates, static files
alembic/          DB migrations
docs/screenshots/ the images used in the README and this wiki
e2e/              browser smoke test, demo server, screenshot script
fuzz/             Atheris fuzz targets
scripts/          setup, upgrade, backup/restore, admin helpers
wazuh/            Wazuh decoders and rules for the syslog output
```

## 🌐 The REST API

Authenticated with a per-user API token (`Authorization: Bearer`), not a
session cookie. A token can do whatever its owning account currently
permits, company-scoped exactly like the web UI — a second door into the
same house, not a looser one. Every endpoint, the token options and the
parts that are still web-only are on [REST API](REST-API).

## 🔒 Security model

CSRF, strict CSP (no inline scripts/styles, no CDN — htmx and Swagger
UI vendored locally), security headers, secrets-at-rest encryption,
SSH host-key pinning (no trust-on-first-use), and the hash-chained
audit log are all unchanged from debcontrol in spirit — see that
project's own wiki for the exhaustive version. Specifically:

- **Headers**: CSP, `X-Frame-Options: DENY`, `Referrer-Policy:
  no-referrer`, `Permissions-Policy`, `Cross-Origin-Opener-Policy:
  same-origin` (severs `window.opener` across an OIDC redirect chain),
  `Cross-Origin-Resource-Policy: same-origin`, HSTS in production
  (`app.core.security_headers`). Every page is sent with
  `Cache-Control: no-store`, so nothing stays in the browser after signing
  out. Only `/static/` is compressed: compressing a page that holds a CSRF
  token would invite the BREACH attack. CSS/JS are linked as `static_url(...)` —
  `/static/...?v=<content hash>` — and served `immutable`; a bare
  `/static/` URL must revalidate, so an upgrade never pairs new HTML with
  a stale stylesheet or script.
- **Trusted Types**: the browser refuses to turn a string into HTML or
  script (`innerHTML` and the like) anywhere but in the two places
  `static/js/trusted-types.js` lets through, both of which only parse.
  Enforced on every page except `/api` (Swagger UI). htmx's own expression
  evaluation is switched off (`static/js/htmx-hardening.js`).
- **Cookie names**: with `APP_ENV=production` the session, sign-in and
  CSRF cookies carry the `__Host-` prefix, so a neighbouring subdomain or
  a plain-HTTP page can't set or overwrite them.
- **Requests from other sites**: next to the CSRF token, a write the
  browser marks as started by another site or subdomain
  (`Sec-Fetch-Site`) is refused with a 403. `/api/` is exempt: it needs a
  bearer token no other site can make a browser send.
- **The blocklist feed** (`/api/blocklist/<token>.txt`) is opened by a
  256-bit token in its address, of which only the hash is stored. It is
  outside the sign-in network allowlist, limited on wrong tokens, and
  `app.core.logging` hides the token in uvicorn's access log. What may be
  on it: [The blocklist](Events-and-Attackers#-the-blocklist).
- **The preview of a [regular report](Notifications#-regular-reports)** is
  an e-mail shown as a page, so it brings its own, stricter
  Content-Security-Policy: nothing but its one style block, allowed by
  hash. No script, no request to anywhere.
- **Open terminals and followed logs** re-check the account every 30
  seconds and close once it is signed out, deactivated or may no longer
  write to that honeypot. The session's idle timeout closes them too,
  unless something was typed or printed in the terminal.
- **WebSockets** (terminal, Logs' live follow, Initialize, live updates) authenticate by hand
  (`app.auth.middleware` doesn't run for them) and refuse a handshake
  whose `Origin` names another host (`app.auth.websocket_origin`) — the
  session cookie is `SameSite=Strict`, but a sibling subdomain counts as
  same-site and would otherwise get it attached.
- **The web terminal under the CSP**: vendored xterm.js 6 (+ addon-fit,
  addon-webgl). xterm's default DOM renderer styles cells by injecting
  `<style>` elements, which `style-src 'self'` blocks, so the WebGL addon
  draws glyphs and colors on a `<canvas>` instead (disposed on context
  loss). Without WebGL2 the DOM renderer takes over, kept usable by
  `static/css/xterm-csp.css` — the scrollbar, row font, cursor, selection
  and 256-color palette rules xterm would otherwise inject — so everything
  but 24-bit truecolor still shows. The palette there mirrors the theme in
  `static/js/terminal.js`; change both together. The browser console still
  reports xterm's blocked `<style>` injections; that is expected.
- **API docs under the CSP**: `/api` runs vendored Swagger UI with its
  plain `BaseLayout`. The standalone preset's top bar is left out on
  purpose: its logo is an SVG carrying an inline `<style>` the CSP
  refuses, and its "Explore" box (load another spec URL) has no use here.
- **Scripts run as root on a honeypot** (Initialize, the OpenCanary
  module editor's Apply, the MAC address unit, watched files) are written
  by the login account to a fresh `mktemp` file,
  `/tmp/.honeypotshelf-<purpose>-XXXXXXXX` (mode 0600), run once with
  `sudo bash` and removed. Never a fixed name: another local account
  could pre-create a fixed path in world-writable `/tmp` and swap the
  script before root runs it. The onboarding sudoers rule
  (`bash /tmp/.honeypotshelf-*`) already covers these names. The
  OpenCanary config itself is written by root straight next to
  `/etc/opencanaryd/opencanary.conf` and renamed into place (root-owned,
  0644), so it never passes through `/tmp`.
- **Skin previews** (`/opencanary-templates/skins/…/preview`) answer with
  a policy of their own: only the page's one style block by its hash,
  `sandbox`, no form that could be sent. What an attacker can type into
  is never what an operator can.
- **Containers**: web/worker/beat/migrate run as an unprivileged user with
  every Linux capability dropped and `no-new-privileges`; only the
  optional VPN sidecar keeps `NET_ADMIN`.

**Deliberately out of scope**: no AI assistant, no user-definable
roles.

### 🎨 Theme and accessibility

- **Three themes**: dark (the default), light, and *system*, which follows
  the operating system. Chosen in the header, on My account or over the
  API, and kept on the account (`User.theme`, `app.services.ui_theme`).
- **One palette, two values.** Every `--color-*` variable in `style.css` is
  `light-dark(<light>, <dark>)`; `data-theme` on `<html>` only sets
  `color-scheme`. A new colour needs both values and nothing else.
- **Contrast** meets WCAG AA (4.5:1 for text). Red and green *text* uses
  `--color-danger-text` and `--color-ok-text`; the brand red and green are
  for borders and fills.
- **Keyboard and screen readers**: a "skip to content" link, a visible
  focus ring, targets of at least 24 px, a name on every control and
  table column, and one heading of level 1 per page. The one exception is
  Swagger UI on `/api`, a third-party page with its own structure.
- Checked with axe-core over every page in both themes (2026-12).

### 📱 Screen sizes

One layout, checked from 320 px wide phones to 4K, 21:9 and a half of a
16:9 screen (8:9), in both languages:

| Width | What changes |
|---|---|
| up to 640 px | Every table with more than two columns becomes cards: `table-cards.js` copies each column's name into the cells' `data-label`, CSS does the rest. Filters stand two to a row, tabs scroll sideways |
| up to 900 px | The honeypot list becomes cards; a wide table scrolls inside its own frame, never the page |
| up to 1140 px | The menu folds behind ☰ |
| from 2200 px | Charts stand three to a row; pages grow with the screen up to 1600 px (2400 px for wide ones) |
| 4K (3000 × 1700 and up) | Everything is a quarter larger |

The browser test opens every page at nine sizes and fails when anything
sticks out (`_assert_fits` in `e2e/test_pages.py`).

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/phone-dashboard.png" alt="Dashboard on a phone"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/phone-honeypots.png" alt="Honeypot list on a phone"></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/phone-events.png" alt="Events on a phone"></td>
  </tr>
</table>

### ⚡ Many honeypots

A page over many honeypots reads only what it shows
([`app/db/honeypot_columns.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/db/honeypot_columns.py)):
`without_details()` leaves out the inventories (disks, packages, ...),
`names_only()` is for pickers, `honeypot_of(...)` for events and packages.
Reading something left out raises at once. Companies never load their
honeypots unless asked to. `tests/test_page_budgets.py` opens the pages
with 300 honeypots and fails when one makes more queries or parses more
stored JSON than its budget.

### Secrets at rest

Every `*_encrypted` column is **AES-256-GCM** — a fresh random nonce
per value. `decrypt_secret` still transparently reads the older Fernet
(AES-128-CBC) format older versions used, so nothing needs an immediate
migration; `scripts/reencrypt_secrets.py` upgrades every
remaining legacy value in one idempotent pass.

### FIPS alignment

Not **certified** — that needs a NIST-validated crypto module (a build/
deployment decision, not application code), and the stock
`python:3.15-slim` image isn't one. What the app *does* control: never
relying on an algorithm FIPS wouldn't approve, so a deployment that
needs real certification only swaps the crypto module underneath.

- Secrets at rest: AES-256-GCM, not Fernet's AES-128 — both are
  FIPS-approved; this is "prefer the stronger default," not a fix.
- Signed tickets: explicit SHA-256 rather than `itsdangerous`'s own
  HMAC-SHA1 default (itself still FIPS-approved — same reasoning).
- SSH connections restrict key exchange/encryption/MAC to an approved
  subset (NIST-curve ECDH or ≥2048-bit DH with SHA-2, AES-GCM/CTR,
  HMAC-SHA-2) — **except** the unauthenticated host-key-discovery probe
  (must stay unrestricted to learn what it's dealing with) and the
  accepted host-key algorithm itself (pinned by exact fingerprint, not
  algorithm).
- TOTP and WebAuthn already only use approved algorithms.

**The one deliberate exception: Argon2id for password hashing.**
FIPS/SP 800-132 only approves PBKDF2. This app keeps Argon2id anyway —
memory-hard, meaningfully more GPU/ASIC-resistant, which is exactly
what protects an account if the hash table ever leaks. A considered
trade-off, not an oversight.
