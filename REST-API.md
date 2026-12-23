# 🌐 REST API

![Token auth](https://img.shields.io/badge/auth-Bearer%20token-f2a83a)
![Company scoped](https://img.shields.io/badge/scope-per%20company-1b2430)
![OpenAPI](https://img.shields.io/badge/OpenAPI-live%20Swagger%20UI-85EA2D?logo=swagger&logoColor=black)

Everything you do in the web UI day to day — honeypots, events, updates,
scheduling, maintenance windows, users, backups — can also be scripted.
The API is a second door into the same house, not a looser one: a token
can do exactly what its account may do, company by company, and nothing
more.

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/api.png" alt="Swagger UI at /api" width="85%">
</p>

> [!TIP]
> The **live documentation** is built into every installation: open
> **`/api`** (Administration → API docs) for Swagger UI with every
> endpoint, parameter and response shape, and try calls right there. The
> raw schema is at `/openapi.json`. Both need a signed-in account with
> write access.

## 🔑 Getting a token

1. A superadmin switches on **API access** for the account (Users → edit).
2. The account owner opens **My account → API tokens** and creates a
   token. It is shown **once** and starts with `hhpat_`; only its hash is
   stored.
3. Send it as a bearer token:

```bash
curl -H "Authorization: Bearer hhpat_…" https://shelf.example.com/api/v1/honeypots
```

A token can be **narrowed** when it is created, never widened later
(revoke it and create a new one instead):

| Option | Effect |
|---|---|
| **Read-only** | only `GET`/`HEAD`; anything else is `403` |
| **Only these companies** | the token sees just those companies (the overlap with the account's memberships), and can write only where the account has read + write *in one of them*; superadmin-only routes and Initialize refuse it, and of the account's notification rules and send history it sees only those about its companies |
| **Expiry** | the token stops working after that date |

A token stops working the moment its account is deactivated or loses API
access. Every change made through it is in the [Audit Log](Audit-Log)
under the account's name.

## 📏 Rules that apply everywhere

- **Scope**: a `GET` needs read access to the company or honeypot it
  touches, a change needs **read + write**. Users, companies, settings,
  the audit log and backups are **superadmin-only**. See
  [Authentication & RBAC](Authentication-RBAC).
- **Out of scope is `404`, never `403`** — a `403` would itself reveal
  that the honeypot or company exists. A honeypot or company you may
  *see* but only read answers a change with `403`, and bulk or
  company-wide actions simply skip it.
- **JSON in, JSON out.** Times are ISO 8601 in UTC. Exports (`/export`)
  return CSV or JSON, with spreadsheet-formula injection neutralized in
  CSV, and are sent as they are read, so their size does not matter.
- **Long-running work is queued.** Updates, power actions, fact refreshes
  and backups start a background job and return at once; poll the
  matching `GET` (an update run, a batch, the honeypot) for the result.
- **Labels are English** in responses (alert types, statuses), whatever
  language the account uses in the web UI — a script shouldn't break when
  someone switches language.

## 📖 Examples

```bash
API=https://shelf.example.com/api/v1
AUTH="Authorization: Bearer $HONEYPOT_SHELF_TOKEN"

# Every SSH login attempt from China in the last day, as JSON
curl -H "$AUTH" "$API/events?event_type=4002&country=CN&since=$(date -u -d '1 day ago' +%FT%TZ)"

# The same, as a CSV file
curl -H "$AUTH" -o events.csv "$API/events/export?format=csv&event_type=4002&country=CN"

# Security updates on every honeypot tagged "dmz"
IDS=$(curl -s -H "$AUTH" "$API/honeypots?tag=dmz" | jq '[.[].id]')
curl -H "$AUTH" -H "Content-Type: application/json" -X POST "$API/honeypots/bulk/updates" \
     -d "{\"honeypot_ids\": $IDS, \"strategy\": \"security\"}"

# A two-hour maintenance window for every honeypot of one company
curl -H "$AUTH" -H "Content-Type: application/json" -X POST "$API/maintenance-windows" \
     -d '{"owner_company_id": "…", "name": "Switch replacement", "all_honeypots": true,
          "starts_at": "2026-11-01T20:00:00Z", "ends_at": "2026-11-01T22:00:00Z"}'
```

> [!NOTE]
> Swagger UI at `/api` has the exact fields of every request body for your
> version.

## 📚 Endpoints

### 🍯 Honeypots

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/honeypots` | List honeypots you may see (`?tag=`, `&tag_mode=and`; `?status=` one of `problem`, `reporting`, `silent`, `unreachable`, `updates`, `security`, `reboot`, the last three only among honeypots you may write; anything else gets 422) |
| `GET` | `/api/v1/attention` | [What needs attention](Honeypot-Management#-what-needs-attention): one entry per problem (`problem`, `severity`, `honeypots`), worst first |
| `POST` | `/api/v1/honeypots` | Add a honeypot |
| `GET` | `/api/v1/honeypots/{id}` | One honeypot: facts, status, hardware, disk forecast. `companies` lists only those you belong to (since 1.0.0, in lists, events and exports too) |
| `PUT` | `/api/v1/honeypots/{id}` | Edit it |
| `DELETE` | `/api/v1/honeypots/{id}` | Delete it |
| `GET` | `/api/v1/honeypots/compare?a=&b=` | What differs between two honeypots |
| `GET` | `/api/v1/honeypots/package-search?q=` | Which honeypots have a package installed (`pkg_source`: apt, flatpak, snap) |
| `GET` | `/api/v1/honeypots/config/export` | Export honeypots (structure only, no secrets) |
| `POST` | `/api/v1/honeypots/config/import` | Import that export *(superadmin, since 1.0.0: it creates companies and honeypots)* |
| `GET` | `/api/v1/honeypots/pending` | Honeypots waiting for review after [self-registration](#-self-registration-post-apiinform). Needs write access: a read-only account or token gets 403 (since 0.88.0) |
| `POST` | `/api/v1/honeypots/pending/{id}/dismiss` | Dismiss one |
| `GET` | `/api/v1/honeypots/{id}/timeline` | The History tab: notes, update runs, outages, audited actions |
| `POST` | `/api/v1/honeypots/{id}/notes` | Add a note |
| `DELETE` | `/api/v1/honeypots/{id}/notes/{note_id}` | Delete a note |
| `GET` | `/api/v1/honeypots/{id}/monitoring` | The Monitoring tab: CPU, RAM, load, network, disks, availability, services (`range_key`=`1h`·`24h`·`7d`·`30d`·`90d`, or `start`+`end`). `sample_count` counts the whole range; a long range is thinned evenly, so `truncated` is always `false` (kept for compatibility) |
| `POST` | `/api/v1/honeypots/{id}/monitoring/refresh` | Take a fresh sample now *(write)* |
| `GET` | `/api/v1/honeypots/{id}/logs` | Journal or a log file (`priority`, `unit`, `boot`, `hide_own`) |
| `POST` | `/api/v1/honeypots/{id}/test-connection` | Try an SSH connection |
| `POST` | `/api/v1/honeypots/{id}/discover-host-key` | Read the host key the server presents |
| `POST` | `/api/v1/honeypots/{id}/trust-host-key` | Pin it |
| `POST` | `/api/v1/honeypots/{id}/refresh-facts` | Re-read facts now |
| `POST` | `/api/v1/honeypots/{id}/refresh-packages` | Re-read installed packages now |
| `POST` | `/api/v1/honeypots/{id}/refresh-services` | Re-read systemd services now |
| `POST` | `/api/v1/honeypots/{id}/run-onboarding` | Prepare the SSH account (sudoers, key) |
| `POST` | `/api/v1/honeypots/{id}/recheck-readiness` | Check what the account still lacks |
| `POST` | `/api/v1/honeypots/{id}/fix-readiness-directly` | Fix it as root |
| `POST` | `/api/v1/honeypots/{id}/power` | Reboot or shut down |
| `POST` | `/api/v1/honeypots/{id}/acknowledge` | Acknowledge a problem (mutes its notifications) |
| `DELETE` | `/api/v1/honeypots/{id}/acknowledge` | Clear the acknowledgement |
| `PUT` | `/api/v1/honeypots/{id}/asset` | Purchase date, warranty, serial, note |
| `GET` | `/api/v1/honeypots/{id}/watched-files` | Watched files and when they changed |
| `PUT` | `/api/v1/honeypots/{id}/watched-files` | Set the list |
| `GET` | `/api/v1/honeypots/{id}/watched-files/{file_id}/diff` | What changed in one |
| `GET` | `/api/v1/hardware-inventory` | Every physical honeypot with its warranty |

**The Config tab** *(write access to the honeypot)*

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/honeypots/{id}/config` | Read-only root state and every OpenCanary setting with its type, read live over SSH |
| `PATCH` | `/api/v1/honeypots/{id}/config/opencanary` | Change OpenCanary settings; only the keys you send change, then OpenCanary restarts. `template` applies a template first, `settings` on top of it; send either or both. A configuration OpenCanary would not start with gets 422 and nothing is written (since 1.1.0) |
| `PUT` | `/api/v1/honeypots/{id}/config/readonly` | `{"enable": true}` — read-only root from the next boot |
| `GET` / `PUT` / `DELETE` | `/api/v1/honeypots/{id}/config/mac` | Current and next-boot MAC address; set one; back to the hardware address |

```bash
# Turn on the FTP decoy on port 2121
curl -X PATCH -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"settings": {"ftp.enabled": true, "ftp.port": 2121}}' \
     https://shelf.example.com/api/v1/honeypots/$ID/config/opencanary

# Turn it into a printer that also has Redis
curl -X PATCH -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
     -d '{"template": "printer", "settings": {"redis.enabled": true}}' \
     https://shelf.example.com/api/v1/honeypots/$ID/config/opencanary
```

**Updates and packages**

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/honeypots/{id}/packages` | Installed packages |
| `GET` | `/api/v1/honeypots/{id}/packages/held` | Held packages |
| `POST` / `DELETE` | `/api/v1/honeypots/{id}/packages/{package}/hold` | Hold or release a package |
| `GET` | `/api/v1/honeypots/{id}/packages/{package}/changelog` | Changelog since the installed version |
| `POST` | `/api/v1/honeypots/{id}/check-updates` | Look for updates now |
| `GET` | `/api/v1/honeypots/{id}/updates/preview` | Simulate an update (`strategy`) |
| `POST` | `/api/v1/honeypots/{id}/updates` | Run an update |
| `GET` | `/api/v1/honeypots/{id}/update-runs` | Past and running update runs |
| `POST` | `/api/v1/honeypots/{id}/updates/{run_id}/rollback` | Roll an update back |

**Several honeypots at once**

| Method | Path | What it does |
|---|---|---|
| `POST` | `/api/v1/honeypots/bulk/check-updates` | Look for updates |
| `POST` | `/api/v1/honeypots/bulk/updates` | Update (optionally one at a time) |
| `POST` | `/api/v1/honeypots/bulk/power` | Reboot or shut down |
| `POST` | `/api/v1/honeypots/bulk/tags/add` | Add tags |
| `POST` | `/api/v1/honeypots/bulk/tags/remove` | Remove tags |

### 🧩 OpenCanary templates and skins

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/opencanary-templates` | The [templates](Honeypot-Management#-opencanary-templates) and what each does: `description`, and per service its port, `skin` and settings |
| `GET` | `/api/v1/opencanary-templates/skins` | The [skins](Honeypot-Management#-skins) by service, with `source` (`opencanary` or `honeypotshelf`) and the `settings` to send to `PATCH …/config/opencanary` |
| `POST` | `/api/v1/opencanary-templates/deployments` | Apply one: `template`, `honeypot_ids`, and optionally `extras` (`portscan`, `llmnr`) to switch those detectors on as well. Answers `202`, with how many were `skipped` *(write)* |
| `GET` | `/api/v1/opencanary-templates/deployments` | The newest 50 and how they went *(write)* |

### 🏢 Companies, fleet-wide actions and update batches

| Method | Path | What it does |
|---|---|---|
| `GET` / `POST` | `/api/v1/companies` | List or create companies *(superadmin)* |
| `GET` / `PUT` / `DELETE` | `/api/v1/companies/{id}` | Read, edit or delete one *(superadmin)* |
| `GET` | `/api/v1/companies/{id}/members` | Who has access, at which level *(superadmin)* |
| `PUT` / `DELETE` | `/api/v1/companies/{id}/users/{user_id}` | Grant an existing account access (`{"access_level": "read"}` or `"read_write"`), or take it away *(superadmin)* |
| `PUT` / `DELETE` | `/api/v1/companies/{id}/honeypots/{honeypot_id}` | Add an existing honeypot to the company, or take it out (never deletes it) *(superadmin)* |
| `GET` / `PUT` | `/api/v1/companies/{id}/syslog` | Where this company's alerts are forwarded *(superadmin)* |
| `GET` / `PUT` | `/api/v1/companies/all/syslog` | The fleet-wide alert target *(superadmin)* |
| `POST` | `/api/v1/companies/{id}/check-updates` | Look for updates on its honeypots |
| `POST` | `/api/v1/companies/{id}/updates` | Update its honeypots |
| `POST` | `/api/v1/companies/{id}/power` | Reboot or shut down its honeypots |
| `POST` | `/api/v1/companies/all/check-updates` · `/updates` · `/power` | The same for every honeypot you may write |
| `GET` | `/api/v1/companies/batches` | Recent update batches |
| `GET` | `/api/v1/companies/batches/{id}` | One batch with per-honeypot state |
| `POST` | `/api/v1/companies/batches/{id}/retry` | Run again where it failed |

### 📋 Events

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/events` | Events, newest first, 50 per page (`honeypot_id`, `event_type`, `src_ip`, `country`, `city`, `asn`, `company_id`, `since`, `until`, `include_ignored`, `page`). Each carries `severity` (`internal`, `login`, `scan`), `country_code`, `city`, `asn` and `as_name` |
| `GET` | `/api/v1/events/export` | The same filters as CSV or JSON |
| `GET` | `/api/v1/events/attackers` | One entry per source address, 50 per page: the event filters plus `sort` (`events`, `honeypots`, `last_seen`), `min_honeypots`, `min_companies` |
| `GET` | `/api/v1/events/providers` | The ten networks most events came from (`company_id`, `since`, `until`) |
| `GET` | `/api/v1/blocklists` | Every visible company's blocklist settings, and whether sharing is on |
| `PUT` | `/api/v1/blocklists/{company_id}` | Set one: `enabled`, `min_events`, `min_honeypots`, `window_days`, `include_scans` |
| `POST` | `/api/v1/blocklists/{company_id}/url` | A new secret download address, returned this once; the old one stops working |
| `GET` | `/api/v1/blocklists/{company_id}/addresses` | What is on it now (a preview while it is off) |
| `PUT` | `/api/v1/blocklists/sharing` | Share addresses between companies (superadmin) |
| `GET` | `/api/v1/events/ignored` | Ignored sources |
| `POST` | `/api/v1/events/ignored` | Ignore an address or network |
| `DELETE` | `/api/v1/events/ignored/{id}` | Stop ignoring it |
| `GET` | `/api/v1/dashboard/trends` | The Dashboard's daily trend numbers |
| `GET` | `/api/v1/dashboard/map` | The Map: located sources with coordinates and counts, top countries, busiest internal sources (`range`: `1h`, `24h`, `7d`, `30d`, `all`; `company_id`) |
| `GET` | `/api/v1/search?q=` | The header search: honeypots, companies, tasks, rules, users |

### 📅 Scheduling and maintenance windows

| Method | Path | What it does |
|---|---|---|
| `GET` / `POST` | `/api/v1/scheduling` | List or create scheduled tasks |
| `GET` / `PUT` / `DELETE` | `/api/v1/scheduling/{id}` | Read, edit or delete one |
| `POST` | `/api/v1/scheduling/{id}/enable` · `/disable` · `/run-now` | Switch it on or off, or run it now |
| `GET` | `/api/v1/scheduling/cron-preview?cron_expression=&timezone=` | The next five runs of a cron expression |
| `GET` | `/api/v1/scheduling/calendar?month=YYYY-MM` | The month calendar |
| `GET` / `POST` | `/api/v1/maintenance-windows` | List or create maintenance windows |
| `GET` / `PUT` / `DELETE` | `/api/v1/maintenance-windows/{id}` | Read, edit or delete one |
| `POST` | `/api/v1/maintenance-windows/{id}/end` | End it now |

### 🌱 Initialize

Turn a fresh device into a honeypot, like the [Initialize](Honeypot-Initialize)
page *(read + write access, with a token not limited to some companies — a new device belongs to no company yet, and the history covers the whole fleet)*.

| Method | Path | What it does |
|---|---|---|
| `POST` | `/api/v1/initialize` | Start a run (same fields as the form); answers `202` with a `run_id` |
| `GET` | `/api/v1/initialize/runs/{run_id}` | Its progress: current step, output so far (`?since=` for only new lines), and when `done`: `ok`, `error` and the host key fingerprint |
| `GET` | `/api/v1/initialize/history` | The last 50 runs |
| `GET` | `/api/v1/initialize/history/{id}` | One past run with its full output |

Only the account that started a run can follow it. The device's
password and VPN keys are used for the run and never returned or stored.

### 🔔 Your notifications

Every account manages its own rules, whatever its access level — for the
companies and honeypots it can see.

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/notifications/alert-types` | The OpenCanary alert types a rule can filter on |
| `GET` / `POST` | `/api/v1/notifications/rules` | Your rules, or create one |
| `GET` / `PUT` / `DELETE` | `/api/v1/notifications/rules/{id}` | Read, edit or delete one |
| `POST` | `/api/v1/notifications/rules/{id}/test` | Send a test message |
| `GET` | `/api/v1/notifications/history` | Your last 200 sends, including muted ones |
| `GET` / `POST` | `/api/v1/notifications/reports` | Your [regular reports](Notifications#-regular-reports), or create one |
| `GET` / `PUT` / `DELETE` | `/api/v1/notifications/reports/{id}` | Read, replace or delete one |
| `GET` | `/api/v1/notifications/reports/{id}/data` | Its figures as they would go out now, as JSON |
| `POST` | `/api/v1/notifications/reports/{id}/send` | Send it now; the outcome is in the history |

A rule's [unusual activity](Notifications#-unusual-activity) switches are
`notify_on_internal_source`, `notify_on_event_spike` and
`notify_on_multi_honeypot` (with `multi_honeypot_count`).

A company-limited token sees only the reports about its own companies and
honeypots, and can't set up one about *everything you can see*.

A channel token (Telegram, Pushover, ...) is write-only: responses only
say `has_channel_token`, and leaving it out of an edit keeps it.

### 👤 Your own account

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/account` | Who the token belongs to, its access, language and `theme` |
| `POST` | `/api/v1/account/locale` | Change your UI language |
| `POST` | `/api/v1/account/theme` | Colour theme: `{"theme": "dark"}`, `"light"` or `"system"` |
| `GET` | `/api/v1/locales` | Available languages |
| `GET` / `POST` / `DELETE` | `/api/v1/account/saved-views[/{id}]` | Saved honeypot-list views (`q`, `tag`, `tag_mode`, `status`) |
| `GET` / `POST` / `DELETE` | `/api/v1/account/saved-log-views[/{id}]` | Saved Logs-tab views |
| `GET` / `PUT` | `/api/v1/account/dashboard-layout` | Your Dashboard's section order (`attention`, `overview`, `companies`, `trend`, `types`, `recent`) |

### 👑 Superadmin only

| Method | Path | What it does |
|---|---|---|
| `GET` / `POST` | `/api/v1/users` | List or create users |
| `GET` / `PUT` / `DELETE` | `/api/v1/users/{id}` | Read, edit (memberships, access levels) or delete one |
| `POST` | `/api/v1/users/{id}/deactivate` | Deactivate |
| `POST` | `/api/v1/users/{id}/reset-password` | Set a temporary password |
| `POST` | `/api/v1/users/{id}/sessions/revoke-all` | Sign them out everywhere |
| `GET` | `/api/v1/audit` · `/api/v1/audit/export` | The audit log, or an export of it |
| `GET` | `/api/v1/terminal-recordings[/{id}]` | Recorded terminal sessions |
| `GET` | `/api/v1/settings` | Current settings (no secrets); `timescaledb` holds the TimescaleDB version and compression ages, `null` on PostgreSQL |
| `GET` / `PATCH` | `/api/v1/settings/checks` | Timeouts and background-check intervals |
| `GET` / `PATCH` | `/api/v1/settings/retention` | How long each kind of history is kept (`null` = forever) |
| `GET` / `PATCH` | `/api/v1/settings/sign-in-policy` | Session length, inactivity, lockout, required second factor, confirming before sensitive actions; `GET` also lists the accounts without a second factor. The allowed networks are read-only (`/api/v1/settings`) |
| `GET` / `PUT` | `/api/v1/settings/geoip` | GeoIP source and the provider database (`asn_url`, `""` removes it); the URLs are write-only |
| `POST` | `/api/v1/settings/geoip/refresh` | Download the database now |
| `GET` / `PUT` | `/api/v1/settings/mac-vendors` | MAC manufacturer list source |
| `POST` | `/api/v1/settings/mac-vendors/refresh` | Download the list now |
| `GET` | `/api/v1/settings/update` | Installed and newest version |
| `POST` | `/api/v1/settings/update/check` · `/upgrade` | Look for a new version, or upgrade |
| `POST` | `/api/v1/backup` | Download an encrypted backup of everything |
| `GET` / `PUT` | `/api/v1/backup/auto` | Automatic backup settings |
| `POST` | `/api/v1/backup/auto/run` | Make an automatic backup now |
| `GET` / `DELETE` | `/api/v1/backup/auto/files/{name}` | Download or delete a stored backup |

> [!NOTE]
> `GET /api/blocklist/<token>.txt` is the one address under `/api/` that
> takes no bearer token: [firewalls](Events-and-Attackers#-the-blocklist)
> download the list from it, and the token is in the address.

## 📈 Metrics for Prometheus

`GET /api/v1/metrics` answers in the Prometheus text format. Give the
scraper a **read-only** token; it sees the honeypots that token sees, and
nothing is measured over SSH at scrape time.

```yaml
scrape_configs:
  - job_name: honeypotshelf
    metrics_path: /api/v1/metrics
    scheme: https
    authorization:
      credentials: <API token>
    static_configs:
      - targets: ["shelf.example.com"]
```

Every `honeypotshelf_honeypot_*` metric carries the labels `id`,
`honeypot` and `company`:

| Metric (after `honeypotshelf_honeypot_`) | Meaning |
|---|---|
| `up` | answered its last SSH check |
| `reporting` · `event_poll_timestamp_seconds` | its OpenCanary log is being read; when it was last read |
| `opencanary_active` | the OpenCanary service runs |
| `events_24h` | events of the last 24 hours, without ignored sources |
| `ssh_failures_total` | failed SSH connections (a counter) |
| `cpu_percent` · `memory_percent` · `load1` · `disk_percent` · `failed_units` · `sample_timestamp_seconds` | the newest monitoring sample |
| `uptime_seconds` | uptime at the last facts refresh |
| `pending_updates` · `pending_security_updates` · `reboot_required` | only with write access, like in the web UI |

Without a honeypot: `honeypotshelf_info` (the version),
`honeypotshelf_honeypots`, and for a superadmin's token
`honeypotshelf_queue_length`, the background jobs waiting for a worker.

## 📡 Self-registration: `POST /api/inform`

A honeypot that isn't known yet can announce itself, so nobody has to
type its address in. It shows up at the top of the **Honeypots** page, under *Pending*, for a superadmin to review —
nothing is trusted, and adding it still goes through the normal form and
the host-key check.

> [!NOTE]
> After 30 rejected calls in 5 minutes an address gets `429` instead of
> `401`, and those are not written to the audit log.

```bash
curl -X POST https://shelf.example.com/api/inform \
     -H "Authorization: Bearer $INFORM_TOKEN" -H "Content-Type: application/json" \
     -d "{\"hostname\": \"$(hostname)\", \"os_version\": \"$(. /etc/os-release; echo $PRETTY_NAME)\"}"
```

The bearer is either the shared `INFORM_TOKEN` from
[Configuration](Configuration), or a personal API token of an account with
write access (not read-only, not limited to companies — a new honeypot
belongs to no company yet). A refused attempt is audited.

A device announcing itself again replaces its earlier entry. At most 200
devices wait at a time (`429` beyond that), and one nobody added is
deleted after 30 days.

## 🚧 Not in the API

> [!IMPORTANT]
> These parts of the web UI have **no REST endpoint**, on purpose.

Secrets, lock-out risk, or nothing a script could sensibly drive:

- the interactive **SSH terminal** and **Logs → Follow live** (WebSockets);
- **SSH key rotation**, **LDAP/OIDC**, the sign-in policy's **allowed
  networks**, **SMTP** and the **audit log syslog** settings;
- the readiness "Fix it" flow's one-time root password;
- **VPN** settings (NetBird, WireGuard): a setup key is a secret, and a
  wrong setting cuts the app off from every honeypot behind the VPN;
- turning **terminal recording** on or off: a person decides that, not a
  script (reading the setting and the recordings is in the API);
- **Impersonate** ([why](Authentication-RBAC#impersonate-a-superadmin-signing-in-as-another-account));
- **restoring** a backup — it replaces every account and token, the
  caller's included;
- your own **password, TOTP, passkeys and API tokens**.
