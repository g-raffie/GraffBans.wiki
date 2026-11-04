# Networks

## Layout
On a Velocity network GraffBans runs on the **proxy and every backend**, all connected to **one
MariaDB / MySQL database**. Setup steps are on [[Installation]].

| | Proxy | Backends |
|---|---|---|
| Ban check at network login | ✔ | |
| Server ban check when switching servers | ✔ | |
| Mutes and muted-command list | | ✔ |
| Commands | ✔ (typed on the proxy) | ✔ (typed on that server) |
| Announcements and kicks | ✔ | only when no proxy runs GraffBans |

Mutes are enforced on the backends because modern Minecraft chat is signed: a proxy cannot cancel a
signed message without disconnecting the player.

## Offline-mode networks (AuthMe)
On an offline-mode (cracked) network anyone can join with a staff member's name. The login plugin
(AuthMe, nLogin...) usually runs on a backend, so it never sees commands that the proxy handles: without
protection, such a player could use `/ban` before typing the password. Set one of these in the
**proxy's** `config.yml`:

```yaml
proxy:
  # Your login servers (names from velocity.toml). While a player is on one of them, their GraffBans
  # commands are passed on to that server, where the login plugin blocks them until they log in.
  auth-servers: [auth]
  # Or: the proxy runs no GraffBans command for players at all. Commands then only work on backends
  # that run GraffBans. The safest choice.
  commands: true
```

`auth-servers` is only safe if players cannot leave the login server before logging in (the usual
AuthMe setup). The proxy console can always use every command, and bans are still checked when players
join or switch servers. If the proxy is in offline mode and neither is set, GraffBans prints a warning
at startup. Both settings are re-read by `/graffbans reload`. Online-mode (premium) networks need neither.

A GraffBans command a player may not use on the proxy (on a login server, with `commands: false`, or
because the permission is only given on the backend) is passed on to the backend they are on.

## Sync
Every instance writes what it does (punish, unpunish, change, delete, notices) to the shared database
and reads the others' events every second. A ban on one server reaches the whole network within about
two seconds. Nothing else is needed: no Redis, no plugin messaging, no extra port.

While a proxy is online, backends leave kicks, messages and announcements to it, so nothing is shown
twice. If the proxy goes away, the backends take over within about 90 seconds.

`/graffbans servers` lists every connected instance.

## Server scopes
A punishment is network-wide unless you give it a scope.

| You type | Applies to |
|---|---|
| (nothing), `-g`, `server:global`, `server:all`, `server:*` | Every server |
| `server:survival` | Only the server named `survival` |
| `server:local`, `server:this` | The server you typed it on |

A backend's name is its `server-name` in GraffBans' `config.yml`, which must match its name in
`velocity.toml`.

- When a player is banned from the server they are on, they are moved to another server from
  Velocity's `try` list; only if there is none are they disconnected.
- A banned player trying to switch to that server is refused with `banned-from-server`.
- A server ban and a network ban are separate; both apply. `/unban Steve` removes every scope,
  `/unban Steve server:survival` only that one.
- Scopes also work in template `flags` and with `/lockdown`.

## A lobby for banned players
With `login.banned-player-servers` in `config.yml` (use the same list on the proxy and every backend),
players with a network-wide ban are not turned away:

```yaml
login:
  banned-player-servers: [lobby]
```

- Joining the network, they are sent to the first listed server and told why they are banned.
- They cannot switch to any other server.
- Banned while online, they are moved to that server instead of being disconnected.
- A ban only for that server (`server:lobby`) still keeps them out completely.

On a single server without a proxy, put the server's own `server-name` in the list to let banned players
in there.

## Lockdown on a network
`/lockdown <reason>` typed on the proxy locks the whole network; `server:<name>` locks one server.
Lockdowns are stored in the database, so they hold on every instance and after restarts.
