# 🍯 Honeypot Management

*SSH in, ask nicely, never trust a first handshake.*

Each honeypot is a small Linux box — usually a Raspberry Pi — that
Honeypot Shelf reaches over SSH. From there it reads OpenCanary's alerts,
watches the box's health, and keeps it patched. Nothing extra runs on the
honeypot: no agent, no forwarder.

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypots.png" alt="The honeypot list" width="90%">
</p>

## 📑 A honeypot's tabs

| Tab | What you get |
|---|---|
| **Overview** | Status (SSH reachable, OpenCanary reporting), last event, pending updates, connection details, hardware and warranty, the pinned host key |
| **Monitoring** | CPU, memory, disks (with a disk-full forecast), disk I/O, network, load, availability and latency charts, the OpenCanary service, systemd services |
| **Activity** | What this honeypot caught: events over time and by alert type, exportable |
| **History** | Notes, update runs, outages and audited actions on one time line |
| **Updates** | Pending packages with changelogs, holds, previews, runs, rollback |
| **Terminal** | A full SSH terminal in the browser (optionally recorded) |
| **Logs** | The system journal, any allowed log file, or OpenCanary's own log — filtered or followed live |
| **Honeypot config** | Read-only root, MAC address, and every OpenCanary module |
| **Settings** | Address, credentials, companies, tags, check intervals |

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypot-overview.png" alt="Overview tab"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypot-activity.png" alt="Activity tab"></td>
  </tr>
</table>

