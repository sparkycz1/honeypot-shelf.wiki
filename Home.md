<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/app/web/static/img/logo.png" alt="Honeypot Shelf" height="90">
</p>

<p align="center"><em>A fleet of decoys, watched from one browser tab — every fake login attempt lands here first.</em></p>

<p align="center">
  <a href="https://github.com/sparkycz1/honeypot-shelf/releases/latest"><img src="https://img.shields.io/github/v/release/sparkycz1/honeypot-shelf?color=f2a83a&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/OpenCanary-honeypots-1b2430" alt="OpenCanary">
  <img src="https://img.shields.io/badge/multi--company-RBAC-1b2430" alt="Multi-company RBAC">
  <img src="https://img.shields.io/badge/i18n-English%20%7C%20%C4%8Ce%C5%A1tina-f2a83a" alt="English and Czech">
</p>

**Honeypot Shelf** manages and monitors a fleet of
[OpenCanary](https://github.com/thinkst/opencanary) honeypots — Raspberry
Pis, Debian or Ubuntu boxes at customer sites — for **many companies at
once**. It reads every alert straight off each honeypot over SSH, shows
where the attacks come from, notifies the right people, and keeps the
honeypots themselves patched and healthy.

![Dashboard](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/dashboard.png)

## 🧭 Start here

| I want to... | Read |
|---|---|
| 🚀 install it, update it, back it up | [Installation](Installation) · [Configuration](Configuration) |
| 🔒 put it behind HTTPS | [Caddy](Reverse-Proxy-Caddy) (bundled, easiest) · [nginx](Reverse-Proxy-Nginx) · [Traefik](Reverse-Proxy-Traefik) |
| 🌱 turn a fresh Raspberry Pi into a honeypot | [Initialize](Honeypot-Initialize) |
| 🍯 add, watch and maintain honeypots | [Honeypot Management](Honeypot-Management) |
| 🔔 get alerted by email, push or chat | [Notifications](Notifications) |
| ⏱️ automate updates and reboots | [Scheduling](Scheduling) |
| 🔐 give people access to their company only | [Authentication & RBAC](Authentication-RBAC) |
| 📝 prove who did what | [Audit Log](Audit-Log) |
| 🌐 script it | [REST API](REST-API) |
| 🏗️ understand or change the code | [Architecture](Architecture) · [Development](Development) |

## 🔄 How it works

```mermaid
flowchart LR
    Attacker(("👤 Intruder")) -.->|"tries SSH, HTTP, SMB..."| HP
    subgraph Site["Customer site"]
      HP["🍯 OpenCanary honeypot<br/>(Raspberry Pi)"]
    end
    subgraph Shelf["Honeypot Shelf"]
      W["⚙️ worker"] --> DB[("PostgreSQL")]
      Web["🌐 web UI + API"] --> DB
    end
    W -->|"SSH: read new alerts,<br/>facts, health, updates"| HP
    Web --> You(("🧑‍💻 You"))
    W -->|"email · webhook · push · chat · syslog"| Notify(("🔔"))

    classDef hp fill:#f2a83a,stroke:#1b2430,color:#1b2430
    classDef app fill:#1b2430,stroke:#f2a83a,color:#fff
    class HP hp
    class W,Web app
```

- **Nothing to install on the honeypot.** The worker connects over SSH
  (VPN-friendly: NetBird or WireGuard for sites behind NAT) and reads
  what's new in OpenCanary's own log.
- **Two health signals, never mixed up:** *SSH reachable* is the box
  answering; *OpenCanary reporting* is the honeypot software itself
  alive.
- **Company scoping everywhere.** A user sees only the companies they
  belong to — on every page, in every export, in the API. A honeypot
  shared by two companies doesn't tell either about the other.
- **On any screen**, from a phone to 4K, dark or light.

## ✨ What's in the box

| | |
|---|---|
| 📊 **Dashboard** | [What needs attention](Honeypot-Management#-what-needs-attention), worst first; counts that turn red only for a problem and open what they count; events per day and per alert type — each account arranges its own |
| 🍯 **Honeypots** | Overview, monitoring charts, activity, history, updates with rollback, browser SSH terminal, logs, OpenCanary module editor, MAC address, watched files, hardware and warranties, compare two, bulk actions, tags, status filter, saved views, CSV/JSON export |
| 📋 **Events** | Every alert across the fleet, coloured by how serious it is, with filters and export; *ignored sources* for expected visitors |
| 🎯 **Attackers** | [One row per address](Events-and-Attackers#-attackers): what it did, on how many honeypots and companies, from which provider |
| 🧱 **Blocklist** | [A list of attackers](Events-and-Attackers#-the-blocklist) a company's firewall downloads by itself; off by default |
| 🗺️ **Map** | Where attacks come from, on a zoomable world map (GeoIP); click a dot to see its events |
| 🔔 **Notifications** | Self-service rules, including [unusual activity](Notifications#-unusual-activity): email, webhook, ntfy, Gotify, Telegram, Discord, Pushover, Mattermost, Slack, Teams. Plus [weekly or monthly reports](Notifications#-regular-reports) by e-mail |
| 🎭 **OpenCanary templates** | [Turn honeypots into a NAS, a mail server, a camera or one of 11 other devices](Honeypot-Management#-opencanary-templates) in one step, then tune each |
| 👗 **Skins** | [Fake sign-in pages and banners](Honeypot-Management#-skins) for the decoy services, with previews |
| 🌱 **Initialize** | Provision a fresh device into a honeypot, live |
| ⏱️ **Scheduling** | Cron tasks per time zone, maintenance windows, a calendar |
| 🏢 **Companies** | Each company's honeypots, users and syslog target |
| 🔎 **Search** | Press `/` anywhere: honeypots, companies, tasks, rules, users |
| ⚙️ **Settings** | Checks and retention, sign-in policy, LDAP/OIDC/SMTP/syslog, GeoIP, VPN, terminal recording, backups, one-click update |
| 🌐 **API docs** | Live Swagger UI at `/api` over the [REST API](REST-API), [metrics for Prometheus](REST-API#-metrics-for-prometheus) |

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypot-activity.png" alt="Activity tab"><br><sub><b>Activity</b> — what one honeypot caught</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/map.png" alt="Map"><br><sub><b>Map</b> — where it came from</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/dashboard-light.png" alt="Dashboard in the light theme"><br><sub><b>Light theme</b>, or whatever the system is set to</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/attackers.png" alt="Attackers"><br><sub><b>Attackers</b> — who was behind it</sub></td>
  </tr>
</table>

## 🔒 Settled product decisions

> [!NOTE]
> These were decided on purpose. Please open an issue to discuss before
> changing any of them.

- **Only a superadmin creates companies, honeypots and users.** A
  `READ_WRITE` member manages the honeypots already in their company
  (edit, delete, terminal, updates, power); Companies, Users, Settings and
  the Audit log are superadmin-only, grouped under **Administration**.
- **Notifications are self-service.** Every user, whatever their access
  level, creates their own named rules for the companies or honeypots
  they can see — deliberately simpler than an admin-run rules engine.
  The [three syslog targets](Honeypot-Management#-three-syslog-targets-deliberately-never-mixed)
  are the separate "forward to your SIEM" path.
- **Retention defaults to 90 days** for events, audit entries and
  dashboard trends; adjustable in Settings.
- **Impersonate**: a superadmin can sign in as a non-superadmin account
  for support, with safeguards and a full audit trail — see
  [Authentication & RBAC](Authentication-RBAC#impersonate-a-superadmin-signing-in-as-another-account).
- **The blocklist is off by default** and covers a company's own
  honeypots. Only a superadmin can switch on sharing addresses between
  companies, and a company's name never goes with them.
- **GeoIP happens once, at write time, for public addresses only**, from
  a MaxMind-format database the app downloads itself (never bundled).
  Internal addresses show as *internal network*.

## 🧬 Family

Honeypot Shelf is the sister project of
[debcontrol](https://github.com/sparkycz1/debcontrol) (Debian fleet
management): the stack, the look, the sign-in system and the whole SSH
management layer come from there, and a honeypot is managed the way a
machine is there. The
[CLAUDE.md](https://github.com/sparkycz1/honeypot-shelf/blob/main/CLAUDE.md)
in the repository lists exactly what was reused and what is different.
