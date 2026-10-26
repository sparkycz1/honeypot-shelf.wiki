# 🌱 Initialize

*A blank device walks in a plain OS install and walks out a convincing liar.*

**Initialize** turns a freshly installed device into a working OpenCanary
honeypot over SSH, in one run you watch live. Anyone with write access
(on any company) or a superadmin sees it in the top navigation.

```mermaid
flowchart LR
    A["🖥️ Fresh OS install<br/>SSH enabled"] -->|Initialize| B["📦 Packages, upgrade,<br/>OpenCanary venv + service"]
    B --> C["🔑 App + superadmin<br/>SSH keys, sudo"]
    C --> D["🔁 Reboot,<br/>SSH moves to a new port"]
    D -->|Add honeypot| E["🍯 Managed honeypot<br/>events flowing in"]

    classDef step fill:#f2a83a,stroke:#1b2430,color:#1b2430
    classDef done fill:#1b2430,stroke:#f2a83a,stroke-width:2px,color:#fff
    class A,B,C,D step
    class E done
```

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/initialize.png" alt="The Initialize form" width="85%">
</p>

## 📦 What one run does

- base and admin-tool packages, then a full `apt` upgrade;
- a Python venv with OpenCanary, scapy and pcapy-ng, the
  `opencanary.service` unit and OpenCanary's default config;
- locale (English + Czech) and time zone (Europe/Prague), the team's
  `vim`/`bash.bashrc`, hostname and `/etc/hosts`;
