# 🛠️ Development

*Ruff, mypy, pytest, one alembic head — the gate that keeps main green, and CI runs the exact same one.*

## Setup

```bash
uv sync                # installs into .venv, including dev dependencies
```

Needs **uv 0.14 or newer** (`required-version` in `pyproject.toml`): the
project pins Python 3.15.3 in `.python-version` (the same version the
Docker image runs), which older uv releases can't download.

No bare-metal run path (see [Installation](Installation)) — but tests run
against in-memory SQLite, not real Postgres, so `uv sync` alone is enough
for lint/type-check/tests.

## Commands

```bash
uv run pytest -n auto                # full suite, on every CPU core
uv run pytest tests/test_x.py -k y   # one test
uv run ruff check .                   # lint
uv run ruff format .                  # format
uv run mypy app alembic tests        # type check (strict for app/, alembic/)
```

**CI runs this same gate** on every push/PR
(`.github/workflows/ci.yml`) — ruff, mypy, the full test suite, and the
single-alembic-head check, plus a separate `pip-audit` pass over exactly
what `uv.lock` would install. [Dependabot](https://github.com/sparkycz1/honeypot-shelf/blob/main/.github/dependabot.yml)
watches for newer fixed versions of Python, Docker, and GitHub Actions
dependencies on top of that: it waits 7 days after a release before
proposing it (security updates come at once) and bundles a week's minor and
patch bumps into one PR per ecosystem. The Python base image only gets
patch bumps: a new Python minor (never an alpha, beta or rc) is adopted on
purpose in a dependency round. A new push to a PR cancels the
checks still running for the previous one. Nothing here needs a real Postgres/Redis —
see `tests/conftest.py`.

> [!TIP]
> **Why the suite is fast.** The schema is built once per test process and
> copied into each test's own in-memory database (no `create_all` per
> test), all tests in a process share one SQLAlchemy engine so compiled
> queries stay cached (its tables are emptied after every test), and
> `pytest -n auto` (pytest-xdist) spreads the tests over every core. About
> 1000 tests take under 20 seconds on four cores, instead of 85.

**CodeQL** (`codeql.yml`) scans Python, the app's JavaScript and the
workflows; `.github/codeql/codeql-config.yml` leaves out vendored bundles,
generated migrations and the Jinja templates (misread as JS), plus
`py/unused-import`, which ruff already enforces. Models never import each
other at the top of a module: type-checking-only imports sit in an
`if TYPE_CHECKING:` block at the *bottom*, and an enum a model needs at
class-definition time lives in its own model-free module
(`app/db/models/access_level.py`, `notification_channel.py`), so CodeQL's
"Module-level cyclic import" stays clean.

## Fuzzing

