<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/app/web/static/img/logo.png" alt="Honeypot Shelf" height="90">
</p>

<p align="center"><em>A fleet of decoys, watched from one browser tab — every fake login attempt lands here first.</em></p>

---

Management and monitoring for a fleet of
[OpenCanary](https://github.com/thinkst/opencanary) honeypots (Raspberry
Pis, Debian, or Ubuntu boxes at customer sites — see
[Initialize](Honeypot-Initialize) for the six supported OS releases),
scoped per **company** — every page needs a login
(local, LDAP, or OIDC, plus TOTP/passkey 2FA), and what an account can see
is gated by RBAC (see [Authentication & RBAC](Authentication-RBAC)).
A honeypot is managed exactly like a machine in
[debcontrol](https://github.com/sparkycz1/debcontrol) (a sister project
for Debian fleets, where this project's stack, layout, auth system, and
SSH management layer were all ported from) — plus this project's own
addition: an SSH poll reads OpenCanary's own events straight off each
honeypot, and the Dashboard sums them per company. Full "what was reused
vs. what's different" story in
[CLAUDE.md](https://github.com/sparkycz1/honeypot-shelf/blob/main/CLAUDE.md); this page is the map, not the territory.

```mermaid
flowchart LR
    App(("🐝 Honeypot Shelf"))
    App --> Dash["📊 Dashboard"]
    App --> H["🍯 Honeypots"]
    App --> Map["🗺️ Map"]
    App --> Notif["🔔 Notifications"]
    App --> Init["🌱 Initialize"]
    App --> Sched["⏱️ Scheduling"]
    App --> Comp["🏢 Companies"]
    App --> Set["⚙️ Settings"]
    H --> H1["Overview · Monitoring · Activity<br/>Updates · Terminal · Logs · Config"]

    classDef hub fill:#1b2430,stroke:#f2a83a,stroke-width:2px,color:#fff
    classDef leaf fill:#f2a83a,stroke:#1b2430,stroke-width:1px,color:#1b2430
    classDef sub fill:#f4f4f4,stroke:#1b2430,color:#1b2430
    class App hub
    class Dash,H,Map,Notif,Init,Sched,Comp,Set leaf
    class H1 sub
```

> [!NOTE]
> Two independent "is it alive" signals per honeypot, and they mean
> different things: `is_reachable` is a plain SSH-plane ping; `last_seen_at`
> is "the SSH log poll last found OpenCanary itself alive." A honeypot
> can be reachable with OpenCanary dead, or vice versa — see
> [Honeypot Management](Honeypot-Management#-the-data-model).

## 📑 Read next

| Page | For when you need to... |
|---|---|
| [🚀 Installation](Installation) | Stand the thing up — Docker, reverse proxy, backups |
| [🏗️ Architecture](Architecture) | Understand *why* it's built this way — the hub for the pages below |
| [🔐 Authentication & RBAC](Authentication-RBAC) | Logins, sessions, the company-membership model, 2FA, Impersonate |
| [🍯 Honeypot Management](Honeypot-Management) | Provisioning, VPN, the Config tab, the data model, how events arrive |
| [📝 Audit Log](Audit-Log) | Hash-chain integrity, retention, export, SIEM forwarding |
| [🔔 Notifications](Notifications) | Rules, scope, wording, push/chat channels, the webhook SSRF guard |
| [🌱 Initialize](Honeypot-Initialize) | Provision a brand-new Raspberry Pi OS/Debian/Ubuntu device into a honeypot over SSH |
| [🛠️ Development](Development) | Run it locally, add a feature, ship a migration |

## 🔒 Sitting behind a reverse proxy

Honeypot Shelf only ever speaks plain HTTP (port `8080`) — it expects a
TLS terminator in front of it, always. Pick your fighter:

- **[Caddy](Reverse-Proxy-Caddy)** — bundled, zero-config HTTPS. The easy button.
- **[nginx](Reverse-Proxy-Nginx)** — you already run one for everything else.
- **[Traefik](Reverse-Proxy-Traefik)** — you're already all-in on Docker labels.

## ✨ What's in the box

| Tab | The highlights (not the whole story — see [Architecture](Architecture)) |
|---|---|
| 📊 **Dashboard** | Fleet counts (OpenCanary reporting/silent, SSH reachable, needs-updates), a trend sparkline, and a fleet-wide "activity by alert type" breakdown — each account can **arrange its own Dashboard** (reorder or hide sections, stored with the account) |
| 🍯 **Honeypots** | Facts, packages, live monitoring (with an **OpenCanary service** up/down graph), a browser SSH terminal, log browsing, an **Activity** tab reading OpenCanary's own log over SSH, a **Config** tab (read-only-root toggle, a **MAC address** change — typed in or drawn for a chosen manufacturer — and a full editor for every OpenCanary module), a **History** tab (notes, update runs, outages and audited actions on one time line), tags & saved views (also for the Logs tab), bulk actions including tags, JSON/CSV export and an **inventory CSV**, **updates** with three strategies (full-upgrade, safe upgrade, security updates only), a changelog and a hold for each pending package, **update rollback** if an upgrade goes sideways, an **Update batches** page (`/batches`) with "Run again where it failed", **watched files** (changes to `sshd_config`, `authorized_keys`, … shown on History, notified, diffable), a **Hardware** panel with purchase date and warranty plus a fleet-wide **Hardware and warranties** list, and **Compare** for two ticked honeypots (facts, packages, services side by side). On a phone the list turns into cards |
| 📋 **Events** | Every OpenCanary event across the honeypots you may see, newest first — filter by source address (or a part of it), honeypot, type, country and time, click an address or type to narrow down, export CSV/JSON. Same filters in `GET /api/v1/events`. **Ignored sources** (`/events/ignored`): addresses or networks whose events are expected (a scanner, a monitoring probe) — still stored, but they send no notification and stay out of the dashboard, charts, map and totals |
| 🗺️ **Map** | Where honeypot alerts actually come from — a real, pannable/zoomable world coastline with dots sized by event count, plus a top-countries table, company-scoped like the Dashboard. Needs Settings → GeoIP configured first |
| 🌱 **Initialize** | Turns a blank Raspberry Pi OS/Debian/Ubuntu install into a working honeypot over SSH — auto-detected OS, packages, the OpenCanary service, NetBird, live streamed progress, a persisted run history |
| ⏱️ **Scheduling** | Cron any action against a honeypot/company/fleet — updates (optionally one honeypot at a time, rebooting only when the update needs it), power, custom commands, on-demand "force a sweep now" debug buttons — each schedule in its own **time zone** with a live **next-runs preview**, plus **maintenance windows** that mute notifications and pause scheduled tasks during planned work (see [Notifications](Notifications#maintenance-windows)), and a month **Calendar** of tasks, windows and update batches |
| 🏢 **Companies** | Each company's own page (users + honeypots), a per-company syslog target for that company's own alerts, plus the "All honeypots" virtual company and its own fleet-wide alert target |
| 🔎 **Search** | One box in the header (press `/`) finds honeypots by name, address, hostname, tag or company, plus companies, scheduled tasks, your own notification rules and users by name — always within what the account may open. Also `GET /api/v1/search?q=` |
| 📚 **API docs** (`/api`) | Live Swagger UI over the full read/write REST API — everything the web UI can do, an API can too |
| ⚙️ **Settings** | SSH key rotation, **Checks & retention** (background-check timeouts/intervals plus every retention policy, database-backed — no restart to change most of it), LDAP/OIDC/syslog/SMTP integrations, VPN (NetBird or WireGuard), **GeoIP** (a MaxMind-DB-format download source + a manual "Download now"), **sign-in policy** (session lifetime, lockout, network allowlist), opt-in **terminal session recording** (replayed under Audit → Terminal recordings) and an encrypted **backup & restore of the whole application** |
| 🔔 **Notifications** | Self-service, named rules — pick a company or honeypot, which events, email, webhook, push (ntfy, Gotify, Telegram, Discord, Pushover) or team chat (Mattermost, Slack, Teams), and the wording — see [Notifications](Notifications) |

Want the granular, paragraph-by-paragraph feature list this page used to
carry? That level of detail lives where it belongs — next to the *why*,
split across [Architecture](Architecture) and its
[Authentication & RBAC](Authentication-RBAC),
[Honeypot Management](Honeypot-Management),
[Audit Log](Audit-Log), and [Notifications](Notifications)
companion pages — so this page stays something you can actually read in
one sitting.

## 🔒 Settled product decisions

- **Who can create a company/honeypot/user?** Superadmin only. A company
  user (`READ`/`READ_WRITE`) never creates a company or another user —
  a `READ_WRITE` user *does* manage the honeypots already in their own
  company (create/edit/delete, terminal, updates, power). Companies,
  Users, Settings, and the Audit log stay superadmin-only end to end.
  In the header they sit together under one **Administration** menu,
  with API docs for an account that has API access; the everyday pages (Dashboard, Honeypots, Map,
  Notifications, Initialize, Scheduling) stay in the bar.
- **Notifications**: self-service, named rules in the nav bar — any user,
  regardless of access level, creates their own named alert rules, each
  scoped to a whole company (every honeypot in it, superadmin sees every
  company) or a single honeypot, by email, webhook, push app or team
  chat, with independent
  alert/unavailable/recovered toggles and their own debounce thresholds —
  plus a "Send test" button and their own notification history.
  Deliberately much simpler than a role/condition-based rules engine —
  see [Notifications](Notifications).
  The three syslog targets (global audit-only, per-company alerts,
  fleet-wide alerts — see
  [Honeypot Management](Honeypot-Management#three-syslog-targets-deliberately-never-mixed))
  remain the "forward to your own SIEM" path, unrelated to this.
- **Retention defaults**: events, audit log entries, and dashboard trend
  snapshots all default to 90 days — still adjustable from Settings.
- **Impersonate**: a superadmin can sign in as any other (non-superadmin)
  account for support/debugging, from the Users list — see
  [Authentication & RBAC](Authentication-RBAC#impersonate-a-superadmin-signing-in-as-another-account)
  for the safeguards and audit trail.
- **GeoIP / Map**: an alert's (or a login's) source IP is resolved to a
  country/city/lat-long once, at write time, from a MaxMind-DB-format
  database the app downloads itself (never bundled — see Settings →
  GeoIP) — only ever for a public IP, never a private/internal one. The
  **Map** page plots it on a real, pannable/zoomable world coastline
  (traced from Natural Earth's public-domain land outline, no country
  borders/labels) plus a top-countries table, company-scoped like the
  Dashboard; the audit log shows the same resolved country next to each
  entry's IP. See
  [Honeypot Management](Honeypot-Management#-geoip-and-the-map-page).
