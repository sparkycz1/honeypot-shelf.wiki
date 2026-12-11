# 🚀 Installation

*One `docker compose up`, and the fleet-watching begins.*

## Quick start (Docker) — recommended

```bash
git clone https://github.com/sparkycz1/honeypot-shelf.git
cd honeypot-shelf
python3 scripts/setup.py
```

`scripts/setup.py` is a self-contained wizard — it needs only a system
`python3` and Docker. It:

1. 🔐 **generates every secret** (`SECRET_KEY`, `ENCRYPTION_KEY`,
   `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `INFORM_TOKEN`);
2. ❓ **asks a few questions** — time zone, the database (bundled
   PostgreSQL, bundled TimescaleDB, or your own — the password is generated
   into `.env` and the wizard waits while you create the user with it),
   the bundled Caddy reverse proxy
   (domain and email), whether people reach it over HTTPS (sets
   `APP_ENV=production`), the optional VPN sidecar, whether the port should
   only accept local connections, event retention, the default UI
   language, the host port, and the superadmin password (typed twice,
   never printed);
3. 🚀 **writes `.env`, applies the database migration, starts the stack**,
   waits until it is healthy and creates the first superadmin, `admin`.

Running it again on an existing installation only adds new
`.env.example` variables and restarts the stack, like
[`scripts/upgrade.sh`](#updating) — it never regenerates secrets or
touches your data. The VPN provider itself is set up later in
Settings → VPN, see
[VPN connectivity](Honeypot-Management#-vpn-connectivity-netbird-or-wireguard).

Once it finishes, log in and create at least one `Company` and one
`Honeypot` from the Companies/Honeypots pages (both superadmin-only) —
nothing shows up on the Dashboard before that. Pin that honeypot's SSH
host key and events start arriving automatically, no setup needed on the
Pi itself — see [Honeypot Management](Honeypot-Management#-how-events-arrive-an-ssh-poll-nothing-pushed).

## Manual setup

If you'd rather configure everything by hand instead of using
`scripts/setup.py`:

```bash
cp .env.example .env
python3 scripts/generate_secrets.py
```

Paste the printed values (`SECRET_KEY`, `ENCRYPTION_KEY`,
`POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `INFORM_TOKEN`)
into `.env`. Optionally set `TZ` (e.g. `Europe/Prague`); defaults to UTC.
Choose what runs with `COMPOSE_PROFILES` ([below](#-what-runs-compose-profiles);
the example's `postgres` = bundled PostgreSQL, no Caddy). Every variable is
explained on [Configuration](Configuration).

> [!IMPORTANT]
> Once the app sits behind TLS, set `APP_ENV=production` in `.env`: session
> cookies are then marked `Secure` and browsers get HSTS. `setup.py` does
> this for you; an installation set up before 0.83.2 still says
> `development` and should be switched (then `docker compose up -d`).

Then:

```bash
docker compose up -d --build
```

`alembic/versions/` already ships the initial schema migration; the
one-shot `migrate` service applies it automatically (`alembic upgrade
head`) before `web`/`worker`/`beat` start. Need a new migration? See
[Development](Development#adding-a-migration).

The app listens on `APP_PORT` (default `8080`, plain HTTP, all interfaces
by default — meant to sit behind a TLS-terminating reverse proxy; set
`APP_BIND_ADDRESS=127.0.0.1` in `.env` — no `docker-compose.yml` edit
needed — or firewall the port off if you don't want that). Point your own
nginx/Traefik/Caddy at it — see the reverse-proxy guides:
[nginx](Reverse-Proxy-Nginx) · [Traefik](Reverse-Proxy-Traefik) ·
[Caddy (standalone)](Reverse-Proxy-Caddy). Or use the **bundled Caddy**
(automatic HTTPS via Let's Encrypt): set `DOMAIN` and `ACME_EMAIL` in
`.env`, point that domain's DNS at this host, open ports 80/tcp, 443/tcp
and 443/udp, add `caddy` to `COMPOSE_PROFILES` (e.g. `postgres,caddy`) and
run `docker compose up -d --build` again.

If a honeypot sits behind a NAT with no port forwarded to it, add
`-f docker-compose.vpn.yml` (`docker compose -f docker-compose.yml -f
docker-compose.vpn.yml up -d --build`; works with the `caddy` profile too) and connect either NetBird or WireGuard from Settings → VPN once
the app is running — see [VPN
connectivity](Honeypot-Management#-vpn-connectivity-netbird-or-wireguard) for what this does, which of the two to pick, and
why it's a separate container.

The NetBird client built into the image is pinned to an exact version by
`NETBIRD_VERSION` in `.env` (see `.env.example`) — `docker-compose.yml`
passes it to the build, and a build without it stops with a message
saying so. Bump it there deliberately, then rebuild: a newer client may
not read the identity an older one registered, and then needs a fresh
setup key once.

Then create the first superadmin account:

```bash
docker compose exec web python scripts/create_admin.py --username admin
```

Log in, then create at least one `Company` and one `Honeypot` from the
Companies/Honeypots pages — nothing shows up on the Dashboard before
that.

> [!WARNING]
> The app speaks **plain HTTP only**. Always put TLS termination in front
> of it, and firewall its port off (or set `APP_BIND_ADDRESS=127.0.0.1` in
> `.env`) if you don't want it reachable directly.

> [!WARNING]
> Two features are browser-disabled outright on plain HTTP, for any origin
> other than `http://localhost` — entirely absent from `window`/
> `navigator`, no server-side workaround: **WebAuthn/passkeys** (My
> account → Passkeys shows "This browser doesn't support passkeys" even in
> a browser that does) and **the honeypot terminal's clipboard copy/paste**
> (Ctrl+C/Ctrl+V and right-click copy; native Ctrl+V still works, since
> that skips the Clipboard API). Both need a real "secure context" —
> HTTPS (an `https://` reverse proxy, Caddy or otherwise) or
> `http://localhost` on the machine Honeypot Shelf runs on. A plain HTTP
> LAN IP/hostname (`http://192.168.1.x:8080`) satisfies neither, no matter
> how the app or host firewall is configured.
>
> **No public domain needed on a LAN-only deployment.** A browser treats
> any `https://` origin as secure regardless of certificate trust — a
> self-signed one is enough, at the cost of a one-time "proceed anyway"
> click per client. The bundled Caddy can mint one itself: in
> `./Caddyfile`, replace the site address with `tls internal` —
> ```
> :443 {
>     tls internal
>     reverse_proxy web:8080
> }
> ```
> then, with `caddy` in `COMPOSE_PROFILES`, `docker compose up -d --build`
> and open `https://<this-host's-LAN-IP>`. `DOMAIN`/`ACME_EMAIL`
> aren't needed here. To stop the browser warning permanently, install
> Caddy's local CA on each client (`docker compose exec caddy caddy trust`
> prints where to find it) — cosmetic only, WebAuthn/clipboard work either
> way once the page loads over `https://`.
>
> **Already have HTTPS via a reverse proxy and still seeing this?** The
> app also needs to know the request arrived as HTTPS — otherwise it
> builds/verifies URLs as if still plain HTTP, failing WebAuthn
> ("Unexpected client data origin") and OIDC login the same way. Fixed by
> `TRUSTED_PROXY_IPS` (`.env.example`, default `*`) — already on for every
> setup above. See `app/core/proxy_headers.py` and
> [Authentication & RBAC](Authentication-RBAC) for the full story.
>
> **Audit log / rate limiter showing the proxy's IP instead of the real
> client's?** A separate, off-by-default fix — `TRUST_FORWARDED_FOR`
> (`.env.example`) — trusting it from anyone would let an attacker defeat
> the login rate limiter by spoofing a new "source" every attempt. Turn it
> on once `TRUSTED_PROXY_IPS` is narrowed to your real proxy (not `*`).

### Database tuning

The bundled PostgreSQL and TimescaleDB read the same `POSTGRES_*`
variables from `.env`, active from the first start, with defaults sized
for **about 100 honeypots** on a modest host; autovacuum runs more often
than stock (scale factors 0.05 / 0.02) so the nightly purges don't leave
dead rows behind. Change a value in `.env`, then `docker compose up -d`
(the database restarts with it). With your own PostgreSQL set the same
parameters in its `postgresql.conf`.

| Variable (PostgreSQL setting) | ~100 (default) | ~500 | ~1 000 | ~5 000 |
|---|---|---|---|---|
| RAM for the database | ~1 GB | 2–4 GB | 4–8 GB | 16–32 GB |
| `POSTGRES_SHARED_BUFFERS` (`shared_buffers`, ~25 % of it) | 256MB | 1GB | 2GB | 6GB |
| `POSTGRES_EFFECTIVE_CACHE_SIZE` (`effective_cache_size`, ~75 %) | 768MB | 3GB | 6GB | 18GB |
| `POSTGRES_WORK_MEM` (`work_mem`) | 8MB | 16MB | 16MB | 32MB |
| `POSTGRES_MAINTENANCE_WORK_MEM` (`maintenance_work_mem`) | 128MB | 256MB | 512MB | 1GB |
| `POSTGRES_MAX_CONNECTIONS` (`max_connections`) | 100 | 100 | 150 | 300 |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` (web) | 10 / 20 | 15 / 30 | 20 / 40 | 30 / 60 |
| TimescaleDB: `TIMESCALEDB_MAX_BACKGROUND_WORKERS` | 4 | 4 | 8 | 16 |
| TimescaleDB: `TIMESCALEDB_MAX_WORKER_PROCESSES` (`max_worker_processes`) | 16 | 16 | 24 | 32 |

- **`max_connections`** ≥ `DB_POOL_SIZE + DB_MAX_OVERFLOW` + worker
  replicas × concurrency + ~10 (beat, migrate, psql).
- **`shared_buffers`** about a quarter of the database's RAM,
  **`effective_cache_size`** about three quarters (it allocates nothing).
- **`work_mem`** is per sort/hash per query: keep `work_mem ×
  max_connections` well under the database's RAM.
- **TimescaleDB background workers** run its compression and retention
  jobs; `max_worker_processes` must cover them plus PostgreSQL's own 8
  parallel workers and a few spare.

## 🧩 What runs: Compose profiles

`web`, `worker`, `beat`, `migrate` and Redis always run. Everything else is
a [Compose profile](https://docs.docker.com/compose/how-tos/profiles/),
switched on by `COMPOSE_PROFILES` in `.env` (read by `docker compose`
itself, so no `--profile` flags are needed):

| Profile | Service | What it is |
|---|---|---|
| `postgres` | `db` | the bundled PostgreSQL 18.7 (`pg_data` volume) |
| `timescaledb` | `timescaledb` | the bundled TimescaleDB 2.32.3 on PostgreSQL 18.7 (`ts_data` volume) — never together with `postgres` |
| `caddy` | `caddy` | the bundled Caddy reverse proxy with automatic HTTPS ([Reverse Proxy - Caddy](Reverse-Proxy-Caddy)) |

| `COMPOSE_PROFILES=` | Result |
|---|---|
| `postgres` | bundled PostgreSQL, no proxy (the default) |
| `postgres,caddy` | bundled PostgreSQL behind the bundled Caddy |
| `timescaledb` / `timescaledb,caddy` | bundled TimescaleDB, without / with Caddy |
| *(empty)* / `caddy` | your own PostgreSQL, without / with Caddy |

The **VPN sidecar** stays a separate file (`-f docker-compose.vpn.yml`):
it changes how `web` and `worker` reach the network, which a profile
can't do. Every script below detects it by itself.

Both bundled databases answer to the host name `db` inside the stack, so
the app's settings don't change when you switch. Both are tuned for about
100 honeypots out of the box — see [Database tuning](#database-tuning).

> [!TIP]
> **PostgreSQL or TimescaleDB?** PostgreSQL is the default and is fine for
> most fleets. TimescaleDB is PostgreSQL plus an extension for time-series
> data; pick it for a fleet of several hundred honeypots, lots of events
> (a honeypot under a portscan logs thousands an hour), or long
> retention. It is a drop-in: the same PostgreSQL version, the same
> backups, and you can switch either way at any time. On TimescaleDB the
> events and the monitoring history are stored in one-day chunks that are
> compressed (samples after 7 days, events after 30), and old days are
> dropped whole instead of row by row
> ([Architecture](Architecture#timescaledb)). Pages, settings and the API
> work the same on both.

### Your own PostgreSQL

Leave `postgres` and `timescaledb` out of `COMPOSE_PROFILES` and point the
app at an existing PostgreSQL (16 or newer) in `.env`:

```ini
COMPOSE_PROFILES=            # or: caddy
POSTGRES_HOST=pg.example.lan
POSTGRES_PORT=5432
POSTGRES_DB=honeypotshelf
POSTGRES_USER=honeypotshelf
POSTGRES_PASSWORD=…
# or one URL instead of the five above:
# DATABASE_URL=postgresql+asyncpg://honeypotshelf:…@pg.example.lan:5432/honeypotshelf
```

Create the user and an empty database owned by it first
(`CREATE ROLE honeypotshelf LOGIN PASSWORD '…'; CREATE DATABASE
honeypotshelf OWNER honeypotshelf;`); `migrate` creates the tables. The
database must be reachable from the containers (not `localhost` — that is
the container itself; use the host's LAN address). The `POSTGRES_*` tuning
variables don't apply: tune your server yourself with the numbers below.
`scripts/backup.sh` skips the database dump for an own database — back it
up with your usual tools.

If your server has TimescaleDB (in `shared_preload_libraries`), run
`CREATE EXTENSION timescaledb;` in the database once (as a superuser) and
start the stack again: Honeypot Shelf notices the extension and sets up
its history tables the same way as on the bundled TimescaleDB.

### Switching between PostgreSQL and TimescaleDB

The data moves by itself. Easiest:

```bash
./scripts/switch_db.sh timescaledb        # or: ./scripts/switch_db.sh postgres
```

It stops `web`/`worker`/`beat`, makes sure the old database is at the
current migration, changes `COMPOSE_PROFILES` (keeping `caddy`), stops the
old database and starts the stack. By hand works too: stop the stack,
change `postgres` ↔ `timescaledb` in `COMPOSE_PROFILES`, `docker compose
up -d` (and `docker compose stop db` / `stop timescaledb` if the old one
still runs — Compose leaves a service of a switched-off profile running).

```mermaid
flowchart LR
    M["migrate<br/>creates the empty schema"] --> I["import-from-postgres<br/>(or -timescaledb)"]
    Old[("old volume<br/>pg_data / ts_data")] -->|"started inside the importer,<br/>local socket only"| I
    I -->|"every table and sequence"| New[("new database (host db)")]
    I --> App["web · worker · beat start"]
```

When the stack starts, `migrate` creates the schema in the new database,
then the one-off service `import-from-postgres` (or
`import-from-timescaledb`) starts the old database from its volume inside
its own container (never on the network), copies every table and
sequence over and marks the old volume as moved. `web`, `worker` and
`beat` wait for it. It only copies into a new database nobody has used
yet (no accounts) or one that was moved away from earlier; when both hold
data of their own it leaves both alone and says so. Follow it with
`docker compose logs import-from-postgres`. It refuses, and the stack
doesn't start, when

- both databases are running (stop the one you are leaving),
- the old database was not shut down cleanly (its `postmaster.pid` is
  still there: stop it properly, or set `HONEYPOTSHELF_DB_IMPORT_FORCE=1`
  in `.env` for one start if you are sure it is not running),
- the two are at different migrations (start the old profile once so it
  is upgraded — `switch_db.sh` does this for you).

The old volume (`honeypotshelf_pg_data` or `honeypotshelf_ts_data`) is
kept, untouched, as a backup. Once you are happy, remove it:
`docker volume rm honeypotshelf_pg_data`. Switching back later moves the
newer data back the same way.

## Custom logo & favicon

By default, Honeypot Shelf shows its own built-in three-hexagon mark in
the nav bar, login/two-factor pages, and browser tab — an outline in the
brand's own amber, which reads fine on any background so it needs no
light/dark switching of its own. To replace it with your own:

```bash
# In .env — either works for LOGO_SOURCE and FAVICON_SOURCE independently:
LOGO_SOURCE=https://example.com/my-logo.svg   # a URL — fetched by `web` itself, not the browser
LOGO_SOURCE=/app/branding/logo.svg            # a file path readable inside the `web` container
```

A filesystem path needs the file mounted into the container first —
uncomment the `branding` volume on the `web` service in
`docker-compose.yml`, drop the file(s) into a local `./branding/`
directory, and point `LOGO_SOURCE`/`FAVICON_SOURCE` at
`/app/branding/<filename>`. Any common image format works. Restart `web`
after changing either — see `.env.example`/`app/web/branding.py` for how
a URL vs. a local path is told apart.

A URL is fetched by `web` itself and re-served from its own origin
(`/branding/logo`/`/branding/favicon`), cached in memory for that
process's lifetime — never linked to directly. Only an image response
(`image/*`, or no type with an image file extension) of at most 5 MB is
accepted; anything else — an HTML error page, a login portal — is
ignored and the built-in logo stays, so nothing but an image is ever
served from this app's origin. This app's CSP only
allows `img-src 'self' data:;` ("no CDN" is a deliberate stance, see
[Architecture](Architecture)), so a browser would otherwise just refuse
to load a third-party image URL.

## Updating

```bash
./scripts/upgrade.sh
```

Pulls the latest code, syncs any new `.env.example` variables into your
`.env` (`scripts/env_sync.py`), rebuilds, and re-applies migrations.
It runs what `COMPOSE_PROFILES` selects (and stops a bundled database that
is no longer selected), and auto-detects the VPN sidecar (by its Compose
service label) to include `docker-compose.vpn.yml` — nothing to pass by
hand.
Afterwards it removes the images the stack no longer uses — the previous
Honeypot Shelf build and any image a version bump replaced (only this
stack's own, never another project's); `--no-cleanup` keeps them.

> [!IMPORTANT]
> **Updating to 0.86.0 or later by hand** (`git pull`, not `upgrade.sh`,
> the setup wizard or Settings → Update, which do this for you): add
> `COMPOSE_PROFILES=postgres` to `.env` first — `postgres,caddy` if you ran
> the bundled Caddy (`-f docker-compose.caddy.yml`), nothing if you use
> your own database. Without it `migrate` stops with *No database: the
> host 'db' does not exist*. Your data is untouched either way.
> `docker-compose.caddy.yml` still works for old commands but is no longer
> needed.

Images are pinned to exact versions (`postgres:18.7`,
`timescale/timescaledb:2.32.3-pg18`, `redis:8.12.2`, `caddy:2.11.9`), so
an update never bumps them silently.

> [!NOTE]
> **PostgreSQL stays on 18 for now.** PostgreSQL 19 is out, but a new
> major can't open the old major's data directory (it needs `pg_upgrade`
> or a dump and restore), and TimescaleDB has no PostgreSQL 19 image yet.
> A major version is adopted on purpose, with an upgrade path, once both
> bundled databases can move together; Dependabot only proposes 18.x
> patch releases until then.

### From the web UI or the REST API

A superadmin can do the same from **Settings → Update**:
the tab shows the running version, the version on offer and its new
commits, a **Check now** and an **Update to …** button, and the outcome
and output of the last update, live (Honeypot Shelf restarts in the
middle; the page picks up again once it is back).

The app container still has no Docker socket and no access to the
checkout. A small helper on the host does the work instead — install it
once, as root, in the checkout:

```bash
sudo ./scripts/install_update_watcher.sh            # install / reinstall
sudo ./scripts/install_update_watcher.sh --uninstall
```

It sets up a systemd path unit (`honeypotshelf-update.path`) that watches
`self-update/request/`, a directory the `web` container may write into:
the buttons only drop an empty `check` or `upgrade` file there (the name
decides, the content is never read). The unit then runs
`scripts/self_update.py` as the checkout's owner — `git fetch` for a
check, `./scripts/upgrade.sh` for an update — and writes the result into
`self-update/status/`, which the container can only read. A daily timer
(`honeypotshelf-update-check.timer`) checks on its own. The checkout's
owner needs Docker access, exactly as for running `upgrade.sh` by hand;
logs are in `journalctl -u honeypotshelf-update.service`. Without the
helper the tab says how to install it and how to update by hand.

REST API (superadmin token): `GET /api/v1/settings/update`,
`POST /api/v1/settings/update/check`, `POST /api/v1/settings/update/upgrade`.
Both requests are in the audit log (`settings.app_update.check`,
`settings.app_update.upgrade`).

## Stopping and starting

```bash
./scripts/stop.sh
./scripts/start.sh
```

`stop.sh` stops every container (`docker compose stop` — nothing removed,
your data stays exactly as it was, every profile's services included);
`start.sh` starts what `COMPOSE_PROFILES` names again. Both auto-detect
the VPN sidecar (by its Compose service label), so it's the same one
command whichever way this deployment runs. `start.sh` refuses to run (pointing at `scripts/
setup.py` instead) if it finds no existing containers — it only starts a
stack already set up once, it doesn't create one.

For a one-off restart of a single service (e.g. after editing
`Caddyfile`), plain `docker compose restart <service>` still works —
these two scripts are for stopping/starting *everything* together.

## Backups

```bash
./scripts/backup.sh
```

Writes one timestamped directory under `./backups/` (override with
`BACKUP_DIR` in `.env`) holding everything needed to rebuild this instance
from nothing on a fresh host:

- `db.sql.gz` — a `pg_dump` of the whole database (the bundled PostgreSQL
  or TimescaleDB; `db-kind` says which), taken live via Postgres's own
  MVCC snapshot (the stack does **not** need to be stopped). Skipped with
  your own database: back that up with its own tools.
- `env.backup` — a copy of `.env`. In particular `ENCRYPTION_KEY`: every
  encrypted secret in the database (honeypot passwords/private keys,
  LDAP/OIDC client secrets, NetBird/WireGuard config, TOTP secrets — see
  [Architecture](Architecture#secrets-at-rest)) is encrypted with it,
  so a database restored under a *different* key turns those permanently
  unreadable — no recovery after the fact, not even by hand. (Unlike
  debcontrol, Honeypot Shelf keeps no separate SSH identity volume to back
  up — every honeypot's credential already lives in the DB, covered by
  `db.sql.gz`.)

Old backup directories are pruned automatically — anything older than
`BACKUP_RETENTION_DAYS` (default 14, override in `.env`) is deleted at the
end of every run, safe to leave running unattended forever.

**The backup directory holds secrets in the clear** (`env.backup`, and
every value the DB dump can decrypt combined with it) — created `chmod
600`-ish but that only protects against other local accounts on the same
host. Copy it somewhere access-controlled and off this host (object
storage, another server's backup job pulling over `rsync`/`scp`, ...)
rather than trusting a local disk alone; losing the host and `./backups/`
together is the same as never having backed up at all.

### From the web UI or the REST API

**Settings → Backup & restore** (superadmin) downloads one file
(`honeypotshelf-backup-<time>.hsbak`) with everything the database holds —
honeypots and their credentials, companies, accounts and memberships,
scheduled tasks, notification rules, settings, the SSH identity key,
OpenCanary events, the audit log and all history. It is encrypted with a
passphrase you choose (min. 12 characters; scrypt + AES-256-GCM in
authenticated chunks — a wrong passphrase or a damaged/truncated file is
refused). It also carries `ENCRYPTION_KEY`, so it restores onto a fresh
instance with *another* key too: every stored secret is re-encrypted under
the target's key. `.env` is not included (the target keeps its own) — for
that, use `scripts/backup.sh` above. For scheduled off-site copies, a
superadmin API token can `POST /api/v1/backup` with
`{"passphrase": "…"}` and save the response body.

**Automatic backups** (same tab, superadmin): switch them on, choose
"every N hours" (1–744), how many to keep (1–365) and a passphrase. The
worker then writes the same `.hsbak` file to `backups/` on the `app_data`
volume (`/app/data`, `DATA_DIR`) and removes all but the newest N.

- The passphrase is stored encrypted in the database so backups can run
  unattended. It is never shown again; a restore asks for it.
- The tab lists the stored files with download and delete, shows when the
  last run was and why it failed, and has **Back up now**.
- A failed run is recorded on the tab and in the audit log
  (`backup.auto.run`). There is no notification for it: rules here only
  cover honeypot alerts and availability.
- The `app_data` volume is mounted into `web` and
  `worker` by `docker-compose.yml`. With your own compose file, add the
  same mount to both, or the worker's backups are not visible to the web
  container.
- The files sit next to the application. They cover a bad change or a
  damaged database, not the loss of the host — copy them elsewhere:

```bash
# newest stored backup, through the REST API
NAME=$(curl -fsS -H "Authorization: Bearer $TOKEN" https://honeypots.example.com/api/v1/backup/auto | jq -r '.backups[0].name')
curl -fsS -H "Authorization: Bearer $TOKEN" -o "$NAME" "https://honeypots.example.com/api/v1/backup/auto/files/$NAME"
```

REST API (superadmin token): `GET`/`PUT /api/v1/backup/auto` (schedule;
the passphrase is write-only), `POST /api/v1/backup/auto/run`,
`GET`/`DELETE /api/v1/backup/auto/files/{name}`.

**Restore** (web only): upload the file, enter its passphrase and type
`RESTORE`. Every table is emptied and refilled in one transaction —
nothing changes if anything fails — then everyone is signed out and signs
in with an account from the backup. The backup must come from the same
version (database revision); restore onto that version, then upgrade.
Behind a reverse proxy, raise its upload limit first (nginx:
`client_max_body_size`). Both actions are audit-logged.

### Automating it with cron

Run it daily at, say, 03:15 server time — as the same user that normally
runs `docker compose` here (needs Docker socket access), with output
mailed/logged rather than silently discarded so a failure doesn't go
unnoticed:

```bash
crontab -e
```

```cron
15 3 * * * cd /path/to/honeypotshelf && ./scripts/backup.sh >> /var/log/honeypotshelf-backup.log 2>&1
```

Adjust `/path/to/honeypotshelf` to the actual checkout path (`pwd` from
inside it), and make sure `/var/log/` (or wherever you point the log) is
writable by that user — `touch /var/log/honeypotshelf-backup.log && chown
that-user /var/log/honeypotshelf-backup.log` if it isn't yet. Check the log
after the first scheduled run to confirm it actually succeeded, and
periodically after that — a cron job that silently stopped working is
worse than no backup job, since it looks like there's one until the day
you need it.

If you'd rather ship backups straight off the host instead of relying on
someone to sync `./backups/` separately, append a second line to the same
cron entry (or a follow-up cron job a few minutes later) that
`rsync`/`scp`/`aws s3 sync`s the freshly-created directory (or the whole
`BACKUP_DIR`) to wherever your off-host storage is.

### Restoring

```bash
./scripts/restore.sh backups/20260909T031500Z
```

**Destructive** — replaces the current database and `.env` outright (the
current `.env` is saved as `.env.pre-restore` first, never silently
discarded). Requires typing `restore` to confirm (`--yes` skips that, for
a scripted DR runbook). Stops `web`/`worker`/`beat`, drops and recreates
the database from `db.sql.gz`, replaces `.env`, then starts the stack back
up. Restore onto a checkout already on the version the backup was taken
from — run `upgrade.sh` afterward if you need to move it forward. A
TimescaleDB backup restores into TimescaleDB only (switch the profile
first); a PostgreSQL backup restores into either. The restored `.env`
keeps the current `COMPOSE_PROFILES`.

## Upgrading stored secrets to AES-256-GCM

Every secret this app stores (honeypot passwords/private keys, LDAP/OIDC
client secrets, NetBird/WireGuard config, TOTP secrets) has used
AES-256-GCM for a long time now — see
[Architecture → FIPS alignment](Architecture#fips-alignment). A value
encrypted by an older version is still read transparently forever
(nothing breaks by doing nothing), but a deployment that would rather not
carry any of the older AES-128 (Fernet) ciphertext going forward can
upgrade every remaining one in a single optional pass:

```bash
docker compose exec web python scripts/reencrypt_secrets.py --dry-run  # see what would change
docker compose exec web python scripts/reencrypt_secrets.py            # actually upgrade it
```

Re-encrypts under the same `ENCRYPTION_KEY` — this is a format upgrade,
not a key rotation, and it's safe to run repeatedly (idempotent).

## "No database" or "Two databases" from `migrate`

- *No database: the host 'db' does not exist* — `COMPOSE_PROFILES` in
  `.env` has neither `postgres` nor `timescaledb`, and no own database is
  configured. Usually an update by hand past 0.86.0: see the note under
  [Updating](#updating).
- *Two databases answer to 'db'* — both bundled databases run. Keep one
  profile, `docker compose stop db` (or `stop timescaledb`) and start
  again.

## Locked out?

`scripts/reset_account.py` (console-only, same idea as debcontrol's) resets
a password and/or disables TOTP for an account already locked out of the
web UI:

```bash
docker compose exec web python scripts/reset_account.py --username admin
```

Non-interactively, set `HONEYPOTSHELF_RESET_PASSWORD` in the environment
instead of being prompted (same reasoning as `create_admin.py`'s
`HONEYPOTSHELF_ADMIN_PASSWORD` — it never shows up in a process listing the
way a `--password` flag would).

See [Development.md](Development) for running the test suite,
linting/type-checking, and adding a migration.
