# Installation

## Requirements
- Paper 1.20.6 or newer, and/or Velocity 3.5+ / 4.x
- Java 21 or newer (Paper 26.x and Velocity 4.x need Java 25 themselves)
- For a network: one MariaDB 10.6+ or MySQL 8 database that every server can reach

## A single Paper server
1. Put `GraffBans.jar` in `plugins/`.
2. Start the server. `plugins/GraffBans/` now holds `config.yml`, `messages_en.yml`,
   `messages_tr.yml` and `templates.yml`.
3. In `config.yml` pick your `language` (`en` or `tr`). The built-in H2 database needs no setup.
4. Restart.

## Moving a single server to MariaDB / MySQL later
Started on H2 and now joining a network? Your punishments come along:
1. Set `database` in `config.yml` to the new MariaDB / MySQL database and restart.
2. Run `/graffbans import h2 --dry-run` to see what would be copied, then `/graffbans import h2`.

Everything moves over: punishments (with the same numbers), players, IP and name history, lockdowns and
allowed players. Players who joined after the switch keep their new data. The new database must not have
punishments yet. The old `database.mv.db` file stays in place; delete it once all looks right.

## A Velocity network
GraffBans goes on the **proxy and on every backend server**, all with the **same database**.

| Instance | Does what |
|---|---|
| Proxy | Checks bans when a player joins the network, kicks network-wide, runs every command typed on the proxy |
| Backends | Enforce mutes and the muted-command list (modern signed chat can only be blocked on the backend) |

Steps:
1. Create a database, e.g. `graffbans`, and a user that may create tables in it.
2. Put `GraffBans.jar` in `plugins/` on the proxy and on each backend.
3. Start everything once, then edit each `config.yml`:
   ```yaml
   server-name: survival      # backends: exactly the name used in velocity.toml
                              # proxy: anything, e.g. "proxy"
   database:
     type: mariadb            # or mysql
     host: 10.0.0.5
     port: 3306
     database: graffbans
     username: graffbans
     password: "secret"
   ```
4. Restart everything. `/graffbans servers` lists the instances that are connected.

Make sure your backends receive real player IPs (Velocity `player-info-forwarding-mode = "modern"`
and the matching Paper setting); otherwise IP bans and alt checks see the proxy's address for every
player. See [[Troubleshooting]].

## Updating
Replace the jar and restart. Database changes are applied automatically at start-up, also when several
servers start at the same time.

## Next
- [[Configuration]]
- [[Switching from LiteBans]] if you are coming from LiteBans