The SSH management layer comes from the sister project
[debcontrol](https://github.com/sparkycz1/debcontrol), where a honeypot is
called a machine; the rest of this page is about what is specific to
honeypots.

## 🚦 What needs attention

One place in the code (`app.services.attention`) decides what is wrong
with a honeypot. The Dashboard's **Needs attention** list, the honeypot
list and `GET /api/v1/attention` all read it, so they always agree.

![Honeypot list, problems first](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypots.png)

| | Problem | Means |
|---|---|---|
| 🔴 | **The SSH host key changed** | reinstalled, or somebody in between ([below](#-when-a-honeypots-ssh-host-key-changes)) |
| 🔴 | **SSH does not answer** | the last reachability check failed |
| 🔴 | **OpenCanary stopped reporting** | its log was not read lately |
| 🟡 | **Host key not confirmed**, **never reported** | setup is not finished |
| 🟡 | **A disk will be full within a week** | from the disk forecast |
| 🟡 | **A system service failed** | a systemd unit is down |
| 🟡 | **The SSH account is missing something** | the readiness check found a gap |
| 🟡 | **Security updates**, **a reboot**, **failed update check** | shown only to those who may write to the honeypot |

- **Colour means a problem.** A honeypot that is fine shows a quiet dot; a
  Dashboard tile turns red or amber only when it counts something wrong,
  and clicking it opens exactly those honeypots.
- **The list shows problems first**, then goes by name. Its status filter
  (`/honeypots?status=problem`, `silent`, `unreachable`, `security`, ...)
  is kept by saved views and by the inventory export. *Needs attention*
  there leaves out a disk filling up, a failed service and an incomplete
  account: those are worked out one honeypot at a time.
- **"I know about this one"**: an acknowledged honeypot leaves the list of
  problems until it recovers or the time you chose passes.

## 🔑 When a honeypot's SSH host key changes

Every connection checks the server's key against the pinned fingerprint
and is refused on a mismatch — that never changes. What a mismatch used
to look like, though, was just "OpenCanary silent" with no reason given.
A legitimate change is common enough: a reinstall, or a cloud-init VM
moved to another cluster, where a new instance id makes cloud-init
regenerate the host keys (`ssh_deletekeys: false` in the user-data
avoids that).

The OpenCanary log poll — the one connection every pinned honeypot gets
regularly — records what the server presented instead
(`Honeypot.host_key_changed_fingerprint`/`host_key_changed_at`):

- the **Overview** shows a warning with the pinned and the presented
  fingerprint, the honeypot list and the status line an **"SSH key
  changed"** badge;
- the honeypot's **settings** get an **"Accept the new key"** button
  (confirmation, audited as `honeypot.host_key.trust` with the previous
  fingerprint). Verify the fingerprint on the machine's own console
  first — `ssh-keygen -lf /etc/ssh/ssh_host_*_key.pub` — an unexplained
  change can mean something is intercepting the connection;
- with no change noticed, the same section offers to look at the key the
  server presents right now and pin that instead.

Nothing is trusted automatically, and the record clears on its own when
the pinned key answers again.

## 🌱 Provisioning a brand-new device

[Initialize](Honeypot-Initialize) is the one write path that SSHes
into a device **with no `Honeypot` row at all** — everything else in
`app/ssh/*` requires one first. With no prior host-key fingerprint to
check, trust here is deliberately trust-on-first-use — the one
exception to the pinned-verification policy `app.ssh.client` enforces
everywhere else.

Runs live in the web process, not Celery (a run can take up to an hour
and the operator needs to *watch* it). Its second-to-last step installs
this app's own shared identity key plus every superadmin's personal
key(s) into the connected account — idempotently, additively — so both
the app and every superadmin can reach the device directly afterward.

### Superadmin personal SSH keys

`User.ssh_public_keys` (My account) lets a superadmin paste their own
key(s) for logging into a honeypot directly — superadmin-only by
design, since granting host-level SSH into the whole fleet is a
superadmin-tier capability, not something company scoping should ever
widen. Two things read it: **Initialize** (installs every current
superadmin's key on a fresh device) and **"Push to every honeypot"**
(does the same for the existing fleet). Both, and Settings' own
SSH-identity push, share one command builder — **strictly additive**:
every key is checked before being appended, so a key added by hand is
never overwritten or duplicated.

## 🔌 VPN connectivity: NetBird or WireGuard

**The problem**: SSH-management-plane features need `web`/`worker` to
open a plain TCP connection to a honeypot — impossible if it sits
behind a NAT with no forwarded port, a common shape for a honeypot
specifically. Two fixes, **mutually exclusive**, picked in
**Settings → VPN**: `web`/`worker` join a virtual network as a peer,
the honeypot joins the same one (via Initialize), and a plain SSH
connect to its tunnel address just works.

| | NetBird | WireGuard |
|---|---|---|
| **Solves NAT on both ends?** | Yes — NetBird's own relay/coordination server does the hole-punching | **No** — needs a WireGuard server the operator already runs |
| **What this app enters** | A setup key + management URL + an optional hostname (so this peer shows up in NetBird's dashboard as something recognizable, not the container's bare Docker hostname — only takes effect on that peer's *first* registration; renaming later needs removing it from the dashboard first, then reconnecting) | A complete peer `.conf`, same as any other client gets |
| **"Log"** | The NetBird daemon's own log, tailed | Thinner — `wg-quick`'s own output plus `wg show` |

Both run inside an optional privileged `vpn` sidecar
(`docker-compose.vpn.yml`); `web`/`worker` borrow its network namespace
rather than gaining privilege of their own. They talk to it over a
control socket that only the unprivileged `app` user can open (mode
`0600`); if that user is ever missing from the image, the sidecar refuses
to start rather than leave the socket world-writable. `AppSettings.vpn_provider`
is set only by whichever `connect()` last succeeded, never edited
directly — connecting one best-effort disconnects the other. This is a
**different** NetBird connection from the one on the Initialize form —
that one joins the honeypot being provisioned; this one joins this
app's own containers.

**Reconnecting after a restart or upgrade.** On every `web` start the app
reconnects whichever provider was active. For NetBird it first tries a
plain `netbird up`, which reuses the registration stored in the
`netbird_state` volume (`/etc/netbird/config.json`); only a peer with no
stored registration spends the setup key again. NetBird setup keys are
usually single-use, so a removed peer needs a fresh key.

## 🔒 Honeypot Config: read-only root + the OpenCanary module editor

Two independent live-SSH sections, neither persisted in this app's own
DB — the honeypot's own state is the only copy of the truth.

**Read-only root filesystem** — only offered for a honeypot with
`supports_readonly_root` set (live-detected on every facts refresh via
`command -v raspi-config`, see `app.ssh.platform_detect`'s module
docstring for why that — not the OS/distro itself — is the actual
gate). Protects the SD card from write wear via Raspberry Pi OS's own
overlay filesystem — takes effect on next reboot, not immediately (the
Config tab says so explicitly). Not literal read-only: every write still
succeeds at runtime, just discarded on reboot. Debian/Ubuntu never show
this section at all, and get no substitute for it — those releases
typically aren't running off an SD card, so the whole reason this toggle
exists doesn't apply. OpenCanary's log just goes to a plain persistent
path instead there (see [Initialize](Honeypot-Initialize)'s own
"Where OpenCanary's own log lives" section).

**The OpenCanary module editor** is a category-by-category form over
every OpenCanary module (FTP, HTTP(S), SSH, Telnet, databases, RDP,
VNC, SIP, SNMP, NTP, TFTP, Git, LLMNR, four plain TCP ports, portscan,
Samba). Saving re-reads the live config, merges the form in, writes it
back, restarts `opencanary`. No module is ever force-enabled by
Initialize or this editor's own defaults. Every successful save also
tags the honeypot with its now-enabled modules — a manually-added tag
survives every future save.

![The Config tab with a template filled in](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypot-config.png)

**Template, then your own changes.** *Start from a template* fills the
form in and writes nothing. Add a service, move a port, choose another
[skin](#-skins), then save. From then on the tab says which template the
honeypot is based on and lists what differs from it.

**Checked before anything is written.** OpenCanary does not start when
its configuration is wrong, and then the honeypot sees nothing. A save is
refused, with the form kept as you filled it in, when:

- two services use the same port, or a port is not 1 to 65535,
- a service would take the port you manage the honeypot over,
- the version text of SSH, MySQL or SQL Server is one OpenCanary rejects.

> [!NOTE]
> OpenCanary compares the ports of switched-off services too. The app
> moves those out of the way (to 20001 and up) by itself; the editor
> still offers their usual port.

> [!TIP]
> Everything on the Config tab is in the REST API:
> `GET /api/v1/honeypots/{id}/config`, `PATCH …/config/opencanary`
> (only the keys you send change), `PUT …/config/readonly` and
> `…/config/mac` — see [REST API](REST-API#-honeypots).

## 🧩 OpenCanary templates

A honeypot that answers as a printer *and* as MongoDB fools nobody. A
template switches on the services one kind of device really has, gives
each a fitting [skin](#-skins) and switches every other decoy service off.

![OpenCanary templates](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/opencanary-templates.png)

| Template | Services | Where it fits |
| --- | --- | --- |
| **NAS** | FTP, SSH, HTTP, Samba | an office of any size |
| **Windows server** | HTTP as IIS, Samba, MS SQL, RDP, WinRM | a server network |
| **Windows workstation** | Samba, RDP, VNC | among office computers |
| **Linux web server** | SSH, HTTP(S) as Apache, MariaDB, Redis | a server network |
| **Mail server** | SSH, webmail, SMTP, submission, IMAP, POP3 | a server network, a DMZ |
| **Database server** | SSH, web administration, MySQL, MongoDB, Redis, Elasticsearch | a server network |
| **Developer server** | SSH, source code hosting, Git, Redis, Docker API | a development network |
| **Virtualisation host** | SSH, HTTP(S) management, VNC console, port 902 | a management network |
| **Router** | SSH, Telnet, HTTP, SNMP | a branch office, a shop |
| **Firewall with VPN** | SSH, a remote access portal, SNMP | the edge of the network |
| **Printer** | FTP, Telnet, HTTP, SNMP, raw printing on 9100 | an office |
| **IP camera** | SSH, Telnet, HTTP, a video stream (RTSP) | a camera network |
| **Phone system** | SSH, Telnet, HTTP, SIP, TFTP | a phone network |
| **Industrial controller** | Telnet, an operator panel, SNMP, Modbus, S7 | a production network |

### Two ways to use one

- **Many honeypots at once**: Honeypots → menu → **OpenCanary templates**
  *(read + write access)*. Pick a template, tick the honeypots, apply.
  Each honeypot is its own background job and the page shows how it went;
  the list is kept for 90 days.
- **One honeypot, with changes**: its **Config** tab → *Start from a
  template*. Nothing is written before you save.

### What changes and what doesn't

- Only services, with their ports, banners and skins. The honeypot's
  name, ignore lists, logging and certificates stay.
- **Switch on as well** adds detectors to any template: *port scan
  detection* and *LLMNR spoofing detection*. Left unticked, they stay as
  they are on each honeypot.
- A service on the port **you manage the honeypot over** is left out, and
  the result says so: OpenCanary could not open it.
- A honeypot needs a confirmed host key. OpenCanary restarts on it.
- Samba and port scan detection need the honeypot prepared by
  [Initialize](Honeypot-Initialize).

## 👗 Skins

A skin is what a decoy service looks like from outside: its sign-in page,
or the text it introduces itself with. **OpenCanary templates → Skins**
shows them all with previews; each says whether it comes from
**OpenCanary** or from **Honeypot Shelf**. You choose one on the Config
tab, for each service on its own.

![Skins](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/opencanary-skins.png)

| Kind | Services | What a skin is |
| --- | --- | --- |
| **Web pages** | HTTP, HTTPS | A whole sign-in page. OpenCanary brings `nasLogin` and `basicLogin`; Honeypot Shelf adds `routerLogin`, `firewallLogin`, `cameraLogin`, `printerLogin`, `webmailLogin`, `intranetLogin`, `wikiLogin`, `databaseLogin`, `gitLogin`, `hypervisorLogin`, `voipLogin` and `scadaLogin` |
| **Banners** | FTP, SSH, Telnet, MySQL, MS SQL, MongoDB, HTTP proxy, the four TCP ports | Fills in the banner or version, for a TCP port also the usual port. Every value can still be changed; then the list says *Own settings* |

- **Pages travel with the configuration.** A page of ours is copied to
  `/etc/opencanaryd/skins/` on the honeypot when its configuration is
  saved, only if it is used, and removed when it no longer is. Pages you
  put there yourself under another name are left alone.
- **Every sign-in attempt is reported** with its name and password, and
  answered with the page's own "wrong password".
- **They imitate a kind of device, not a brand**: no logos, no makers'
  names, nothing loaded from anywhere.
- **HTTP and HTTPS share one Server header.** The skin of HTTP sets it;
  that of HTTPS only when HTTP is off.
- **HTTPS gets a neutral certificate** for "localhost". The one
  OpenCanary makes for itself says "Synology Inc.", which gives any page
  but the NAS away. A certificate you put there is never touched.

> [!WARNING]
> OpenCanary 0.9.10's own `basicLogin` lacks a file, so the plain address
> (`/`) answers with an error 500. Use another page.

## 🎭 MAC address: looking like another manufacturer's device

The Config tab's **MAC address** section (and an optional field on
[Initialize](Honeypot-Initialize)) gives the honeypot a different MAC
address, so on its network it reads as a printer, a camera or a switch
rather than a Raspberry Pi.

- **Choosing one**: type it in, or pick a manufacturer from a drop-down
  with a search box (it opens with the manufacturers that have the most
  prefixes and narrows as you type; `combo.js`) — the app takes one of
  that manufacturer's prefixes, makes up the rest at random, and "Draw
  another" draws again (`app.services.mac_vendors`).
- **The manufacturer list** is not shipped. Settings → Integrations →
  "MAC address manufacturers" holds its address and how often to download
  it again (default 168 hours, looked at hourly); it is **empty by
  default**, and until it is set only typing works. Format: one prefix
  per line — six hex digits, a tab or spaces, the name
  (`000C29<TAB>VMware, Inc.`). Only a public http(s) address is fetched,
  10 MB at most, and something that is not a list replaces nothing.
- **On the honeypot** (`app.ssh.mac_address`) it is one systemd unit,
  `honeypotshelf-mac.service`, running `ip link set … address …` on the
  default-route interface before `network-pre.target` — ahead of
  NetworkManager, systemd-networkd, ifupdown and dhcpcd alike, which all
  keep the address an interface already has. Deliberately not a `.link`
  file: only the first matching one applies, so ours would replace the
  distribution's interface-naming policy.
- **It takes effect at the next reboot, never live.** Changing it under
  the running connection would cut this app's own SSH session. With DHCP
  the honeypot then usually comes back on a **different IP address** —
  change it in the honeypot's settings afterwards.
- **Refused while root is read-only** (see above): the unit would be gone
  at the very boot it is meant for.
- **"Return to the hardware address"** removes the unit. The hardware
  address is never overwritten anywhere.

Needs write access to that honeypot; both actions are audited
(`honeypot.mac_address.set` / `.reset`).

## 📦 Updates: strategies, held packages, changelogs, rolling runs

An update run (`HoneypotUpdateRun`, `app.ssh.updates`) is always
`apt-get update`, the chosen upgrade step, `autoremove`/`autoclean`, then
flatpak/snap if present. The upgrade step is one of:

| Strategy | What runs | When to pick it |
| --- | --- | --- |
| `full_upgrade` (default) | `apt-get full-upgrade` | everything; may install new dependencies and remove conflicting packages |
| `upgrade` | `apt-get upgrade` | never removes or newly installs a package; such updates are held back |
| `security` | `apt-get install --only-upgrade` of the packages apt's own simulation reports from a `*-security` suite | only security fixes |
| `dist_upgrade` | `apt-get dist-upgrade` | the older name of `full_upgrade`; still accepted (stored runs, scheduled tasks, API), no longer offered in the forms |

The preview simulates exactly the chosen step (`-s`).

- **A failed update check stays visible** — the reason (the honeypot was
  unreachable, or `apt-get update` exited non-zero, with what apt itself
  printed) is kept in `Honeypot.updates_check_error` until the next check
  succeeds: a red "check failed" badge in the honeypot list, the full
  error on the Updates tab.
- **Held packages** — "hold"/"release" on the Updates tab run
  `apt-mark hold|unhold`; the update check reads `apt-mark showhold` into
  `Honeypot.apt_held_packages`. Needs root or a sudoers entry for
  `/usr/bin/apt-mark`: Initialize and onboarding grant it, and the
  readiness check reports a honeypot that lacks it (re-running onboarding
  from its Overview adds it).
- **Changelog** — `apt-get changelog <package>` read live over SSH and cut
  at the installed version; nothing is stored.
- **Package names** are validated (`is_safe_package_name`) before they
  reach a command line, and quoted on top of that.
- **A scheduled "System update"** (see [Scheduling](Scheduling)) has two more choices
  (`app.tasks.jobs._finish_update_run`):
  - *Reboot afterwards: only if the update needs it* — after a successful
    run the honeypot is checked (`/run/reboot-required`, or a newer kernel
    installed than running), rebooted, and waited for up to 15 minutes.
    The run records `reboot_outcome`: `not_needed`, `rebooted`,
    `not_back` or `failed`.
  - *Honeypots: one at a time* — runs get a `rollout_position` in name
    order; only the first is enqueued, each next one when the previous
    succeeded and (after a reboot) answers again. Anything else stops the
    rollout: the waiting runs are marked failed with the reason.
- API: `strategy` takes the two new values;
  `POST`/`DELETE /api/v1/honeypots/{id}/packages/{package}/hold`,
  `GET /api/v1/honeypots/{id}/packages/{package}/changelog`.
- Audit: `honeypot.package.hold`, `honeypot.package.unhold`,
  `honeypot.update.reboot`, `honeypot.update.rollout_stopped`.

### Update batches

An update started on several honeypots at once is an `UpdateBatch`
(`app.services.update_batches`). **Update batches** (`/batches`, linked
from the honeypot list's More menu) lists the newest 50 with done,
running, waiting and failed counts; a batch's page lists its honeypots in
name order (the order a rolling update goes through them). The page is
open to every account that may write, and each batch is narrowed to the
honeypots that account may write.

- **Run again where it failed** starts a new batch on exactly the failed
  honeypots, same strategy and reboot choice, rolling again if the first
  one was. Audited as `update_batch.retry`.
- A single honeypot's run links back to its batch, with a strip of every
  honeypot in the batch and its state.
- **Stale runs are reaped**: every 10 minutes (`fail_stale_update_runs`)
  a run still "running" 15 minutes past the update timeout — its worker
  died, typically because Honeypot Shelf itself restarted — is marked
  failed, saying the honeypot may be partly updated; a rolling batch
  waiting on it stops the usual way. Audited as
  `honeypot_update_runs.reap`.
- API: `GET /api/v1/companies/batches`, `GET .../batches/{id}` (with
  counts), `POST .../batches/{id}/retry` (409 while running or when
  nothing failed).

## 👀 Watched files

A honeypot's Overview links to **Watched files** (`app.services.
watched_files`, `HoneypotWatchedFile`): up to 20 absolute paths read at
every facts refresh (`check_watched_files`) and on "Read them now". The
first reading is the baseline; after that a changed, vanished or newly
appeared file

- shows on the History tab with its line counts (`+3 / -2 lines`),
- goes to notification rules with "A watched file changed" switched on
  (see [Notifications](Notifications#-watched-files-and-warranties)),
- can be opened as a diff against the previous version.

**How it reads.** The read script is written to a fresh
`/tmp/.honeypotshelf-watch-*` file and run with `sudo -n bash`, which
the onboarding sudoers rule already allows — nothing is added to
sudoers; without the grant it runs as the login account.

**Defaults** until someone edits the list
(`Honeypot.watched_files_customized`): `/etc/opencanaryd/opencanary.conf`,
`/etc/ssh/sshd_config`, `/etc/passwd`, `/etc/sudoers`,
`/root/.ssh/authorized_keys` and the login account's own
`authorized_keys` (home looked up with `getent`, never `~`). Saving the
list once, even empty, replaces the defaults for good.

**Who sees what.** The current and previous content are stored
encrypted (`scripts/reencrypt_secrets.py` covers them). Everyone who can
see the honeypot sees which files are watched and when they changed; the
diff and editing the list need write access. History and notifications
never contain the changed lines. Audited as
`honeypot.watched_files.update` and `honeypot.watched_file.change`.
API: `GET`/`PUT /api/v1/honeypots/{id}/watched-files`,
`GET .../watched-files/{file_id}/diff` (write).

## 🧰 Hardware and warranties

A physical honeypot's Overview has a **Hardware** panel
(`app.services.hardware_inventory`): vendor, model and serial number,
read with the facts — from DMI on a PC, from the device tree on a
Raspberry Pi (`Raspberry Pi 4 Model B Rev 1.4` and its serial). Vendor
placeholders such as "To Be Filled By O.E.M." count as unknown, and a
value read once is kept when a later reading fails. Not shown for a VM or
container (`systemd-detect-virt`) — its hardware is its host's; an
unclassified one is treated as possibly physical.

Purchase date, warranty end, a note and (when the hardware gives none or
a wrong one) the serial number are entered by hand by accounts that may
write the honeypot (`honeypot.asset.update`). A warranty ending within 60
days is marked with the days left; an ended one as ended.

**Honeypots → More actions → Hardware and warranties**
(`/honeypots/hardware`) lists every physical honeypot the account may
see, soonest-ending warranty first. A rule can announce a warranty
ending soon — see [Notifications](Notifications#-watched-files-and-warranties).
API: `GET /api/v1/hardware-inventory`, `PUT /api/v1/honeypots/{id}/asset`
(the whole record — a field left out is cleared), and `"hardware"` on
`GET /api/v1/honeypots/{id}` (`null` for a VM).

## 🆚 Comparing two honeypots

Tick exactly two honeypots in the list and press **Compare**
(`/honeypots/compare`, `app.services.honeypot_compare`). It shows facts
(hostname, OS, kernel, architecture, CPU, cores, RAM, hardware, and the
disks, filesystems and addresses only one has), installed packages only
one has or in a different version, and systemd units only one has or in
a different state — differing rows highlighted, "Swap sides" to turn it
round, the first 500 rows per list. Built purely from what each honeypot
reported at its last refresh; nothing is run. Both must be honeypots the
account may write, since packages are for the accounts that maintain a
honeypot. API: `GET /api/v1/honeypots/compare?a=<id>&b=<id>` (no row
limit).

## 📜 History tab, notes, inventory export, saved log views

- **History** (`/honeypots/{id}/history`, `app.services.honeypot_timeline`)
  merges what is already stored about the honeypot itself into one time
  line: notes (`HoneypotNote`), update runs, reachability transitions
  (found with a `LAG()` window over `HoneypotReachabilitySample`, never by
  loading every sample) and audit entries targeting the honeypot. Audit
  entries are for a superadmin only, like the audit log; read-only
  look-ups (`*.view`, `*.browse`, a manual `*.refresh`, following a log
  live) are left out, and a terminal's `open`/`close` pair is shown as one
  "terminal session" entry with its duration
  (`honeypot.terminal.session`). The audit log itself still has every
  entry. What attackers did is not
  here — that is the Activity tab and Events. 300 events at most per page;
  API: `GET /api/v1/honeypots/{id}/timeline?days=&kind=`.
- **Notes** need write access to the honeypot; the author's name is stored
  as text so a note outlives the account. Audited as `honeypot.note.add`
  / `.delete`. API: `POST /api/v1/honeypots/{id}/notes`,
  `DELETE .../notes/{note_id}`.
- **Inventory export** (`/honeypots/inventory.csv`) is a read-only report
  of every honeypot matching the list's current search, tags and status — unlike
  `/honeypots/config/export`, which is the structural import/export
  round trip (importing is for superadmins: it creates companies and
  honeypots). Audited as `honeypot.inventory_export`.
- **Whose tags are offered**: the filter and the suggestions list only
  tags on honeypots you can see; another company's tag names stay hidden.
- **Bulk tags**: `POST /honeypots/bulk/tags/add` and `/remove` from the bar
  under the list; honeypots the account may only read are skipped.
- **Saved log views** (`SavedLogView`, `app.services.saved_log_views`) keep
  only the Logs tab's own filters, rebuilt from a fixed list of
  parameters, never the honeypot — a view is replayed on whichever
  honeypot's Logs tab it is picked from (and a view of OpenCanary's own
  log stores no path). Per account. API:
  `/api/v1/account/saved-log-views`.

## 🍯 The data model

- **`Company`** — a tenant. One row per customer.
- **`Honeypot`** — one deployed OpenCanary instance, attached to any
  number of companies via a plain link table, including zero (visible
  to a superadmin only). Holds its connection details, the facts read
  over SSH and both status signals.
- **`HoneypotEvent`** — one row per OpenCanary alert, close to
  OpenCanary's own JSON, with the common filter fields promoted to real
  columns. Scope is derived by joining through the honeypot's companies
  at query time, since a honeypot can belong to several.
- **`CompanySnapshot`** — one row per company per day, backing the
  Dashboard's trend charts.

> [!NOTE]
> **Sharing a honeypot doesn't introduce the companies to each other.** An
> account sees, on pages, in exports and over the API, only those of a
> honeypot's companies it belongs to itself (`app.auth.scope.companies_shown`).

A company's own page can *attach* an already-existing honeypot or
*grant* an already-existing user access, additively — never detaching
either from wherever else they already are. Deleting a `Company` only
ever removes *links*, never the honeypot or user account itself.

## 📡 How events arrive: an SSH poll, nothing pushed

> [!TIP]
> Two separate "is it alive?" signals, never mixed up: **SSH reachable**
> is a plain connection check of the box; **OpenCanary reporting** means
> the log poll found OpenCanary itself alive. A honeypot can be reachable
> with OpenCanary dead, or the other way round.

```mermaid
sequenceDiagram
    participant Beat as beat (scheduler)
    participant Worker as worker (Celery)
    participant Pi as Honeypot (Raspberry Pi OS/Debian/Ubuntu)
    participant DB as PostgreSQL

    Beat->>Worker: every opencanary_log_poll_interval_seconds
    Worker->>Pi: SSH: tail opencanary.log since last byte offset
    Pi-->>Worker: new alert lines (if any)
    Worker->>DB: store each as HoneypotEvent
    Worker->>DB: last_seen_at = now (proof OpenCanary answered at all)
```

OpenCanary has no built-in "POST to a URL" — it only logs locally. Every
`AppSettings.opencanary_log_poll_interval_seconds` (Settings → Checks &
retention, default 120), this app connects over SSH and reads whatever's
new in that log, incrementally by byte offset — no setup needed on the
honeypot side beyond a pinned host key. Backs the **Activity** tab.

**"OpenCanary reporting"/"OpenCanary silent"** is `last_seen_at` vs.
`HONEYPOT_OFFLINE_AFTER_SECONDS`, deliberately separate from
`is_reachable`/`last_ping_at` (a plain SSH-plane ping), which the pages call **"SSH reachable"/"SSH
unreachable"**. Neither is ever labelled just "online": the honeypot
list, the honeypot's own page, the Dashboard and a company's page show
both, side by side, each under its own name. A poll bumps `last_seen_at` on **any** successful
contact with the log, not only when it found a real alert, so a quiet
but healthy honeypot doesn't sit "offline" forever for lack of attacker
traffic. The Monitoring tab's **"OpenCanary service"** panel is a third
signal — `systemctl is-active opencanary`, piggybacked on the same
round trip the CPU/RAM sample already makes.

## 📋 The Events page

**Events** lists every OpenCanary alert from the honeypots you may see,
newest first. Filter by source address (or a part of it), honeypot,
alert type, country and time; click an address or a type to narrow down;
export what you see as CSV or JSON. A source address has its own page
with everything it did across the fleet. The same filters work in
`GET /api/v1/events` — see [REST API](REST-API).

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/events.png" alt="The Events page" width="90%">
</p>

## 🙈 Ignored sources: expected visitors that should not raise alerts

A vulnerability scanner, a monitoring probe or an administrator's own
workstation touches a honeypot the way an attacker does. **Events →
Ignored sources** (`/events/ignored`) is the list of such addresses
(`IgnoredSource`, `app.services.ignored_sources`): one address or a CIDR
network (nothing wider than /8, or /32 for IPv6), an optional note, and
either one company or "every honeypot" (`company_id` NULL).

- **The event is still stored** — with `HoneypotEvent.ignored = true`, set
  once when the poll writes it (`networks_for(honeypot)`: the entries of
  each company the honeypot belongs to plus the ones for every honeypot).
  A flag on the row, not a join at read time, so every count stays one
  indexed filter.
- **It is quiet**: no notification, no forward to syslog, and it is left
  out of the Dashboard, the Activity tab, the map and the daily company
  totals. The Events page hides it unless "Include ignored" is ticked
  (`include_ignored=true` in the API); a source address's page always
  shows everything that address did.
- **Changing the list re-marks stored events** in the background
  (`reapply_ignored_sources`), per honeypot and per distinct address, so
  removing an entry makes its events count again.
- **Access**: a company's entries need write access to that company, the
  entries for every honeypot a superadmin. Audited as `event.ignore.add`
  / `event.ignore.remove`. API: `GET`/`POST /api/v1/events/ignored`,
  `DELETE /api/v1/events/ignored/{id}`.

## 📤 Three syslog targets, deliberately never mixed

- **Global** (`app.audit_syslog`, Settings → Integrations) — every
  `AuditLogEntry`. Never a honeypot alert. See [Audit Log](Audit-Log).
- **Per-company** — one target per `Company`, that company's own
  Integrations tab. An alert from a honeypot shared across companies
  goes to **every** one of its companies' own targets, each naming only
  the company it was sent for. Never an audit entry.
- **Fleet-wide** — "All honeypots" → Integrations, not backed by any
  `Company` row. Every honeypot's alerts, **in addition to** the
  per-company target if both are set.

Split by company because this is multi-tenant — company A's SOC
shouldn't see company B's traffic. All three share one transport
(UDP/TCP/TCP-over-TLS) and one convention: the RFC 5424 MSG part is
always a compact JSON object, never `key="value"` text. All
best-effort — a delivery failure is logged and swallowed.

**Wazuh users**: `wazuh/honeypotshelf_decoders.xml` decodes this JSON
and `wazuh/honeypotshelf_rules.xml` (repo root) ships one rule per
OpenCanary module (rule ids `107000`-`107099`), plus a brute-force
correlation rule for repeated SSH login attempts against the same
honeypot from the same source IP — see
[Audit Log](Audit-Log#forwarding-to-your-own-siem) for the same
ruleset's audit-side coverage.

## ⌛ Settings → Checks & retention

Every background-check timeout/interval and every retention policy
lives on `AppSettings` (Settings → **Checks & retention**), not `.env`
— a change applies without a restart for the timeouts/concurrency cap
(read fresh from the database on every call), but the four sweep
*intervals* (reachability/facts/monitoring/OpenCanary-log-poll) only take
effect on the next `worker`/`beat` restart, since a Celery
`beat_schedule` entry's `schedule` is computed once at import time.
See [Configuration](Configuration).

**Event retention** (how long OpenCanary events are kept) is a number of
days from 1 to 3650, applied at the next daily purge. Unlike the other retention fields it has no "keep forever" —
leaving it empty falls back to `EVENT_RETENTION_DAYS` from `.env` (90 days
unless changed), which is also what an instance upgraded from an older
version keeps using until a value is saved. `GET /api/v1/settings` returns
the value in force as `event_retention_days`; a change is audited as
`settings.event_retention.update`.

> [!TIP]
> Every retention purge (events, monitoring and availability samples,
> audit log, dashboard trends, update runs, notification log, terminal
> recordings) deletes **oldest first, 5,000 rows per transaction**. A
> first purge after shortening a retention never holds one long lock on
> the table, and what is deleted and audited stays the same.
>
> The sample tables also carry BRIN indexes on their time column, and new
> rows in the time-series and log tables get time-ordered **UUIDv7** ids,
> which keep their primary-key indexes compact (since 0.85.0).

## 🌍 GeoIP and the Map page

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/map.png" alt="The Map page" width="90%">
</p>

Resolves a `HoneypotEvent`'s (or an `AuditLogEntry`'s) source IP to a
country/city/lat-long, **once, at write time** — not re-derived later, so
a row's location stays historically accurate even after the database
itself is updated. Deliberately only ever for a **public** IP:
`ipaddress.ip_address(...).is_global` gates every lookup (`app.services.
geoip`), since a company's own LAN-facing traffic or a login through an
internal proxy has no real-world location to show, and would otherwise
just waste a lookup MaxMind's database has no record for anyway.

Such an address is not left blank on the pages: Events, an event's
detail and a source's page say **"internal network"** where a location
would be (`geoip_display.is_internal_address`: RFC 1918, carrier-grade
NAT, loopback, link-local, IPv6 unique-local), and the Map lists the ten
**most frequent internal sources** under the world map — on an
installation that only watches a LAN that table is the whole picture.

**Needs a database this app never bundles** (redistributing MaxMind's
GeoLite2 data isn't allowed under their license) — Settings → **GeoIP**
takes a primary and backup download URL instead (both stored encrypted,
same convention as every other secret in Settings, since a MaxMind
"permalink" embeds your license key), tried in that order, never
load-balanced. Not MaxMind-specific: any URL serving a compatible
`.mmdb` — gzipped or not, raw or inside a `.tar.gz` — works, detected
from the bytes themselves (`app.services.geoip._extract_mmdb`). A
"Download now" button runs the same Celery task the periodic refresh
(`AppSettings.geoip_refresh_interval_hours`, default weekly — MaxMind
itself only updates GeoLite2 a couple of times a week) uses, so the two
paths can never disagree on what "downloading" means. The downloaded
bytes live in their own singleton table (`GeoipDatabase`), not on
`AppSettings` itself — that row is read on essentially every request, so
a multi-megabyte blob there would be a cost paid by every caller, not
just GeoIP lookups.

**The reader is cached in-process**, revalidated against `GeoipDatabase.
updated_at` at most once an hour — the overwhelming majority of calls
(every audit log write, every ingested honeypot event) cost one
in-memory check, not a database round trip, at the price of a freshly
downloaded database taking up to an hour to be picked up by an
already-running `web`/`worker` process.

**The provider database** is optional: a second download address on the same
tab (GeoLite2-ASN or a compatible `.mmdb`) adds which network an address
belongs to, stored with each new event (`src_asn`, `src_as_name`) and shown
on [Attackers](Events-and-Attackers#-attackers) and on events. The two
databases are downloaded independently, so one failing never holds up the
other. Removing the address deletes the downloaded database.

**On the Map, a dot or a country opens its events.** Pick a range (30 days
unless you choose another) and, with more than one company, a company. A
drag that starts on a dot moves the map and does not open anything.

**The Map page** (company-scoped exactly like the Dashboard) plots
every located event on a real (if label-free) world coastline — traced
once, offline, from Natural Earth's public-domain land outline, not a
full political map with borders/place names (see
`app.services.geoip_display.WORLD_LAND_PATH`). Pannable/zoomable —
wheel, drag, pinch, or the +/−/reset buttons
(`app/web/static/js/map-zoom.js`) — since a screenful of dots at world
scale hides exactly the regional clustering a company with a lot of
traffic from one area most wants to see. A top-countries table (flag
emoji + name + count) sits below it either way. The audit log shows the same
resolved country next to each entry's IP, deliberately **excluded**
from the hash chain (`AuditLogEntry.entry_hash`) — it's a display
enrichment, not part of the tamper-evident record of what actually
happened.

## 💡 Small but worth knowing

- **Repeated events share a row.** Identical events in a row — same
  honeypot, type, source address and port, within a minute (SNMP and port
  scans arrive several to the second) — are one row marked "2×" on Events
  and on a honeypot's Activity tab (`event_search.group_repeats`). Only
  the display folds; every event is stored, counted and exported.
- **A panel that refreshes the whole page does it quietly.** The
  Dashboard, Map, Audit log and Companies panels are marked
  `data-quiet-swap`: `quiet-swap.js` drops a response identical to the
  previous one instead of swapping it in, and such a swap is never
  tinted. Small panels (a status badge, the update panel) are marked
  `data-flash-swap`: the same, plus a brief highlight when their text
  changed.
- **A refresh changes only what differs.** Panels without charts are
  *morphed* (htmx `innerMorph` / `outerMorph`): the focus, a selection and
  an opened box stay. Panels with charts are still replaced, because
  `monitoring-chart.js` sets up new nodes.
- **Counts are drawn as steps** with whole numbers (events per day,
  honeypots reporting, uptime): there is nothing between two counts.
- **A click that fails says so** in the corner of the page
  (`request-errors.js`). Background refreshes stay silent and try again.
- **The honeypot list's bulk bar** shows once a row is ticked
  (`bulk-select.js`, `data-bulk-bar`), with Restart / Shut down / Delete
  set apart. Up to 900 px wide the table becomes one card per honeypot.
- **On a phone every wide table turns into cards**, each value under its
  column's name, and filters stand two to a row. On a 4K or ultrawide
  screen the pages use the extra width, and text grows on 4K. See
  [Architecture](Architecture#-screen-sizes).

- **Time range on Monitoring and Activity.** Five presets ending now, plus
  **Custom range** (From/To in the app's time zone). Dragging across any
  chart zooms into that stretch: the page reloads with it as the custom
  range (`?start=&end=`, `monitoring_history.TimeWindow`; at least 5
  minutes, at most 366 days, never ending in the future). The tab's own
  auto-refresh, *Refresh now* and the Activity export all stay on that
  range. Same control and code as debcontrol's.
- **Long ranges reach today.** A Monitoring chart over more than 20,000
  samples (30 or 90 days at the default 2-minute interval) keeps every
  n-th sample plus the newest, evenly across the whole range, so it always
  ends at the latest reading; rates are computed between the kept samples
  and stay right. The Activity tab and the Dashboard count events in the
  database, so a flood (a portscan) is counted in full, never cut short.
- **Monitoring and Logs look and work like debcontrol's.**

  ![Monitoring tab](https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/honeypot-monitoring.png)

  The
  Monitoring tab is a toolbar (time range, last check, *Refresh now*)
  over a two-column grid of chart cards — OpenCanary service, CPU,
  memory, disk usage (all mounts in one chart, with the disk-full
  forecast under it), disk I/O (read and write per disk), network
  (received and sent per interface), load, availability and connect
  latency — then the systemd services table, right on the page (failed
  units first, inactive ones hidden until asked for, filter box,
  sortable columns). Charts are server-rendered SVG from
  [`app/web/charts.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/web/charts.py)
  (ported verbatim from debcontrol — "nice" Y ticks, smooth lines, no
  chart library, nothing the CSP would block); hover, legend toggles and
  the table filters are `static/js/monitoring-chart.js`, which also
  keeps a typed filter across the panel's 30-second refresh. *Refresh
  now* forces a monitoring sample, a reachability check **and** a fresh
  services snapshot. The Logs tab opens with three source cards —
  **System journal**, **Log file** (an allowed path, typed or picked
  from the directory browser) and **Honeypot** (OpenCanary's own log on
  that device, where debcontrol has "Docker") — then a labelled filter
  toolbar and the viewer; `?source=journal|file|honeypot` selects the
  card, and an older `?path=` link still lands on the right one. The
  **Activity** tab uses the same toolbar and cards (events over time,
  events by type stacked, then sortable tables), and the **Dashboard**'s
  trends are the same chart cards too — events per day, honeypots with
  OpenCanary reporting and honeypots with pending updates, one point per day summed over
  every company in view, plus the last 24 hours by alert type. There is
  one chart style in the app; debcontrol is the reference for all of it,
  and only colors and logos differ between the two.
- **Logs tab: a quiet journal and live follow** (ported from debcontrol).
  The journal is read as structured JSON (`journalctl -o json`, only the
  fields the tab needs), so each line is colored by its real journal
  priority; a plain log file gets a keyword-based guess instead
  ([`app/web/log_lines.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/web/log_lines.py)).
  Journal filters: **Unit** (`-u`, e.g. `opencanary.service`), **Boot**
  (this boot, the previous one — "what happened before the crash" — up
  to 20 back), **Priority** (`-p`), and **Hide this app's own SSH
  sessions**, which drops the sshd/PAM/logind/`session-N.scope`/
  `user@UID.service` lines and the SSH account's own `sudo` lines that
  this app's own logins cause, matched on journald's structured fields
  against the address and uid the honeypot itself reports for the
  connection (`app.ssh.logs.filter_own_sessions`); the tab says how many
  lines it hid. Every filter value is validated before it reaches the
  device. **Follow live** streams `journalctl -f` / `tail -F` over a
  WebSocket (`/honeypots/{id}/logs/follow/ws`,
  [`logs_ws.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/web/routes/logs_ws.py)),
  authenticated exactly like the terminal's socket (same-origin, network
  policy, session, write access, scope, pinned host key) before it is
  accepted, capped at an hour, audit-logged as
  `honeypot.logs.follow`/`honeypot.logs.follow_end` (never the
  content). REST API: `priority`, `unit`, `boot` and `hide_own` on
  `GET /api/v1/honeypots/{id}/logs`; a journal response adds `entries`
  (each line with its priority) and `hidden`. Live follow is web-only, the
  same as the interactive terminal.
- **Disk-full forecast**: once an hour (Beat entry
  `forecast-all-honeypot-disks`, minute 20) one database-only job per
  monitored honeypot fits a least-squares line through each mount's used
  bytes over the last 7 days of monitoring samples and stores the
  extrapolation on `Honeypot.disk_forecast`
  ([`app/services/disk_forecast.py`](https://github.com/sparkycz1/honeypot-shelf/blob/main/app/services/disk_forecast.py),
  ported from debcontrol). The Monitoring tab's disk usage shows "full in
  ~N days at this rate (+X GB/day)" per mount, and the REST API returns it
  as `disk_forecast` on `GET /api/v1/honeypots/{id}`. No estimate under 6
  samples or 6 hours of history, for a shrinking or flat mount, or beyond
  ~10 years; a cleanup or log rotation resets the trend on the next run.
- **Alert type labels are localized** for the two template-rendering
  call sites — the REST API, exports, and both syslog forwarders keep
  the plain English label on purpose, since a machine-consumed response
  shouldn't vary by session.
- **Live updates over WebSocket**: a page opens one WebSocket and turns
  each `{"kind": "..."}` push into a DOM event, so its htmx panel
  refreshes within about a second instead of waiting out its poll
  interval — the poll stays only as a fallback for a missed/dropped
  push. Every message carries a `kind` only, never actual data, so the
  socket is a doorbell, not a feed: whatever it triggers is still
  fetched (and permission/scope-checked) exactly like its periodic poll
  already was. Four independent scopes share this mechanism
  (`app/services/live_updates.py`, `app/web/routes/live_ws.py`,
  `app/web/static/js/live-updates.js`):
  - **Per-honeypot** — Overview, Monitoring, Activity, Updates. The
    Monitoring and Activity tabs also have a "Refresh now" button.
  - **Fleet-wide** — the Dashboard and the Map page, refreshed the
    moment any honeypot's reachability or activity changes anywhere in
    view; and the **honeypot list**, which redraws its results while
    keeping ticked checkboxes and the bulk bar, so a bulk "Check for
    updates" fills in as each honeypot finishes (`live-list.js`, at most
    every 5 s).
  - **Admin-wide** — the Audit log and the Companies list, refreshed
    the moment a new audit entry is written (which covers company/user
    create-edit-delete too, since those are always audit-logged).
    Superadmin-only, matching those pages.
  - **Per-user** — a user's own Notification history, refreshed the
    moment a send attempt (real or test) is logged for them.

  Deliberately **not** wired up on pages built around an in-progress
  form (the Users list, Scheduling) — an unannounced swap mid-edit would
  discard what the operator was doing.
- **Update rollback**: every real update run captures a package-version
  snapshot right before upgrading. "Roll back this update" diffs a
  fresh snapshot against that stored one and re-installs, pinned by
  exact version, only whatever actually changed since.