- optionally [NetBird](https://netbird.io) or
  [WireGuard](https://www.wireguard.com) on the device — independent of
  Honeypot Shelf's own VPN in Settings → VPN, see
  [VPN connectivity](Honeypot-Management#-vpn-connectivity-netbird-or-wireguard);
- an optional new [MAC address](Honeypot-Management#-mac-address-looking-like-another-manufacturers-device);
- host-side preparation for the modules that need more than
  `enabled: true` (see [below](#modules-prepared-not-enabled)).

It is adapted from the team's Ansible playbook, as one shell script (see
`app.ssh.initialize` for why).

## 🐧 Six supported OS releases, auto-detected

The two newest releases each of **Raspberry Pi OS**, **Debian** and
**Ubuntu** (`app.ssh.platform_detect.SUPPORTED_RELEASES`). A read-only
probe right after connecting decides which; an unsupported OS is refused
before anything changes. The only difference between them is where
OpenCanary's log lives — on a tmpfs ramdisk on a Raspberry Pi, to spare
the SD card, or a normal path elsewhere (see
[below](#where-opencanarys-own-log-lives)).

## 👀 Live progress and run history

The run page streams the script's output line by line over a WebSocket,
with a banner naming the current phase ("Installing packages",
"Upgrading the system", ...). A run can take up to an hour on a slow Pi —
the upgrade and compiling `pcapy-ng` are the long parts.
**Run history** (`/initialize/history`) keeps the last 50 runs with who
ran them and the full output. A run holds the device's password until it
starts, so only the account that filled in the form can open or start it.

> [!TIP]
> Scripts can do the same through the REST API: `POST /api/v1/initialize`
> starts a run, `GET /api/v1/initialize/runs/{run_id}` follows it, and
> `/api/v1/initialize/history` lists past runs — see
> [REST API](REST-API#-initialize).

## 👉 After it succeeds: add the honeypot

Initialize works on a device Honeypot Shelf doesn't know yet. Afterwards,
**add it as a honeypot** (Honeypots → Add honeypot, on the new SSH port),
which pins its host key the normal way. Optionally run **"Run initial
setup"** on its Settings tab to hand SSH management to the app's own
`honeypotshelf` identity.

## Fields

| Field | Notes |
|---|---|
| IP address | The device's current IP — no DNS lookup, no discovery. |
| Device name | Set as hostname and `/etc/hosts` entry. Must be a valid hostname (letters/digits/hyphens). |
| User | `root`, or any other account already reachable over SSH. Anything other than `root` runs the whole script via `sudo`. |
| SSH port | Defaults to 22 — used for *this run only*, to reach the device as it is right now. |
| MAC address | Optional. Typed in, or drawn for a manufacturer picked from the list (see [Honeypot Management](Honeypot-Management)'s "MAC address" section). The device uses it from the reboot that ends the run; with DHCP it then usually comes back on a different IP address, and the "waiting for the device" step says so instead of reporting a failure. Empty keeps the hardware address. |
| New SSH port | Defaults to **22222**. As the last step, on success, sshd moves to this port (see "SSH moves to a new port on success" below) — use it, not the port above, when adding the device afterward. Editable per run — e.g. set it equal to "SSH port" to leave a device's port unchanged on a re-run. |
| Authentication | Honeypot Shelf's shared identity key (assumed already authorized — e.g. preseeded via RPi Imager; see Settings for the public key) or a one-time password. Neither the password nor any VPN field below is ever stored — used for this one run only. |
| VPN | None (default), NetBird, or WireGuard — the device's own connection, independent of Honeypot Shelf's own VPN choice in Settings → VPN (see [Architecture](Architecture)). Picking one reveals its own fields; picking neither installs neither package. |
| NetBird setup key | Optional (VPN = NetBird). NetBird installs either way; a setup key also joins the device to your network right away (`netbird up --setup-key ...`). Get one from your NetBird management console. |
| NetBird management URL | Optional (VPN = NetBird). Blank = NetBird Cloud; set only for a self-hosted management server. |
| WireGuard config | Required (VPN = WireGuard). The device's own peer config — the same `.conf` your WireGuard server (or its UI) hands any client. Written to `/etc/wireguard/wg0.conf`, brought up with `wg-quick up wg0` and `systemctl enable wg-quick@wg0` (survives a reboot). |

## Host-key trust is deliberately trust-on-first-use here

Every other SSH connection this app makes uses **strict pinned host-key
verification** — no blind trust on first use (see `app.ssh.client`'s
module docstring). Initialize is a narrow exception: the device isn't in
Honeypot Shelf yet, so there's no prior fingerprint to compare against.
The fingerprint is shown back after the run to note down and verify
independently if wanted — nothing about it is stored. The normal "Add
honeypot" flow that follows uses the real discover-then-confirm flow, not
this one.

## Honeypot Shelf's and every superadmin's SSH keys are installed

Second-to-last (right before the port change below), Initialize installs
Honeypot Shelf's own shared identity public key, plus every current
superadmin's personal SSH public key(s) (My account → SSH public keys —
see [Honeypot Management](Honeypot-Management#superadmin-personal-ssh-keys)), onto
the account it connected as — so both Honeypot Shelf and every superadmin
can reach the freshly provisioned device directly afterward, without the
one-time password/key this run used (useful especially when
"Password" was the authentication method, since that password is never
stored once the run ends). Skipped harmlessly if there's nothing to
install; safe to re-run — every key is added idempotently, never removing
or overwriting one already there, by hand or otherwise.

## Passwordless sudo is granted up front

Alongside the SSH keys above, Initialize grants the connecting account
the exact scoped, passwordless sudo `app.ssh.readiness`'s "missing
requirements" banner otherwise asks an operator to fix by hand: `apt-get`
(checking/running updates), `apt-mark` (holding a package back), `shutdown` (reboot/power actions), `dmidecode`
(the RAM speed fact), `systemctl` (the Honeypot Config tab's module
editor) — plus `flatpak`/`snap` if present. Skipped for a `root`
connection. Same grant `app.ssh.onboarding` gives its own dedicated
`honeypotshelf` user — a freshly Initialized device no longer shows up
already failing every readiness check.

## The device reboots, and Initialize waits for it to come back

The last step reboots the device — a full clean boot, not trusting
everything the script just did is already in its final running state.
Initialize polls the device's new SSH port (same trust-on-first-use
host-key probe, never a real login) until it answers again, for up to a
few minutes, before reporting success — so "Initialize succeeded" means
the device actually came back up. A *different* host key across the
reboot is reported as a problem, never silently accepted (see
[Architecture](Architecture) for the full timing). If it never comes
back within the wait window (a slow SD card, a first-boot fsck), the run
is reported failed with that explanation — check the device by hand.

## SSH moves to a new port on success

The last step moves sshd off port 22 to the "New SSH port" field
(**22222** by default, `app.ssh.initialize.NEW_SSH_PORT`), via a drop-in
file (`/etc/ssh/sshd_config.d/honeypotshelf-ssh-port.conf`) rather than
editing the distro's own `sshd_config` — idempotent, leaves the
maintained file untouched. It's last for a reason: every earlier step has
already fully succeeded over the *original* connection by the time this
runs — restarting sshd doesn't drop that already-open session, only new
connections see the new port. `sshd -t` validates the merged config
first; the whole script is `set -e`, so a config problem aborts *before*
sshd restarts — this can never lock an operator out mid-run.

**Use the new port, not 22, when adding the device as a honeypot**
afterward (`/honeypots/new`'s "Port" field) — the form and run page both
call this out. A re-run against a device already moved to the new port
still works: it connects on whichever port you give it and re-applies the
drop-in file, a no-op.

## Non-root sudo

Connecting as `root` needs no sudo. Otherwise:

- With a password: supplied to `sudo -S`.
- With the shared key: `sudo -n`, which only works if the account already
  has passwordless sudo — Raspberry Pi OS's own default for its initial
  user, not Debian's or Ubuntu's. Otherwise use password auth, or grant
  NOPASSWD sudo by hand first.

## Where OpenCanary's own log lives

Before generating the config, Initialize decides this per the detected
platform (see above): on a device with raspi-config, a 512&nbsp;MB tmpfs
at `/mnt/tmpfs` (an `/etc/fstab` entry + mounting it, idempotent) — what
the [Honeypot Config tab](Honeypot-Management#-honeypot-config-read-only-root--the-opencanary-module-editor)'s read-only-root toggle
assumes exists, so OpenCanary still has somewhere to write once `/` is
read-only, sparing the SD card that same write. On Debian/Ubuntu instead
— no read-only-root toggle offered at all, see
[Honeypot Management](Honeypot-Management) — a plain persistent path,
`/var/log/opencanary/opencanary.log`, which survives a reboot (a feature
there, not something to work around). Either way, Initialize repoints
OpenCanary's file logger at whichever path it set up, and the honeypot's
own `opencanary_log_path` column (kept in sync by every facts refresh,
not just at Initialize — see `app.ssh.facts`) is what the Logs tab's
"Honeypot" source and the Activity tab's poll actually read. A
correction from a facts refresh resets the stored byte offset too (a
different file's old offset means nothing) and immediately triggers a
canary-log poll — so a honeypot added right after Initialize doesn't sit
with an empty Activity tab until the next scheduled poll happens to
notice; click "Refresh facts" on the Overview tab if you don't want to
wait for the periodic sweep either.

## Modules prepared, not enabled

`opencanaryd --copyconfig` generates `/etc/opencanaryd/opencanary.conf`
(skipped if it already exists — a re-run never clobbers a hand-edited
config). Every module ships **disabled** by default; Initialize never
flips `"<module>.enabled"` to `true`. What it does do, for the two
modules that need real host-OS setup beyond that (every other module is a
self-contained listener, nothing further to prepare):

- **portscan** — Debian 12+ (and Ubuntu, same systemd/journald and
  nftables-backed-`iptables` defaults) dropped file-based kernel logging
  for journald-only; neither works with the module as shipped. Fixed by
  loading rsyslog's
  `imjournal` module (bridges journald back to `/var/log/kern.log`) and
  switching the `iptables` alternative to `iptables-legacy` — see
  [OpenCanary's wiki](https://github.com/thinkst/opencanary/wiki/OpenCanary-Wiki#portscan-not-working-on-debian-12).
- **smb** — Samba is installed and configured with a `full_audit` VFS
  module (`/etc/samba/smb.conf`) logging file access to syslog facility
  `local7`, which rsyslog routes to `/var/log/samba-audit.log` OpenCanary
  tails — see
  [OpenCanary's wiki](https://github.com/thinkst/opencanary/wiki/Opencanary-and-Samba).
  **`smbd`/`nmbd` are left disabled** — prepared, not live; nothing
  listens until an operator deliberately enables both services and the
  `smb` module.

Both modules' config keys (`portscan.iptables_path`, `smb.auditfile`) are
already pointed at the right paths — enabling either module afterward
needs no Terminal-tab edit: once the device is a `Honeypot`, its Config
tab has a full module editor (every module, not just these two — see
[Architecture](Architecture)) that ticks `"<module>.enabled"`,
restarts `opencanary`, and (for Samba) starts `smbd`/`nmbd`.

## What it doesn't do

- **Doesn't create a `Honeypot` row.** Add the device separately
  afterward — once its host key is pinned, events start arriving with no
  further setup (see [Honeypot Management](Honeypot-Management#-how-events-arrive-an-ssh-poll-nothing-pushed)).
- **Doesn't enable any OpenCanary module** — see "Modules prepared, not
  enabled" above and the Config tab's module editor.
