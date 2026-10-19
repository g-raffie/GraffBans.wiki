# Command Syntax

## Targets
| You type | Means |
|---|---|
| `Steve` | A player by name |
| `069a79f4-44e9-4726-a5be-fca90e38aaf5` (or without dashes) | A player by UUID, also one who never joined |
| `192.168.1.20` | An IP address (IP commands) |
| `192.168.1.*`, `10.0.*` | An IP range (needs `graffbans.ipban.wildcard` / `graffbans.ipmute.wildcard`) |
| `123` or `#123` | A punishment number, on `/unban`, `/unmute`, `/unwarn`, `/check*` and with `-m` |

Every punishment has a number, shown on the ban screen and in history. A bare number that is not a
punishment number is treated as a player name.

## Durations
| Unit | Example |
|---|---|
| seconds | `30s` |
| minutes | `10m` |
| hours | `2h`, `1.5h` |
| days | `7d`, `5 days` |
| weeks | `2w` |
| months | `1mo` |
| years | `1y` |

`/ban` and `/mute` without a duration are permanent; `/tempban` and `/tempmute` need one.
`duration:permanent` makes a punishment permanent anywhere a duration is allowed.

## Flags
Flags may stand anywhere, also before the player: `/ban -s Steve 7d Griefing`.

| Flag | Effect | Permission |
|---|---|---|
| `-s` | Silent: only staff with `graffbans.notify.silent` see the announcement | |
| `-S` | Extra silent: only the console sees it | `graffbans.extrasilent` |
| `-p` | Public: announce normally even if a template makes it silent | |
| `-I` | Punish the player's IP instead of the account | |
| `-g`, `server:global` | Network-wide | |
| `server:<name>`, `server:local` | Only on that server / on this server. See [[Networks]] | |
| `-m`, `--modify` | Change an existing punishment: `/ban -m Steve 30d New reason`, or by number `/ban -m #123 30d` | `graffbans.modify` (`.own` for your own) |
| `-d`, `--delete` | With `/unban`, `/unmute`, `/unwarn`: delete instead of end | `graffbans.delete` (`.own`) |
| `-N` | Replace an existing ban/mute only if the new one is longer | `graffbans.override` |
| `--hide` | Announce nothing at all | `graffbans.admin` |
| `--skip` | Record the ban but do not kick the player now | `graffbans.admin` |
| `--server-origin=<name>` | Record a different origin server | `graffbans.admin` |
| `--sender=<name>`, `--sender-uuid=<uuid>` | Issue it in someone else's name | console only |
| `--` | Everything after this is the reason, even words that look like flags | |

An unknown `--flag` is refused instead of ending up in the reason.

## Replacing a punishment
If a player already has a ban (or mute) in the same scope, a new one is refused and the existing one is
shown. Staff with `graffbans.override` replace it instead; with `-N` only when the new one lasts longer.
A server ban and a network ban are separate and both apply.

## Exempt players
Players with `graffbans.exempt` (or `graffbans.exempt.ban` / `.mute` / `.warn` / `.kick`) cannot be
punished by other players while online; the console still can, and so can staff with
`graffbans.exempt.bypass`.
