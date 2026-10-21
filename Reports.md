# Reports

> **Coming in the next beta.** Reports and the staff report are not in 0.1.0-beta.1 yet.

Players report rule breakers with `/report`. Staff see each report on every server, handle them in game or in
the [[Web Panel]], and a Discord channel can get every new report. The panel also shows what each staff
member did (the **staff report**), and can post it to Discord once a week.

## Reporting a player

```
/report <player> <reason>
```

- Everyone can report (`graffbans.report`, given to all players by default; take it away to stop someone).
- The player may be offline, but must have joined before.
- Rules: you cannot report yourself; the reason is 3 to 256 characters; one report per `reports.cooldown`
  (default 1 minute); nobody can report the same player again while their earlier report is still open.
  On a network these rules hold across all servers.
- `reports.enabled: false` turns `/report` off.

Staff with `graffbans.notify.report` see a notice on every server: who reported whom, why, and where.

## Handling reports in game

| Command | |
|---|---|
| `/reports [page]` | Open reports, newest first |
| `/reports claim <id>` | Take a report, so other staff know someone is on it |
| `/reports resolve <id> [note]` | Close it: something was done |
| `/reports reject <id> [note]` | Close it: nothing to do |

All of them need `graffbans.reports`.

**Punishing the reported player closes their open reports by itself**, wherever and however the punishment
was given (in game, in the panel, with a template). The reports are marked as resolved and linked to the
punishment. Reports sent after the punishment stay open.

## Reports in the panel

**Reports** in the menu shows the number of open reports. The list can be filtered: open, resolved, rejected,
all. A report's page shows the other reports about the same player and links to the player's page, where
you can punish them.

Seeing reports needs the `view` ability; claiming and closing them needs `reports` (every default role has
it). If you wrote your own `web.roles`, add `reports` to the roles that should handle reports.

## Discord notices

1. In Discord: the channel's **Edit Channel → Integrations → Webhooks → New Webhook → Copy Webhook URL**.
2. In `config.yml`:
   ```yaml
   discord:
     reports-webhook: "https://discord.com/api/webhooks/..."
   ```
3. `/graffbans reload`.

The server where `/report` is typed sends it (on a network: the proxy). If the panel has a real address
(`web.base-url`), the notice links to the report. Nobody is pinged.

---

## Staff report

**Staff** in the panel menu: what each staff member did in the last day, 7, 30 or 90 days.

| Column | |
|---|---|
| Bans, Mutes, Warnings, Kicks | Punishments they gave |
| Removed | Punishments they removed (also those removed by accepting an appeal) |
| Appeals | Appeal decisions they made |
| Reports | Reports they closed (also by punishing the reported player) |
| Overturned | Their punishments that were later removed or shortened on appeal |
| Last action | When they last did any of these |

The busiest staff member is on top, the console has its own row, and the last row adds everything up.
Punishments imported from LiteBans count too.

Seeing it needs the `staff-report` ability (default: `owner` and `admin`). If you wrote your own
`web.roles`, add `staff-report` where you want it.

### Weekly Discord post

```yaml
discord:
  staff-report-webhook: "https://discord.com/api/webhooks/..."
  staff-report-day: monday      # monday ... sunday
  staff-report-time: "09:00"    # server time zone
```

Every week at that time, the server that runs the panel posts the 7 days before to the channel. It is sent
once per week: a restart does not send it again, and if the server was off at that time, it is sent when it
starts. If Discord does not answer, GraffBans tries again every 10 minutes, at most 3 times.
