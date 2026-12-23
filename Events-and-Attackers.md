# 📋 Events, attackers and the blocklist

*Every knock on the door, who keeps knocking, and how to stop them at the firewall.*

Nav bar → **Events**. Four tabs: Events, Attackers, Blocklist and
[Ignored sources](Honeypot-Management#-ignored-sources-expected-visitors-that-should-not-raise-alerts).
Everyone sees only the honeypots of their own companies.

## 🎨 What the colours mean

| Colour | Meaning |
|---|---|
| 🔴 Red | **From inside the network.** Nobody inside has a reason to touch a honeypot, so look at these first |
| 🟡 Yellow | **A login attempt, or a service was used** (SSH, FTP, a database, a file share, ...) |
| ⚪ None | **A scan or a bare connection** |

The meaning also shows when you point at a type, and in the API as
`severity` (`internal`, `login`, `scan`). It is worked out from the type
and the address (`app.services.event_severity`), never stored.

## 📋 Events

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/events.png" alt="The Events page" width="90%">
</p>

Quick ranges cover the last hour, 24 hours, 7 days, 30 days or all time; a
typed *From* or *To* wins over them. Filter by company, honeypot, type,
address and country. Links from the [Map](Honeypot-Management#-geoip-and-the-map-page)
and from Attackers also narrow it to a city or a provider. The export
holds what the filters show.

## 🎯 Attackers

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/attackers.png" alt="The Attackers page" width="90%">
</p>

One row per address: where it comes from, what it did, how many events,
honeypots and companies it reached, first and last seen.

- **On several honeypots** and **At several companies** pick out the ones
  that work through a list instead of passing by. With a company selected,
  the second one still counts every company you may see.
- **Providers** below the table names the networks most events came from.
  It needs the [provider database](Honeypot-Management#-geoip-and-the-map-page).
- Country and provider are those of the address's newest event.

## 🧱 The blocklist

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/blocklist.png" alt="The Blocklist page" width="90%">
</p>

A plain text list, one address per line, that a company's firewall
downloads by itself. **Off by default.**

1. Someone with write access to the company switches it on and sets the
   numbers: how many events, on how many honeypots, within how many days
   (5 events, 1 honeypot, 7 days to begin with).
2. **Create the address** shows the secret download address **once**. Making a
   new one stops the old one.
3. Enter it in the firewall as an external block list (FortiGate *External
   Block List*, OPNsense *URL Table* alias, pfSense *URL Table*, MikroTik
   by script).

```mermaid
flowchart LR
    E["Events of the company's honeypots"] --> N{"Enough events, on enough<br/>honeypots, recently?"}
    N -->|no| X["Not listed"]
    N -->|yes| S{"Internal, ignored<br/>or a honeypot?"}
    S -->|yes| X
    S -->|no| L["On the list"] --> F["Firewall downloads it"]
```

**Never on it**

- internal and other non-public addresses;
- [ignored sources](Honeypot-Management#-ignored-sources-expected-visitors-that-should-not-raise-alerts), the company's own and the global ones;
- the addresses the app reaches honeypots at;
- unless you tick *Count port scans and single-packet services too*: addresses known only from port scans and
  one-packet services (TFTP, NTP, SNMP, SIP, LLMNR).

> [!WARNING]
> The sender of a scan can be forged. With that box ticked, somebody
> could get your bank or your DNS server blocked by scanning you in its
> name.

> [!TIP]
> Honeypots that reach the internet through another public address than the
> one the app manages them at: add that address to the ignored sources.

An address leaves the list by itself once it no longer meets the numbers.
The list holds at most 100,000 addresses, the most recent first.

### Sharing between companies

A superadmin can switch on sharing (off by default). Every list then also
carries addresses that reach the same numbers across all honeypots. The
list and its preview say *that* an address was seen elsewhere, never at
which company.

### Security of the address

The address holds a 256-bit token; the database keeps only its hash and the
server's access log hides it. It works from anywhere, including outside the
[networks allowed to sign in](Authentication-RBAC), because a customer's
firewall is not one of them, and it opens nothing but the list. Wrong
tokens are limited to 30 per 5 minutes and address. If you run a reverse
proxy with an access log, treat that log as secret.

## 🔔 Being told

[Notification rules](Notifications#-unusual-activity) can warn about an
attack from inside, a sudden wave of events, and one address on several
honeypots.

## 🌐 In the API

`/api/v1/events`, `/events/attackers`, `/events/providers` and
`/blocklists`: see [REST API](REST-API#-events).
