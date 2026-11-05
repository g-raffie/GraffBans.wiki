# Switching from other plugins

Besides [[Switching from LiteBans]], GraffBans imports from AdvancedBan, Essentials and the server's own ban
lists. Every import:

- runs from the console (or with `graffbans.import`) on a Paper server with GraffBans installed;
- takes `--dry-run` to show what it would add without writing anything;
- is safe to run again: only rows not imported before are added;
- refreshes the mutes of online players when it is done.

Back up GraffBans' database first. Remove the old plugin afterwards, so two plugins do not punish at once.

## AdvancedBan

```
/graffbans import advancedban --dry-run
/graffbans import advancedban
```

GraffBans reads `plugins/AdvancedBan/config.yml`:

- `UseMySQL: false` (default): AdvancedBan's file `plugins/AdvancedBan/data/storage.*` is copied and the copy is
  read; AdvancedBan's own file is never changed. The first import downloads the HSQLDB driver
  (`hsqldb-2.4.0.jar`, from Maven Central, checksum checked) into `plugins/GraffBans/lib/`. Without internet
  access, put that file there yourself.
- `UseMySQL: true`: the database in `plugins/AdvancedBan/MySQL.yml`. It must be reachable from this server.

Imported: bans, temporary bans, IP bans, mutes, warnings and kicks, with their whole history; the ones still
in effect stay in effect. Player names found in AdvancedBan are added, so `/history <name>` works for them.

Not imported: notes (GraffBans has no notes), layouts and warn actions (set those up as GraffBans
[[Templates]] and `warnings.actions`), and who removed a punishment (AdvancedBan does not keep that). If
AdvancedBan's UUID fetcher was turned off, a punishment is matched to a player GraffBans already knows by name;
the others are skipped and counted.

## Essentials

```
/graffbans import essentials --dry-run
/graffbans import essentials
```

Reads the server's ban lists (see below; Essentials keeps its bans there) and every
`plugins/Essentials/userdata/<uuid>.yml`: player names, last IPs, first and last login, and mutes with their
reason and end. Essentials does not record who muted a player or when, so imported mutes show **Console** and
the day of the import. Very old userdata files named after the player instead of a UUID are skipped.

## Vanilla ban lists

```
/graffbans import vanilla --dry-run
/graffbans import vanilla
```

Reads `banned-players.json` and `banned-ips.json` in the server folder: reason, date, end and who banned.
Use this after `/ban` from the server itself or from a plugin that writes to those lists.
