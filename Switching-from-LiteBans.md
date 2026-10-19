# Switching from LiteBans

GraffBans can take over a LiteBans setup in one step. Your staff keep typing the commands they know,
and your history, ladders and permissions come along.

## Steps
1. Stop the server and **remove `LiteBans.jar`** from `plugins/` (keep the `plugins/LiteBans` folder).
   On a network do this on every instance.
2. Install GraffBans ([[Installation]]). On a network, point every instance at the shared database first.
3. Start the server and run, on **one** instance (console or in game with `graffbans.import`):
   ```
   /graffbans import litebans --dry-run
   ```
   This reads everything and reports what would be imported, without writing anything.
4. If the numbers look right:
   ```
   /graffbans import litebans
   ```
   It runs in the background; you get a message when it is done. Other servers of the network pick up
   the result by themselves.

GraffBans reads LiteBans' own `config.yml` to find the data: its H2 file or its MySQL / MariaDB
database. If the LiteBans folder is somewhere else, set `import.litebans-folder` in `config.yml`.

## What comes along
| | |
|---|---|
| Bans, IP bans, IP ranges, mutes, warnings, kicks | Active and past, with reasons, staff, dates, server scopes |
| Player and IP history, name history | So `/dupeip`, `/iphistory` and `/namehistory` work from day one |
| `templates.yml` | Converted, including ladders, messages, broadcasts, actions, flags and template groups. Your old ladders continue where they were. The previous GraffBans file is kept as `templates.yml.before-litebans-import` |
| Permissions | `litebans.*` nodes keep working (`compatibility.litebans-permissions`) |
| Staff limits | A LiteBans `durations.limits` section can be pasted into `limits` as it is |

Running the import twice is safe: rows already imported are skipped. Colour codes in old reasons are
removed.

For scale: a live network database with 776 bans, 864 kicks and about 245,000 players was imported in
12 seconds, with every active ban still enforced afterwards.

## What to redo by hand
- **Messages:** move your custom texts into `messages_en.yml` / `messages_tr.yml` ([[Messages]]).
- **Settings** other than staff limits: set them in GraffBans' `config.yml` ([[Configuration]]).

## Familiar commands
The commands, aliases, flags and durations your staff use today work the same way, so nobody needs
retraining. Full lists: [[Commands]], [[Command Syntax]].

## Problems
| Message | Fix |
|---|---|
| Database file is in use | `LiteBans.jar` is still loaded: remove it and restart |
| Database refused the username or password | LiteBans' `config.yml` has credentials that do not work from this machine |
| Could not download the H2 driver | Put `h2-1.4.197.jar` in `plugins/GraffBans/lib/` and try again (LiteBans' own `lib/` folder usually has it) |
| This database type cannot be imported | LiteBans on PostgreSQL is not supported |
