# 🔐 Authentication & RBAC

*Every login is checked twice: once to prove who you are, once to decide what you're allowed to touch.*

Login/session/TOTP/WebAuthn/LDAP/OIDC/rate-limiting/API-token machinery
is **copied from debcontrol nearly unchanged** — see that project's own
wiki for the exhaustive version (session rows vs. signed cookies,
brute-force lockout, TOTP recovery codes, the WebAuthn ceremony, OIDC's
own session, the bootstrap script). What's genuinely different here is
the authorization model on top of it.

## No accounts are ever auto-created

Every `User` row is created inside this app first
(`scripts/create_admin.py` for the first superadmin, the Users page
after that) — never by LDAP or OIDC. `auth_provider` only decides *how*
an existing account proves who it is.

## RBAC: company memberships + access level, not roles

Still no custom roles — but not single-company either. Every user is
either:

- **A superadmin** (`User.is_superadmin = True`) — no memberships at
  all. Sees and manages every company.
- **A company user** — zero or more `CompanyMembership` rows, each
  naming one `Company` and one `AccessLevel` (`READ` or `READ_WRITE`),
  independent per company. The same person can be `READ_WRITE` at one
  company and `READ`-only at another. Zero memberships means logged in
  but scoped to nothing.

Enforced at two independent layers:

- **`require_write`** — is this user allowed to write *at all*
  (superadmin, or `READ_WRITE` on **at least one** company)? The generic
  nav-level gate for pages not scoped to one company (Initialize,
  Scheduling's landing page).
- **`ensure_company_access(user, company_id, write=...)`** /
  **`visible_company_ids(user)`** — *which* company/companies' data may
  they touch (a set, not a single id — `None` for a superadmin means "no
  filter")? **Out-of-scope reads 404, never 403** — a 403 would itself
  confirm the company/honeypot exists, which an outsider shouldn't
  learn for free.

No per-honeypot grant, no custom-role editor — see `app/db/models/
user.py`'s docstring for why this is deliberately flatter than
debcontrol's `Role`/`Permission` matrix.

**What a `READ` company user sees today**: Dashboard, the Honeypots
list, and per honeypot — Overview, Monitoring, Activity (read-only:
what OpenCanary caught, no management implied). Scheduling, `/api`, and
a honeypot's Updates/Terminal/Logs/Config/Settings tabs are all
write-tier — hidden from nav and `403` if reached directly.
`READ_WRITE` gets all of it.

## Sessions, TOTP, WebAuthn, API tokens, OIDC, rate limiting

Unchanged in mechanism from debcontrol — `UserSession` rows (not signed
cookies), self-service TOTP with recovery codes, WebAuthn/passkeys,
per-user API tokens (prefixed `hhpat_`) scoped to whatever the owning
account currently permits, the same per-IP login rate limiter. There are
no roles, so a mandatory second factor isn't set per role but
[for the whole instance](#sign-in-policy-settings--security).

- **Codes work once.** An authenticator code, or any older one, is refused
  after it was used (`User.totp_last_step`); so is a recovery code.
- **Changing your own password** signs out your other sessions, including
  those you opened as another user.
- **The sign-in form** takes as long for an unknown name as for a wrong
  password, so it doesn't reveal which accounts exist.
- A session's "last seen" and its sliding expiry are written at most once a
  minute, not on every request.

A token can be narrowed when it is created (never widened, and not changed
later — revoke and create a new one):

- **Read-only** (`ApiToken.read_only`): only `GET`/`HEAD` are accepted;
  anything else is a 403. Enforced in `get_api_token_user`, so it covers
  every API route.
- **Only these companies** (`ApiToken.company_ids`): the request is scoped
  to those companies — for a member, the overlap with the memberships; for
  a superadmin, as if the account belonged to just those companies
  (`User.sees_every_company` is what the superadmin shortcuts in
  `app.auth.scope` check). Such a token is refused by every
  superadmin-only API route (users, companies, settings, backup, audit).
  A token whose companies have all been deleted sees nothing.
- Neither kind can register a honeypot through `POST /api/inform`.

### A password set by an administrator must be replaced

A local account created by a superadmin, or one whose password a
superadmin reset, carries `User.must_change_password`. It can sign in
with that password and then do exactly one thing: choose its own on
`/account/password`. `app.auth.middleware` sends every other page there
(a JSON request gets 403), and the terminal and live-update WebSockets
refuse the session (`app.auth.sessions.must_change_password_first`). The
new password has to differ from the old one. Not enforced while a
superadmin is impersonating the account; API tokens are unaffected.

### Sign-in policy (Settings → Security)

Superadmins set, on Settings → Security:

- **Sign out after inactivity** (on, 720 minutes by default; can be
  switched off) and **maximum session length** (default 720 hours) — the
  sliding idle window and the absolute cap every `UserSession` gets. See
  [what counts as activity](#what-counts-as-activity).
- **Require a second factor** — from nobody (default), superadmins,
  superadmins and everyone with write access, or everyone. See
  [below](#required-second-factor).
- **Ask for the password or passkey again before sensitive actions** (off
  by default) and after how many minutes. See
  [below](#confirming-before-sensitive-actions).
- **Failed attempts before lockout** (default 5) and **lockout duration**
  (default 15 minutes) — wrong passwords or second-factor codes in a row
  on one account. The per-IP rate limit (30 sign-in attempts per 5
  minutes) applies independently.
- **Allow access only from these networks** — IPs/CIDRs, one per line;
  empty = from anywhere. Enforced before any session lookup on the web UI,
  the REST API and every WebSocket (terminal, Initialize, live updates);
  `/healthz`, `/api/inform` (honeypot self-registration), a company's
  [blocklist](Events-and-Attackers#-the-blocklist) and static assets
  stay reachable. A list that excludes the address saving it is refused,
  so you can't lock yourself out. The client address is the one
  `ProxyHeadersMiddleware` resolves — behind a reverse proxy, set
  `TRUSTED_PROXY_IPS` (and `TRUST_FORWARDED_FOR`) first.

The policy is cached in each process for 10 s; a save applies at once in
the process that handled it. The API reads and changes it at
`/api/v1/settings/sign-in-policy`, except the allowed networks: a wrong
list would lock every API token out too.

#### What counts as activity

Loading a page, saving a form, and also typing, clicking or scrolling on
a page that loads nothing (`session-idle.js` tells the server about it).
In a terminal, anything typed **or printed** counts, so a long upgrade
isn't cut off, but an idle prompt is.

A panel refreshing itself does **not** count, so a page left open signs
out. Shortly before, the page says so and offers *Stay signed in*; the
time is shared by all open tabs. Afterwards the browser leaves for the
sign-in page, so no customer data stays on an abandoned screen.

#### Required second factor

An authenticator app or a passkey, either is enough. Whoever has neither
is sent to set one up at their next click and can't use anything else
until then. Their API tokens and open connections are refused too. The
Security tab lists the accounts that have no second factor yet; look at it
before you switch the rule on.

> [!NOTE]
> Accounts signing in through **OIDC** are exempt: Honeypot Shelf offers
> them no second factor of its own. Turn it on at the provider.

#### Confirming before sensitive actions

When the last proof of identity is older than the set number of minutes
(15 by default), these ask for the password or passkey again:

- opening a **terminal**;
- deleting a **honeypot, company or user**;
- creating or changing **accounts**, resetting a password, *Sign in as*;
- **sign-in settings**: this policy, LDAP, OIDC, your passkeys,
  authenticator app, API tokens and SSH keys;
- rotating the app's **SSH key**, and **full backups** including the
  automatic ones.

A stolen session or an unlocked computer is then not enough. A page opens
right after confirming; a form is **not** kept, so start that action
again. Switching the setting on asks you to confirm once yourself.

> [!WARNING]
> With **OIDC** the provider has to say when the person last signed in
> there (the standard `auth_time` claim, requested with `max_age=0`). One
> that doesn't can't confirm anything, and its accounts would be shut out
> of these actions.

WebAuthn's origin check and OIDC's `redirect_uri` both need
`request.url.scheme` to be correct — behind a TLS-terminating reverse
proxy, that needs `ProxyHeadersMiddleware` to have fixed it from
`X-Forwarded-Proto` first, or both fail with "Unexpected client data
origin". See [Installation](Installation) for `TRUSTED_PROXY_IPS`.

**Two OIDC setup mistakes that look like unrelated errors**, both now
surfaced with an in-app hint (Settings → Integrations → OIDC):

- **Issuer URL includes `/.well-known/openid-configuration`.**
  `app.auth.oidc._build_client` always appends that suffix itself
  (`{issuer_url}/.well-known/openid-configuration`) — pasting the
  provider's own "OpenID Endpoint Configuration"/discovery link instead
  of the plain issuer (a Keycloak realm's own URL, e.g.
  `https://idp.example.com/realms/yours`) doubles the suffix and the
  provider 404s. This used to crash `/auth/oidc/login` with an
  uncaught `httpx2.HTTPStatusError` (500) instead of the same graceful
  `oidc_error` redirect a failed callback already got — see
  `_OIDC_ERROR_MESSAGES["discovery_failed"]`.
- **The provider rejects the login with "Invalid redirect_uri" /
  "Invalid parameter: redirect_uri".** The provider's client
  registration (Keycloak: "Valid redirect URIs") must contain the
  *exact* URL `redirect_to_provider` sends — `request.url_for
  ("oidc_callback")`, i.e. `<scheme>://<host>/auth/oidc/callback` as
  seen from wherever the login was started, port included. Settings
  now prints this exact URL next to the Issuer URL field so there's no
  guessing.

**Login is two steps**: `GET /login` collects only the username (plus
an OIDC button if enabled, labeled with `AppSettings.oidc_provider_name`
if set), then `/login/password?username=...` offers a passkey *or* a
password — a passkey signs straight in, no password ever submitted,
the same GitHub/Google-style flow. The passkey button always shows on
step two regardless of whether the account has one or even exists
(enumeration-resistance — a nonexistent username and a real one with no
passkey get an identical error).

**Real client IP behind a proxy.** Audit logging and the rate limiter
both read `request.client.host` — correct only if the proxy shares this
app's network namespace. `TRUST_FORWARDED_FOR` (off by default) tells
`ProxyHeadersMiddleware` to also trust `X-Forwarded-For` — off by
default because trusting it from anyone lets an attacker spoof a new
"source" every attempt and defeat the rate limiter entirely. Only turn
it on once `TRUSTED_PROXY_IPS` is narrowed to your real proxy.

## Impersonate: a superadmin signing in as another account

`POST /users/{id}/impersonate` (Users list, "Sign in as") — for support/
debugging, a superadmin can take over another account's session without
knowing their password. Ported from an identical debcontrol feature
(`user.impersonate`, its own permission there); this app has no roles/
permissions at all, so the whole `app.web.routes.impersonation` router
is gated simply on "you must already be a superadmin," and the
guardrail against admin-on-admin impersonation becomes "the target may
never itself be a superadmin."

Mechanism: starting an impersonation does **not** touch the superadmin's
own session row — it creates a brand-new `UserSession` for the target
account (`UserSession.impersonator_id` tags who started it), swaps the
browser's session cookie over to that new session, and stashes the
superadmin's own raw session token in a second, signed, httponly cookie
(`impersonation_return`) so it can be handed back later. "Logging out" of
an impersonated session (the same `/logout` route, no separate endpoint)
restores the superadmin's own session instead of a full sign-out — like
closing a `su` shell — falling back to an ordinary logout only if that
return cookie is missing/expired or the original session no longer
validates.

The borrowed session ends as soon as that superadmin is deactivated,
demoted, deleted or changes their password.

Guardrails: can't impersonate yourself, can't impersonate a disabled
account, can't impersonate another superadmin (no chains). Every start/
stop is its own audit log entry naming both accounts; actions taken
during the impersonated session are audit-logged as usual under the
impersonated account. The topbar shows the impersonated account's name
with the superadmin's own name in a colored tag so it's never ambiguous
who "you" are while it's active.

Deliberately web-only, not in the REST API — swapping a session cookie
has no meaningful translation to a stateless bearer-token call, which
already scopes to one fixed account by design.
