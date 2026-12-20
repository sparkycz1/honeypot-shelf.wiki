# ⏱️ Scheduling

*Patch Tuesday at 3 a.m., every week, without anyone staying up for it.*

The **Scheduling** page runs actions on honeypots on a cron schedule,
plans **maintenance windows**, and shows both on a month **calendar**
together with the update batches that actually ran.

<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/honeypot-shelf/main/docs/screenshots/scheduling-calendar.png" alt="Scheduling calendar with tasks and a maintenance window" width="90%">
</p>

## 📋 Scheduled tasks

A scheduled task is *what* to run, *on which honeypots* and *when*.

| Action | What it does |
|---|---|
| 🔄 **System update** | `apt-get update` + upgrade (full, safe or security-only), then clean-up — with two extra choices below |
| 🔎 **Check for updates** | Just looks; the honeypot list shows what's pending |
| 🔁 **Reboot** / ⏻ **Shut down** | Power actions |
| 💻 **Run command** | A shell command as the honeypot's SSH user — it gets no extra rights for it |
| 🐞 **Force OpenCanary log poll now** / **Force monitoring sample now** | Debugging helpers that run a background sweep right away |

**System update** has two more options:

- **Reboot afterwards: only if the update needs it** — the honeypot is
  rebooted when `/run/reboot-required` exists or a newer kernel was
  installed, and the run waits up to 15 minutes for it to come back.
- **Honeypots: one at a time** — a rolling update: the next honeypot
  starts only after the previous one succeeded and answers again. A
  failure stops the rollout and says why, so one bad package can't take
  down the whole fleet.

### 🎯 Targets and ownership

> [!IMPORTANT]
> **Every task belongs to exactly one company.** "All honeypots" means
> every honeypot *of that company* — never the whole fleet.

A task targets one honeypot, a company, or all of the owning company's
honeypots (including ones added later). Creating or editing a task needs
**read + write** on that company; a read-only member still sees the
company's tasks and their last results.

### 🕐 Time zones and the next-runs preview

Each task has its own IANA time zone (e.g. `Europe/Prague`), and its cron
expression is read there: `0 3 * * *` is 03:00 Prague time in summer and
winter alike. Across a daylight-saving change, a time that doesn't exist
runs at the next valid minute and one that happens twice runs once. New
tasks start in the instance's `TZ`.

> [!NOTE]
> Since 0.87.1 (croniter 7) a field that starts at its maximum followed by
> a step, such as `59/15` or `* * * * 6/1`, means just that one value, as
> in standard cron. Write `*/15` for "every 15 minutes".

> [!IMPORTANT]
> Since 0.87.5 (croniter 8) a few unusual expressions fire exactly as
> written, where they used to fire at other times:
>
> - a day-of-month step with a day of week, such as `0 0 */5 * 1-5`, fires
>   when **either** matches, like any other pair of day fields;
> - an hour range that wraps past midnight keeps its step, so `0 23-3/2 * * *`
>   runs at 23:00, 01:00 and 03:00;
> - `31-L` in the day of month means the 31st only.
>
> Expressions croniter 8 refuses, such as `5,5#3` or month `6-0`, can't
> be saved; a task already stored with one is disabled and logged instead
> of running. Plain schedules like `0 3 * * *` are unchanged.

While you type, the form shows the **next five runs** — in the task's
zone, and in server time when that differs — or says the expression
isn't valid yet.

## 🔧 Maintenance windows

Scheduling → **Maintenance windows** plans work on some honeypots, so
nobody gets paged for an outage you caused on purpose. While a window is
active:

| | |
|---|---|
| 🔕 "Unavailable" / "available again" | always muted for covered honeypots |
| 🚨 New-alert notifications | muted only if *Also mute new-alert notifications* is ticked — an alert is a security signal |
| ⏸️ Scheduled tasks | skip covered honeypots if *Also pause scheduled tasks* is ticked |

Like a task, a window belongs to one company and covers all its honeypots
or a chosen few. Muted notifications are never lost silently — they show
in each user's notification history as *Muted*. Details:
[Notifications → Maintenance windows](Notifications#-maintenance-windows).

## 📅 Calendar

Scheduling → **Calendar** shows one month, Monday first:

- **scheduled tasks** on every day they are due, computed in each
  task's own time zone (more than three runs a day fold into one line
  with a count; disabled tasks are dimmed);
- **maintenance windows** on every day they cover;
- **update batches** on the day they started, with their failure count.

Days are days of the instance's `TZ`. You only see what you may see:
tasks of your companies, windows and batches of honeypots you may write.

## 📦 Update batches

Every update started on several honeypots at once — from the list, a
company or a schedule — becomes an **update batch** (Honeypots → More
actions → Update batches). It shows each honeypot's state, and **Run
again where it failed** retries just the failures with the same settings.
See [Honeypot Management → Updates](Honeypot-Management#-updates-strategies-held-packages-changelogs-rolling-runs).

## 🌐 API

Tasks, maintenance windows, the cron preview and the calendar are all in
the [REST API](REST-API#-scheduling-and-maintenance-windows):
`/api/v1/scheduling`, `/api/v1/scheduling/cron-preview`,
`/api/v1/scheduling/calendar?month=YYYY-MM` and
`/api/v1/maintenance-windows`. Each change is audited
(`scheduled_task.*`, `maintenance_window.*`).
