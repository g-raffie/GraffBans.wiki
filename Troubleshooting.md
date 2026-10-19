# Troubleshooting

## Every player shows up as an alt of everyone / an IP ban hits everybody
The backends see the proxy's IP instead of the players' real IPs. Turn on player info forwarding:
in `velocity.toml` set `player-info-forwarding-mode = "modern"`, and on each Paper backend enable
Velocity support in `config/paper-global.yml` (`proxies.velocity.enabled: true` with the same secret).
Check with `/dupeip <player>`: it should list only that player's own accounts.

## Punishments do not reach other servers
- Every instance must use the **same** `database` settings (and the same `table-prefix`). H2 cannot be
  shared: networks need MariaDB / MySQL.
- `/graffbans servers` must list all instances.
- Server clocks should be synchronised (NTP); timed punishments end by the clock.
- Each backend's `server-name` must match its `velocity.toml` name, or `server:<name>` punishments
  will not match it.

## Muted players can still talk on a network
Mutes are enforced on the backends. Install GraffBans on every backend, not only on the proxy.

## Someone dodges a mute with a private message
Add that plugin's commands to `mutes.command-blacklist` in `config.yml` and run `/graffbans reload`.

## /graffbans import h2 refuses to run
| Message | Fix |
|---|---|
| GraffBans still uses its H2 file | Set `database.type` to `mysql` or `mariadb` in `config.yml` and restart first |
| H2 file was not found | `plugins/GraffBans/database.mv.db` is missing; put the old file back there |
| The new database already has punishments | Copy into an empty database, or clear it there with `/graffbans reset-database` first |

## Web panel
| Problem | Fix |
|---|---|
| `The web panel could not start ... is the port in use?` | Another program uses `web.port`; pick another port |
| Setup links or appeal links point to `localhost` | Set `web.base-url` to the address people open, then restart |
| The panel opens but its links lead to the wrong place | Under a path (`https://site.com/panel`) the proxy must pass the path on unchanged; see [[Web Panel]] |
| "This connection is not encrypted" on the login page | Put the panel behind HTTPS (Caddy, Nginx or Cloudflare Tunnel, see [[Web Panel]]) |
| Every visitor seems to come from `127.0.0.1` (rate limits hit everyone) | Behind a proxy on the same machine, set `web.trust-proxy-headers: true` |
| "The form expired" | The page was open too long or the server restarted; reload it and send again |
| Two-step codes are always wrong | The phone's clock is off; turn on automatic time. Lost the phone: a new `/graffbans web register` link resets it |
| Ban screens show no appeal line | `appeals.enabled: true` on every server, and `<appeal>` in your `ban-screen` / `muted` messages |
| No Discord notices | `discord.appeals-webhook` on the server that runs the panel; the console logs Discord's answer if it refuses |

## "Unknown command" for a staff member
Paper shows that when the player lacks the command's permission. Check `graffbans.<command>`
([[Permissions]]).

## Players cannot join while the database is down
That is `login.allow-on-database-error: false`. With `true` (default) players are let in while the
database is unreachable, and bans apply again as soon as it is back.

## Database errors at start-up
| Error | Fix |
|---|---|
| Access denied | Wrong `username` / `password`, or the user may not connect from this host |
| Unknown database | Create the database named in `database.database` first |
| Communications link failure / connection refused | Wrong `host` / `port`, database not running, or a firewall in between |
| Too many connections | Lower `pool-size`, or raise the database's `max_connections` (each instance uses up to `pool-size`) |

## A setting or message change does nothing
Run `/graffbans reload` on that server (reload only affects the server it runs on). `server-name`,
`database` and `compatibility` need a restart. If a file has a mistake, the reload keeps the old
contents and the console names the problem.

## Templates are missing
A broken template is skipped with a console warning; fix it and `/graffbans reload`. On a network every
server needs the same `templates.yml`.
