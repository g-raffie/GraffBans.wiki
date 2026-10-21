# Permissions

`graffbans.*` grants everything (operators have it by default).

## Commands
Each command needs `graffbans.<command>`:

`graffbans.ban`, `.tempban`, `.ipban` (also `/tempipban`), `.mute`, `.tempmute`, `.ipmute` (also
`/tempipmute`), `.warn`, `.kick`, `.unban`, `.unmute`, `.unwarn`, `.history`, `.staffhistory`,
`.iphistory`, `.warnings`, `.dupeip`, `.ipreport`, `.lastuuid`, `.namehistory`, `.staffrollback`,
`.prunehistory`, `.checkban`, `.checkmute`, `.checkwarn`, `.banlist`, `.mutelist`, `.warnlist`, `.lockdown`.

`/graffbans`: `graffbans.reload`, `graffbans.import`, `graffbans.allow`, `graffbans.unlink`,
`graffbans.broadcast`, `graffbans.admin` (info, servers, add-login, reset commands).

## Extra abilities

| Permission | Default | Allows |
|---|---|---|
| `graffbans.unban.own`, `.unmute.own`, `.unwarn.own` | op | Remove only punishments you gave |
| `graffbans.modify`, `graffbans.modify.own` | op | `-m` on any / your own punishments |
| `graffbans.delete`, `graffbans.delete.own` | op | `-d` on any / your own punishments |
| `graffbans.override` | op | Replace a ban or mute already in effect |
| `graffbans.ipban.wildcard`, `graffbans.ipmute.wildcard` | op | IP ranges like `192.168.1.*` |
| `graffbans.extrasilent` | op | `-S` |
| `graffbans.admin` | op | `--hide`, `--skip`, `--server-origin` |
| `graffbans.warnings` | everyone | See your own warnings with `/warnings` |
| `graffbans.warnings.others` | op | See other players' warnings |
| `graffbans.report` | everyone | `/report` (next beta) |
| `graffbans.reports` | op | `/reports`: list, claim and close reports (next beta) |

## Notices

| Permission | Default | Sees |
|---|---|---|
| `graffbans.notify.silent` | op | Silent (`-s`) punishments |
| `graffbans.notify.banned-join` | op | A banned player tried to join |
| `graffbans.notify.muted-chat` | op | A muted player tried to chat |
| `graffbans.notify.alts` | op | A player joined from a banned account's IP |
| `graffbans.notify.report` | op | A new player report (next beta) |
| `graffbans.notify.broadcast` | everyone | `/graffbans broadcast` messages |

## Protection and bypasses

| Permission | Default | |
|---|---|---|
| `graffbans.exempt` | nobody | Cannot be punished by other players (the console still can) |
| `graffbans.exempt.ban`, `.mute`, `.warn`, `.kick` | nobody | The same for one type |
| `graffbans.exempt.bypass[.type]` | op | Punish exempt players anyway |
| `graffbans.exempt.alts` | nobody | Never trigger the alt notice |
| `graffbans.lockdown.bypass` | op | Join during a lockdown |
| `graffbans.group.<name>` | | Member of a staff group from `limits` (see [[Staff Limits]]) |
| `graffbans.group.unlimited` | op | No duration limits or template requirement |
| `graffbans.cooldown.bypass[.ban\|.mute\|.warn\|.kick]` | op | No cooldowns |

Templates can require their own permission (see [[Templates]]).

## Web panel
| Permission | Default | |
|---|---|---|
| `graffbans.web` | op | `/graffbans web register` for yourself |
| `graffbans.web.<role>` | op for `owner`, else nobody | Your panel role (the highest one you have counts), e.g. `graffbans.web.moderator` |
| `graffbans.web.manage` | op | Setup links for others, turning accounts off and on, listing them |

What someone may do inside the panel comes from their role's abilities (`config.yml` → `web.roles`), see
[[Web Panel]].

## Coming from LiteBans
While `compatibility.litebans-permissions` is `true` (default), each `litebans.*` node also grants the
matching GraffBans node (`litebans.ban` → `graffbans.ban`, `litebans.unban.own` → `graffbans.unban.own`,
`litebans.admin` → import, reload and admin). Your permission setup keeps working after the switch.
See [[Switching from LiteBans]].
