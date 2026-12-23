# ⚙️ Configuration

Honeypot Shelf is configured in two places, on purpose:

| Where | What goes there | When it takes effect |
|---|---|---|
| 📄 **`.env`** next to `docker-compose.yml` | What the containers need to start: secrets, database, ports, proxy trust, time zone | after `docker compose up -d` |
| 🖥️ **Settings** in the web UI (superadmin) | Everything you tune while it runs: check intervals, retention, sign-in policy, LDAP/OIDC, SMTP, syslog, GeoIP, VPN, backups | at once (check *intervals* at the next worker restart) |

`python3 scripts/setup.py` writes a complete `.env` for you and
`scripts/generate_secrets.py` prints fresh secrets — see
[Installation](Installation). The annotated template is
[`.env.example`](https://github.com/sparkycz1/honeypot-shelf/blob/main/.env.example).

> [!CAUTION]
> `.env` holds the keys to everything — never commit it, and **keep a
> copy of `ENCRYPTION_KEY`** somewhere safe: without it the SSH
> credentials, LDAP/OIDC secrets and other secrets stored in the database
> can't be decrypted. (Backups made in Settings use their own passphrase.)

## 📄 `.env` reference

### 🔐 Secrets — required

| Variable | What it is |
|---|---|
| `SECRET_KEY` | Signs sessions and CSRF tokens. A long random string. |
| `ENCRYPTION_KEY` | Encrypts every secret in the database (AES-256-GCM). 32 random bytes, url-safe base64. |
| `POSTGRES_PASSWORD` | Database password. |
| `REDIS_PASSWORD` | Redis password. |
| `INFORM_TOKEN` | Shared bearer token a new honeypot uses to [announce itself](REST-API#-self-registration-post-apiinform). Treat it like a password. |

### 🌐 Web and reverse proxy

| Variable | Default | What it does |
|---|---|---|
| `APP_PORT` | `8080` | Host port the web app is published on |
| `APP_BIND_ADDRESS` | `0.0.0.0` | Host interface for that port; `127.0.0.1` keeps it local to a proxy on the same host |
| `TRUSTED_PROXY_IPS` | `*` | Proxies whose `X-Forwarded-Proto` is believed (needed for passkeys and OIDC behind TLS) |
| `TRUST_FORWARDED_FOR` | `false` | Also believe `X-Forwarded-For` for the client IP — only after narrowing `TRUSTED_PROXY_IPS` to your proxy |
| `APP_ENV` | `development` | Set `production` behind TLS: cookies become `Secure` with a `__Host-` name and HSTS is sent |
| `DOMAIN`, `ACME_EMAIL` | — | Only for the bundled [Caddy](Reverse-Proxy-Caddy): your public name and the Let's Encrypt contact |

### 💽 Database and Redis

| Variable | Default | What it does |
|---|---|---|
| `COMPOSE_PROFILES` | `postgres` | What runs besides the app and Redis: `postgres` or `timescaledb` (the bundled database; neither = your own) and `caddy`, comma-separated — see [Compose profiles](Installation#-what-runs-compose-profiles) |
| `POSTGRES_USER` / `POSTGRES_DB` | `honeypotshelf` | Database user and name |
| `POSTGRES_HOST` / `POSTGRES_PORT` | `db` / `5432` | Where PostgreSQL is (the bundled database by default) |
| `DATABASE_URL` | built from the above | Set it instead for anything they can't express, e.g. a managed database |
| `DB_POOL_SIZE` / `DB_MAX_OVERFLOW` | `10` / `20` | The web process's connection pool |
| `POSTGRES_SHARED_BUFFERS`, `POSTGRES_EFFECTIVE_CACHE_SIZE`, `POSTGRES_WORK_MEM`, `POSTGRES_MAINTENANCE_WORK_MEM` | `256MB`, `768MB`, `8MB`, `128MB` | Memory of the bundled PostgreSQL or TimescaleDB, sized for ~100 honeypots — see [Database tuning](Installation#database-tuning) |
| `POSTGRES_MAX_CONNECTIONS` | `100` | Connections the bundled database accepts |
| `TIMESCALEDB_MAX_BACKGROUND_WORKERS` / `TIMESCALEDB_MAX_WORKER_PROCESSES` | `4` / `16` | Bundled TimescaleDB only: its compression/retention workers |
| `HONEYPOTSHELF_DB_IMPORT_FORCE` | — | `1` for one start: move the data although the old database was not shut down cleanly ([switching](Installation#switching-between-postgresql-and-timescaledb)) |
| `POSTGRES_AUTOVACUUM_VACUUM_SCALE_FACTOR` / `…_ANALYZE_SCALE_FACTOR` | `0.05` / `0.02` | How eagerly the busy event tables are vacuumed and analyzed |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_DB` | `redis` / `6379` / `0` | Where Redis is |
| `REDIS_URL` | built from the above | Set it instead for anything they can't express |

### 🍯 Honeypots and events

| Variable | Default | What it does |
|---|---|---|
| `HONEYPOT_OFFLINE_AFTER_SECONDS` | `600` | After this long without word from OpenCanary, a honeypot shows as *OpenCanary silent* |
| `EVENT_RETENTION_DAYS` | `90` | How long events are kept — unless Settings → Checks & retention sets a value, which wins |
| `LOG_FILE_ALLOWED_PATHS` | `/var/log,/var/lib/docker/containers,/mnt/tmpfs` | Paths the Logs tab may read on a honeypot (comma-separated prefixes) |

### 🎨 Look, language and time

| Variable | Default | What it does |
|---|---|---|
| `TZ` | `UTC` | Time zone for every container and every time shown in the UI (data is always stored in UTC) |
| `DEFAULT_LANGUAGE` | `en` | UI language for an account that hasn't chosen one (`en`, `cs`) |
| `LOGO_SOURCE` / `FAVICON_SOURCE` | built-in bee | Your own logo and favicon: a URL or a path inside the container — see [Custom logo](Installation#custom-logo--favicon) |
| `LOG_LEVEL` | `INFO` | Application log level |

### 🔌 VPN sidecar (only with `docker-compose.vpn.yml`)

| Variable | Default | What it does |
|---|---|---|
| `NETBIRD_VERSION` | pinned, e.g. `0.85.2` | NetBird client built into the image — **always required**, bump deliberately |
| `NETBIRD_DAEMON_ADDR` | `unix:///var/run/netbird/sock` | NetBird daemon socket |
| `NETBIRD_LOG_PATH` | `/var/log/netbird/client.log` | NetBird log shown in Settings → VPN |
| `NETBIRD_COMMAND_TIMEOUT_SECONDS` | `30` | Timeout for `netbird` commands |
| `VPN_CONTROL_ADDR` | `/var/run/vpn/control.sock` | The sidecar's control socket |
| `VPN_COMMAND_TIMEOUT_SECONDS` | `30` | Timeout for sidecar commands |
| `WIREGUARD_LOG_PATH` | `/var/log/vpn/control.log` | WireGuard log shown in Settings → VPN |

The setup key, management URL or WireGuard config themselves are entered
in **Settings → VPN**, not here — see
[VPN connectivity](Honeypot-Management#-vpn-connectivity-netbird-or-wireguard).

### 🧱 Build and paths

| Variable | Default | What it does |
|---|---|---|
| `GIT_COMMIT` | `unknown` | Commit stamped into the image (shown in Settings); `scripts/upgrade.sh` sets it |
| `CACHE_BUST` | `unknown` | Change it to make the build re-fetch the NetBird and WireGuard packages |
| `DATA_DIR` | `/app/data` in the image | Shared data volume; automatic backups live in `backups/` |

## 💻 Settings in the web UI

Administration → **Settings**, superadmin only. Every change is audited.

| Tab | What you set there |
|---|---|
| **General** | The app's own SSH identity: rotate it, push it to every honeypot |
| **Checks & retention** | How often honeypots are pinged, polled for events, sampled and refreshed, timeouts and concurrency — and how long events, audit entries, trends, update runs, monitoring samples and notification history are kept |
| **Security** | Sign-in policy (session lifetime, inactivity, required second factor, confirming before sensitive actions, lockout, network allowlist), verifying the audit log's hash chain, opt-in terminal session recording |
| **Integrations** | Syslog for the audit log, LDAP, OIDC single sign-on, SMTP for email notifications, the MAC-address manufacturer list |
| **GeoIP** | Download address(es) of a MaxMind-format database for the [Map](Honeypot-Management#-geoip-and-the-map-page), and optionally one of network providers |
| **VPN** | NetBird or WireGuard for reaching honeypots behind NAT |
| **Backup & restore** | Automatic encrypted backups, a backup on demand, restore |
| **Update** | Installed and newest version, one-click upgrade — see [Updating](Installation#updating) |

Per-company settings — each company's own syslog target for its
honeypots' alerts — live on that company's page; see
[Three syslog targets](Honeypot-Management#-three-syslog-targets-deliberately-never-mixed).