`fuzz/targets.py` holds one target per parser of input the app doesn't
control — honeypot command output (`app.ssh.*`), the OpenCanary event log
(`canary_log`, `canary_event`), `opencanary.conf`, pasted SSH keys, the
redirect guard, the event-list time filter and tags. Each checks a
contract: parsers never raise, an OpenCanary line always becomes an event
the database accepts (bounded strings, a real port or none), guards
reject only with their documented error, and what the redirect guard lets
through is a same-site path.
[`fuzz.yml`](https://github.com/sparkycz1/honeypot-shelf/blob/main/.github/workflows/fuzz.yml)
runs every target with [Atheris](https://github.com/google/atheris)
(coverage-guided, Linux only): on each PR and push to main a single
`quick` job fuzzes every target for 30 seconds, as many at once as the
runner has cores; weekly, the `long` job gives each target its own runner
for 20 minutes; `tests/test_fuzz_targets.py` runs the same targets over a seed
corpus in the normal suite on every OS. Locally on Linux:
`uv sync --group fuzz`, then
`uv run python -m fuzz.run <target> -max_total_time=60`. A new parser of
untrusted input gets a target (and an entry in the `long` job's matrix —
the test checks the two match; `quick` reads the list from
`fuzz/targets.py` itself); an input a crash was fixed for goes into the test's `_SEEDS`.

## Browser smoke test

`e2e/` opens the app in Chromium (Playwright) and fails on anything the
browser console calls an error — a CSP violation, an uncaught script
error, a static file that does not load — which the Python suite cannot
see. It also tries a few interactions that need the page's scripts (the
`/` search shortcut, a chart tooltip, drag-to-zoom).

- Runs in CI as the `browser` job; it is not part of a plain `pytest`. CI
  installs only Chromium's headless shell, without `--with-deps`: the
  runner image already has the libraries it needs.
- Locally: `uv sync --group e2e`, `uv run playwright install chromium`,
  `uv run pytest e2e`.
- `e2e/serve.py` is the app on in-memory SQLite with a small fixed data
  set (no Postgres/Redis/Celery; tasks a page waits for return a canned
  result). `python -m e2e.serve` also works on its own for looking at a
  change by hand; it prints a `SESSION_TOKEN` for the `session` cookie.
- Every page is also opened at nine screen sizes, from a phone to 4K, and
  fails when something sticks out of the page.
- A new page: add its path to `PAGES` in `e2e/test_pages.py`, and one that
  lists many honeypots to `BUDGETS` in `tests/test_page_budgets.py`.

## Screenshots

The images in the README and this wiki come from the real app:
`e2e/screenshots.py` starts the same in-memory app as `e2e/serve.py`, adds
a made-up fleet (three companies, a handful of honeypots, a day of
attacks from documentation-range addresses, schedules and a maintenance
window), and saves one PNG per page into `docs/screenshots/`.

```bash
uv sync --group e2e
uv run playwright install chromium
uv run python -m e2e.screenshots
```

`CHROMIUM_PATH=/path/to/chrome` uses a browser already on the machine.
Retake them when a page visibly changes, and commit the PNGs with the
change; a new page worth showing goes into `PAGES` in that script
(`LIGHT_PAGES` and `PHONE_PAGES` for the light theme and a phone).

## Adding a web skin

1. Write the page as `app/opencanary_skins/<name>Login.html`: ASCII, one
   `<style>` block and no `style=`, nothing loaded from elsewhere, no
   maker's name. A `post` form with `username` and `password`, and the
   text for a failed sign-in between `<!--STARTERR-->` and
   `<!--ENDERR-->`.
2. Add a `_page(...)` line to `app/ssh/opencanary_skins.py` with the error
   pages it goes with (`nginx`, `apache`, `iis`, `device`) and its Server
   header.
3. Name it: `canary_skins.name.<key>` and `canary_skins.about.<key>` in
   every locale.
4. Take its picture: `uv run python -m e2e.skin_previews`.
   `tests/test_opencanary_skins.py` checks all of this.

A banner skin is one entry in the same file and needs no picture. A new
template is one `_template(...)` in `app/services/opencanary_templates.py`
plus `canary_templates.name.*` and `.about.*`.

## Files shared with debcontrol

The two apps are meant to look and work the same. The files listed in
`shared-ui.json` (chart code, script and template, the range picker, the
acknowledgement panel, tab navigation, search route and API, the
time-window helper, a few small scripts) are word-for-word identical to
debcontrol's, each with a SHA-256.

- `tests/test_shared_ui.py` fails when a listed file changes here only;
  the weekly **Shared files** workflow compares the two repositories.
- Change a shared file in debcontrol first, then there:
  `python scripts/sync_shared_ui.py --update` and
  `python scripts/sync_shared_ui.py --to <this checkout>`; open a PR in
  both repositories.
- Nothing app-specific goes into a shared file. Translation keys under
  `monitoring.*`, `ack.*` and `search.*` exist in both apps for that.

## Route modules

`/honeypots` is split by area, like debcontrol's `/machines`:
`honeypots.py` only includes `honeypots_list`, `honeypots_detail`,
`honeypots_updates`, `honeypots_monitoring`, `honeypots_activity`,
`honeypots_logs` and `honeypots_config` (each with its own router from
`honeypots_common.honeypots_router()`), in an order that puts fixed paths
(`/new`, `/bulk/...`) before `/{id}/...`.

## Adding a migration

```bash
uv run alembic revision --autogenerate -m "Add honeypot.notes"
```

**Always read the generated file** — autogenerate misses things (a renamed
column looks like a drop + an add; a server-side default on an existing
table needs a data migration if the column isn't nullable). Then:

```bash
uv run alembic upgrade head
uv run alembic heads     # must show exactly one head before committing
```

Every new/changed model must also be imported in
[`app/db/models/__init__.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/db/models/__init__.py) and
[`alembic/env.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/alembic/env.py) — a model not imported there is
invisible to `--autogenerate`.

Migrations run unchanged on the bundled PostgreSQL, the bundled
TimescaleDB and an operator's own PostgreSQL (16 or newer), so stick to
plain PostgreSQL in them. Moving data between the two bundled databases
(`scripts/db_import.sh`) copies every table column by column by name, so
a new table or column needs nothing extra there. A new history table that
should become a hypertable needs its time column in the primary key and
an entry in `HYPERTABLES` in
[`app/db/timescale.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/db/timescale.py);
check TimescaleDB-specific code against the real image
(`timescale/timescaledb:2.32.3-pg18`, then `alembic upgrade head` and
`python -m app.db.timescale`), since the test suite runs on SQLite.

**Append-only time-series tables** (events, samples, logs) take
`default=uuid.uuid7` for their `id` (time-ordered keys keep the
primary-key index compact); every other table keeps `uuid.uuid4`. A
retention purge goes through `jobs._delete_in_batches` (oldest first,
5,000 rows per transaction), never one big `DELETE`.

## Adding a company-scoped route

1. Depend on `app.auth.dependencies.get_current_user` (read) or
   `require_write` (mutating).
2. Resolve the `company_id` in question and call
   `app.auth.scope.ensure_company_access(user, company_id, write=...)` —
   or, for a list view, filter by `app.auth.scope.visible_company_ids(user)`
   (a set of ids; `None` for a superadmin means "no filter").
3. If it's a mutation, wrap it with CSRF (`Depends(verify_csrf)` on the
   route, or the router-level `dependencies=[...]` if every route on it
   mutates) and call `app.audit.log_event(...)` after the commit.
4. Load honeypots for a list with `without_details()` or `names_only()`
   ([why](Architecture#-many-honeypots)), and name a honeypot's companies
   only through `app.auth.scope.companies_shown(user, honeypot)`.
5. Put `{honeypot_id}` or `{company_id}` in the address where it applies:
   `tests/test_foreign_company_routes.py` then tries the route as an
   account of another company by itself, and expects a 404.
6. Add the equivalent i18n keys to **every** `app/i18n/locales/*.json`
   file if the page has user-facing strings going through `t()`.

## Working with htmx 4

Most examples online are for htmx 2. What differs here:

| In htmx 2 | In htmx 4 |
|---|---|
| `htmx:afterSwap`, on the swapped element | `htmx:after:settle`, on the swapped element |
| `htmx:beforeSwap` | `htmx:before:swap`, on the element that made the request; targets are in `detail.tasks` |
| attributes are inherited | only with `:inherited`, e.g. `hx-target:inherited` |
| a new request replaces the running one | it waits; `hx-sync="replace"` for search boxes |

The settings are in `base.html`. Expressions in attributes (`hx-on:`, `js:`, a
filter in `hx-trigger`) are switched off, and the browser refuses HTML
strings from scripts
([Trusted Types](Architecture#-security-model)).

A script that fetches something by itself sends `X-Background-Refresh: 1`,
so it doesn't keep an unused page signed in. htmx requests triggered by a
timer, a page load or a live update get it automatically.

## Error texts

Validation and background jobs write their errors in English, because the
API and the audit log use them too. A page translates them when it shows
them: `{{ message_text(request, error) }}`. A new one needs a `message.*`
key in every locale file; `tests/test_messages.py` checks it.

## Adding a new i18n string

Wrap it in `{{ t(request, "area.key") }}` in the template, then add
`"area.key"` to `app/i18n/locales/en.json` **and** `cs.json` (a missing key
in one locale falls back to English, but a key added to only one file is
an oversight, not a feature — see `app/i18n/__init__.py`'s docstring).

**A string with a count** takes `count=` —
`t(request, "dashboard.companies_count", count=n)` — and may have
`key.one` and (in Czech) `key.few` variants next to the plain key, which
is the form for 0 and for five or more: "1 firma", "3 firmy", "5 firem".
Never write "honeypot(s)" or "událost(í)".

**Country names** come from the GeoIP database in English. A locale file
may translate them in its `countries` section (by two-letter code);
templates call `country_name(request, code, name)`. The API and the audit
log keep English.

**Czech texts** use formal address (vykání), Czech names for every page
and tab (Přehled, Nastavení, Inicializace, …), and "událost" for an
OpenCanary event — not "event" or "alert"; "upozornění" is a
notification. `tests/test_czech_texts.py` trips on the common slips.

## Running it locally against real infrastructure

```bash
docker compose up -d --build
```

is the only supported way — see [Installation](Installation). No
`uvicorn app.main:app --reload` path yet (the app needs real Postgres/
Redis, and there's no hot-reload compose override); add one
(`docker-compose.override.yml` mounting `./app`, running `uvicorn
--reload`) if that workflow turns out to matter.
