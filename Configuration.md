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

## security
| Key | Default | |
|---|---|---|
| `hide-ips` | `true` | Only the console sees IP addresses. Players can still use `/dupeip` (they see the accounts) |
| `iphistory-console-only` | `true` | Only the console can use `/iphistory` |

## login
| Key | Default | |
|---|---|---|
| `allow-on-database-error` | `true` | If the database cannot be reached when a player joins: `true` lets them in, `false` keeps everyone out until it is back |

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
