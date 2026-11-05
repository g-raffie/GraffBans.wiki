# Commands

`<player>` may also be a UUID. Commands that remove or look up a punishment also take its number
(`123` or `#123`). Durations, flags and scopes are explained in [[Command Syntax]]; the permission for
each command is `graffbans.<command>` (see [[Permissions]]).

Players without a command's permission see "Unknown command".

## Punishing

| Command | |
|---|---|
| `/ban <player> [duration\|template] [reason]` | Ban, permanently or for a time |
| `/tempban <player> <duration\|template> [reason]` | Timed ban |
| `/ipban <player\|ip> [duration\|template] [reason]` | Ban an IP, or a player's IP; ranges like `192.168.1.*`. Aliases `/banip`, `/ban-ip` |
| `/tempipban <player\|ip> <duration\|template> [reason]` | Timed IP ban. Aliases `/tempbanip`, `/iptempban` |
| `/mute <player> [duration\|template] [reason]` | Mute |
| `/tempmute <player> <duration\|template> [reason]` | Timed mute |
| `/ipmute <player\|ip> [duration\|template] [reason]` | IP mute. Alias `/muteip` |
| `/tempipmute <player\|ip> <duration\|template> [reason]` | Timed IP mute. Aliases `/tempmuteip`, `/iptempmute` |
| `/warn <player> [duration] [reason]` | Warn. Offline players see it when they next join. A warning with a duration stops counting when it ends |
| `/kick <player> [reason]` | Kick |

Using a template: put its name where the duration goes, e.g. `/ban Steve hacking`. See [[Templates]].

## Removing

| Command | |
|---|---|
| `/unban <player\|ip\|#id> [reason]` | Remove a ban: every scope, or only `server:<name>` |
| `/unmute <player\|ip\|#id> [reason]` | Remove a mute |
| `/unwarn <player\|#id> [reason]` | Remove the newest warning, or the given one |
| `/staffrollback <staff\|console> [duration]` | Remove every ban, mute and warning a staff member gave that is still in effect; with a duration only the recent ones. Without one, GraffBans shows the count and waits for `/staffrollback <staff> confirm` (30 s) |
| `/prunehistory <player> [duration]` | Delete a player's finished punishments (expired, removed, kicks) from history. All time needs `confirm` |

Add `-d` to `/unban`, `/unmute` or `/unwarn` to delete the punishment from history instead of only
ending it.

## Looking things up

| Command | |
|---|---|
| `/history <player> [bans\|mutes\|warnings\|kicks] [page]` | What a player received. Alias `/hist` |
| `/staffhistory <staff\|console> [type] [page]` | What a staff member gave. Alias `/staffhist` |
| `/warnings [player] [page]` | Your own warnings, or another player's |
| `/checkban <player\|ip\|#id>` | The ban in effect right now (every scope, IP bans included) |
| `/checkmute <player\|ip\|#id>` | The mute in effect right now |
| `/checkwarn <player\|#id>` | Warnings in effect |
| `/banlist [page]`, `/mutelist [page]`, `/warnlist [page]` | Newest punishments |

## Alts and IPs

| Command | |
|---|---|
| `/dupeip <player\|ip>` | Accounts that joined from the same IP, banned ones marked. Aliases `/alts`, `/checkalts` |
| `/ipreport [page]` | Online players who share their IP with other accounts |
| `/iphistory <player> [page]` | IPs a player joined from (console only by default) |
| `/namehistory <player>` | Names a player has joined with |
| `/lastuuid <name>` | UUID of the player who last used that name |

## Reports

_Coming in the next beta._ See [[Reports]].

| Command | |
|---|---|
| `/report <player> <reason>` | Report a player to staff (everyone) |
| `/reports [page]` | Open reports |
| `/reports claim|resolve|reject <id> [note]` | Take a report, or close it |

## Lockdown

| Command | |
|---|---|
| `/lockdown <reason> [server:<name>]` | Nobody without `graffbans.lockdown.bypass` can join. Default: this server, or the whole network when typed on the proxy |
| `/lockdown end [server:<name>]` | End it |
| `/lockdown` | Show what is locked |

A lockdown stays on after a restart. Players already online are not kicked.

## Administration: `/graffbans`

| Command | |
|---|---|
| `/graffbans reload` | Reload `config.yml`, messages and templates on this server |
| `/graffbans info` | Version, database and server details |
| `/graffbans servers` | Instances connected to the shared database |
| `/graffbans broadcast <text> [broadcast-type:<type>]` | Announce to the whole network (`&` colour codes, `\n` for a new line) |
| `/graffbans allow add\|check\|remove <player>` | Let a player join although their IP is banned on another account (shared households, schools) |
| `/graffbans unlink <player>` | Forget a player's IPs so `/dupeip` no longer links them |
| `/graffbans add-login <name> <uuid> <ip>` | Record a join by hand |
| `/graffbans import litebans [--dry-run]` | See [[Switching from LiteBans]] |
| `/graffbans import advancedban\|essentials\|vanilla [--dry-run]` | See [[Switching from Other Plugins]] |
| `/graffbans web register [player role]` | A one-time panel setup link; see [[Web Panel]] |
| `/graffbans web disable\|enable <player>`, `/graffbans web list` | Manage panel accounts |
| `/graffbans import h2 [--dry-run]` | Copy the built-in H2 database into MariaDB / MySQL after switching to it (see [[Installation]]) |
| `/graffbans reset-templates` | Start every template ladder from zero (console, needs `confirm`) |
| `/graffbans reset-database [server:<s>] [mode:delete\|deactivate\|prune] [exclude:<type>]` | Clear punishments (console, needs `confirm`) |
