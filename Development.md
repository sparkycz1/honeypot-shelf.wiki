# 🛠️ Development

*Ruff, mypy, pytest, one alembic head — the gate that keeps main green, and CI runs the exact same one.*

## Setup

```bash
uv sync                # installs into .venv, including dev dependencies
```

No bare-metal run path (see [Installation](Installation)) — but tests run
against in-memory SQLite, not real Postgres, so `uv sync` alone is enough
for lint/type-check/tests.

## Commands

```bash
uv run pytest                        # full suite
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
dependencies on top of that. Nothing here needs a real Postgres/Redis —
see `tests/conftest.py`.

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
(coverage-guided, Linux only) for a minute on each PR and 20 minutes
weekly; `tests/test_fuzz_targets.py` runs the same targets over a seed
corpus in the normal suite on every OS. Locally on Linux:
`uv sync --group fuzz`, then
`uv run python -m fuzz.run <target> -max_total_time=60`. A new parser of
untrusted input gets a target (and a matrix entry — the test checks the two
match); an input a crash was fixed for goes into the test's `_SEEDS`.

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
4. Add the equivalent i18n keys to **every** `app/i18n/locales/*.json`
   file if the page has user-facing strings going through `t()`.

## Adding a new i18n string

Wrap it in `{{ t(request, "area.key") }}` in the template, then add
`"area.key"` to `app/i18n/locales/en.json` **and** `cs.json` (a missing key
in one locale falls back to English, but a key added to only one file is
an oversight, not a feature — see `app/i18n/__init__.py`'s docstring).

## Running it locally against real infrastructure

```bash
docker compose up -d --build
```

is the only supported way — see [Installation](Installation). No
`uvicorn app.main:app --reload` path yet (the app needs real Postgres/
Redis, and there's no hot-reload compose override); add one
(`docker-compose.override.yml` mounting `./app`, running `uvicorn
--reload`) if that workflow turns out to matter.
