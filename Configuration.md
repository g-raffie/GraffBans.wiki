# Configuration

`plugins/GraffBans/config.yml`. `/graffbans reload` applies most changes; `server-name`, `database`
and `compatibility` need a restart. A file with a mistake in it changes nothing: the old settings stay
and the console says what is wrong.

The full default file with comments: [config.yml](https://github.com/g-raffie/GraffBans/blob/main/configs/config.yml).

## server-name
The name of this instance. Used for server-scoped punishments (`server:survival`) and shown in history.
On a network each backend's name must match its name in `velocity.toml`. See [[Networks]].

## language
`en` or `tr`. GraffBans uses `messages_<language>.yml` from its folder. See [[Messages]].

## database
| Key | |
|---|---|
| `type` | `h2` (local file, single server), `mysql` or `mariadb` (shared, needed for networks) |
| `host`, `port`, `database`, `username`, `password` | Only for mysql / mariadb |
| `table-prefix` | Prefix of every table, default `gb_`. Change it only before the first start |
| `pool-size` | Maximum connections, default 10 |

With mysql / mariadb, cross-server sync turns on by itself.

## mutes
| Key | |
|---|---|
| `command-blacklist` | Commands a muted player cannot use, e.g. `/msg`, `/r`, `/mail send`. An entry also blocks everything after it (`/msg` blocks `/msg Bob hi`). `[]` blocks none |
| `prevent-bypass` | Also block the same commands with a plugin prefix (`/essentials:msg`) |

## warnings
Automatic consequences for repeated warnings, and how long warnings count.

```yaml
warnings:
  expire-after: 30d
  actions:
    - '3:/kick -s:$silent $player Final warning: $reason'
    - '4+:/tempban -s:$silent $player 1d Reached $count warnings: $list'
  actions-as-console: false
  clear-after-action: false
```

| Key | Default | |
|---|---|---|
| `expire-after` | `permanent` | How long a warning given without a duration counts. `/warn Bob 7d ...` and `duration:permanent` still set their own |
| `actions` | `[]` | `'<count>:<command>'` runs when a warning brings the player to exactly that many warnings in effect; `'<count>+:<command>'` at that many or more |
| `actions-as-console` | `false` | `true`: the console runs the actions. `false`: whoever gave the warning does, with their own permissions |
| `clear-after-action` | `false` | After an action ran, the player's warnings in effect are removed, so counting starts again |

Filled in inside actions: `$player` (name), `$playerUUID`, `$reason` (of this warning), `$list` (reasons of
all warnings in effect), `$count`, `$id`, `$executor`, `$silent` (`true` / `false`; `-s:$silent` keeps a
silent warning's action silent). A command starting with `console:` is always run by the console. The
count includes the new warning; expired and removed warnings do not count. Template actions run after
these.

## appeals
Where and how punished players appeal (the panel must run somewhere). See [[Appeals]].

| Key | Default | |
|---|---|---|
| `enabled` | `false` | Show the appeal address and code on ban screens and mute messages. Turn on on every server |
| `types` | `[ban, mute]` | What can be appealed |
| `retry-after` | `7d` | After a denied appeal, the same punishment can be appealed again after this long |
| `per-hour` | `3` | New appeals one address may send per hour |

## reports
_Next beta._ Player reports, see [[Reports]].

| Key | Default | |
|---|---|---|
| `enabled` | `true` | Allow `/report` |
| `cooldown` | `1m` | A player may send one report per this time |

## discord
| Key | Default | |
|---|---|---|
| `appeals-webhook` | `""` | A Discord channel webhook for appeal notices (new appeal, reply, decision). Only the panel's server sends them |
| `reports-webhook` | `""` | New player reports (next beta). The server where `/report` is typed sends them |
| `staff-report-webhook` | `""` | A weekly staff report (next beta). Only the panel's server sends it |
| `staff-report-day`, `staff-report-time` | `monday`, `"09:00"` | When the weekly staff report is sent (server time zone) |
| `bot.token` | `""` | The Discord bot (next beta, see [[Discord Bot]]). Runs only on the panel's server; a new token needs a restart |
| `bot.appeals-channel`, `bot.reports-channel` | `""` | Channel IDs for appeals and reports with buttons |
| `bot.roles` | `{}` | Discord role ID: abilities (`appeals.decide`, `reports`) |

## web
The built-in panel. See [[Web Panel]] for setup, reverse proxy examples and roles.

| Key | Default | |
|---|---|---|
| `enabled` | `false` | Run the panel on this server (one server only) |
| `bind` | `127.0.0.1` | `0.0.0.0` makes it reachable from outside directly (plain HTTP) |
| `port` | `8150` | |
| `base-url` | `http://localhost:8150` | The address people open; a path in it (`https://site.com/panel`) makes the panel live under that path |
| `trust-proxy-headers` | `false` | `true` only behind a reverse proxy on the same machine |
| `session-length`, `idle-timeout` | `12h`, `1h` | How long a login lasts |
| `public-pages` | `false` | Public ban list at `/bans`, `/mutes`, `/warnings`, `/kicks` |
| `embed-allowed-sites` | `[]` | Sites that may show the public pages in an iframe |
| `roles` | owner, admin, moderator, helper | Panel roles: `rank`, `abilities`, `limits-group`, `require-2fa` |
| `theme` | | `server-name`, `logo`, `accent-color`, `mode`; reloadable |

`/graffbans reload` applies `theme`; the rest of `web` needs a restart.

## security
| Key | Default | |
|---|---|---|
| `hide-ips` | `true` | Only the console sees IP addresses. Players can still use `/dupeip` (they see the accounts) |
| `iphistory-console-only` | `true` | Only the console can use `/iphistory` |

## login
| Key | Default | |
|---|---|---|
| `allow-on-database-error` | `true` | If the database cannot be reached when a player joins: `true` lets them in, `false` keeps everyone out until it is back |
| `banned-player-servers` | `[]` | Servers that players with a network-wide ban may still join, e.g. a lobby. See [[Networks]] |

## import
`litebans-folder`: where the LiteBans folder is for `/graffbans import litebans`. Empty means
`plugins/LiteBans`. See [[Switching from LiteBans]].

## compatibility
`litebans-permissions` (default `true`): LiteBans permission nodes also work, so a server switching
over keeps its permission setup. See [[Permissions]].

## limits
Rank limits and cooldowns for staff. See [[Staff Limits]].

## notify
Staff notices, sent to every server of a network.

| Key | Default | Seen with |
|---|---|---|
| `banned-join` | `true` | `graffbans.notify.banned-join`: a banned player tried to join |
| `muted-chat` | `true` | `graffbans.notify.muted-chat`: a muted player tried to chat or use a blocked command (the message is shown) |
| `alts-on-join` | `true` | `graffbans.notify.alts`: someone joined from the same IP as a banned account |
| `throttle` | `10m` | The same player triggers the same notice at most once per this time |

Players with `graffbans.exempt.alts` never trigger the alt notice.

## Other files
- `templates.yml`: punishment ladders, see [[Templates]]
- `messages_en.yml`, `messages_tr.yml`: every text, see [[Messages]]
