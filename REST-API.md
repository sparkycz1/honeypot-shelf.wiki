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
| **Only these companies** | the token sees just those companies (the overlap with the account's memberships); superadmin-only routes refuse it |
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
  that the honeypot or company exists.
- **JSON in, JSON out.** Times are ISO 8601 in UTC. Exports (`/export`)
  return CSV or JSON, with spreadsheet-formula injection neutralized in
  CSV.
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
| `GET` | `/api/v1/honeypots` | List honeypots you may see (`?tag=`, `&tag_mode=and`) |
| `POST` | `/api/v1/honeypots` | Add a honeypot |
| `GET` | `/api/v1/honeypots/{id}` | One honeypot: facts, status, hardware, disk forecast |
| `PUT` | `/api/v1/honeypots/{id}` | Edit it |
| `DELETE` | `/api/v1/honeypots/{id}` | Delete it |
| `GET` | `/api/v1/honeypots/compare?a=&b=` | What differs between two honeypots |
| `GET` | `/api/v1/honeypots/package-search?q=` | Which honeypots have a package installed (`pkg_source`: apt, flatpak, snap) |
| `GET` | `/api/v1/honeypots/config/export` | Export honeypots (structure only, no secrets) |
| `POST` | `/api/v1/honeypots/config/import` | Import that export |
| `GET` | `/api/v1/honeypots/pending` | Honeypots waiting for review after [self-registration](#-self-registration-post-apiinform) |
| `POST` | `/api/v1/honeypots/pending/{id}/dismiss` | Dismiss one |
| `GET` | `/api/v1/honeypots/{id}/timeline` | The History tab: notes, update runs, outages, audited actions |
| `POST` | `/api/v1/honeypots/{id}/notes` | Add a note |
| `DELETE` | `/api/v1/honeypots/{id}/notes/{note_id}` | Delete a note |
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

### 🏢 Companies, fleet-wide actions and update batches

| Method | Path | What it does |
|---|---|---|
| `GET` / `POST` | `/api/v1/companies` | List or create companies *(superadmin)* |
| `GET` / `PUT` / `DELETE` | `/api/v1/companies/{id}` | Read, edit or delete one *(superadmin)* |
| `GET` | `/api/v1/companies/{id}/members` | Who has access, at which level *(superadmin)* |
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
| `GET` | `/api/v1/events` | Events, newest first, 50 per page (`honeypot_id`, `event_type`, `src_ip`, `country`, `since`, `until`, `include_ignored`, `page`) |
| `GET` | `/api/v1/events/export` | The same filters as CSV or JSON |
| `GET` | `/api/v1/events/ignored` | Ignored sources |
| `POST` | `/api/v1/events/ignored` | Ignore an address or network |
| `DELETE` | `/api/v1/events/ignored/{id}` | Stop ignoring it |
| `GET` | `/api/v1/dashboard/trends` | The Dashboard's daily trend numbers |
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

### 👤 Your own account

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/account` | Who the token belongs to, and its access |
| `POST` | `/api/v1/account/locale` | Change your UI language |
| `GET` | `/api/v1/locales` | Available languages |
| `GET` / `POST` / `DELETE` | `/api/v1/account/saved-views[/{id}]` | Saved honeypot-list views |
| `GET` / `POST` / `DELETE` | `/api/v1/account/saved-log-views[/{id}]` | Saved Logs-tab views |
| `GET` / `PUT` | `/api/v1/account/dashboard-layout` | Your Dashboard's section order |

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
| `GET` | `/api/v1/settings` | Current settings (no secrets) |
| `GET` | `/api/v1/settings/update` | Installed and newest version |
| `POST` | `/api/v1/settings/update/check` · `/upgrade` | Look for a new version, or upgrade |
| `POST` | `/api/v1/backup` | Download an encrypted backup of everything |
| `GET` / `PUT` | `/api/v1/backup/auto` | Automatic backup settings |
| `POST` | `/api/v1/backup/auto/run` | Make an automatic backup now |
| `GET` / `DELETE` | `/api/v1/backup/auto/files/{name}` | Download or delete a stored backup |

## 📡 Self-registration: `POST /api/inform`

A honeypot that isn't known yet can announce itself, so nobody has to
type its address in. It shows up at the top of the **Honeypots** page, under *Pending*, for a superadmin to review —
nothing is trusted, and adding it still goes through the normal form and
the host-key check.

```bash
curl -X POST https://shelf.example.com/api/inform \
     -H "Authorization: Bearer $INFORM_TOKEN" -H "Content-Type: application/json" \
     -d "{\"hostname\": \"$(hostname)\", \"os_version\": \"$(. /etc/os-release; echo $PRETTY_NAME)\"}"
```

The bearer is either the shared `INFORM_TOKEN` from
[Configuration](Configuration), or a personal API token of an account with
write access (not read-only, not limited to companies — a new honeypot
belongs to no company yet). A refused attempt is audited.

## 🚧 Not in the API (yet)

> [!IMPORTANT]
> These parts of the web UI have **no REST endpoint today**. Some are
> deliberate, the rest are gaps to close.

**Deliberately web-only** — secrets, lock-out risk, or nothing a script
could sensibly drive:

- the interactive **SSH terminal** and **Logs → Follow live** (WebSockets);
- **SSH key rotation**, **LDAP/OIDC**, **sign-in policy** and **syslog**
  settings;
- the readiness "Fix it" flow's one-time root password;
- **Impersonate** ([why](Authentication-RBAC#impersonate-a-superadmin-signing-in-as-another-account));
- **restoring** a backup — it replaces every account and token, the
  caller's included;
- your own **password, TOTP, passkeys and API tokens**.

**Gaps** — web-only today, planned for the API:

- **Notification rules** and their delivery history;
- **Initialize** runs;
- the honeypot **Config** tab (OpenCanary modules, read-only root, MAC address);
- **Monitoring** history (CPU, memory, disks, services) and the **Map** data;
- attaching an existing honeypot or user to a company, and a company's own syslog target;
- the other **Settings** tabs (Checks & retention, GeoIP, VPN, MAC manufacturers, terminal recording).
