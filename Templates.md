# Templates

A template is a named punishment with a **ladder**: each repeat offence moves the player one step up.
Templates live in `plugins/GraffBans/templates.yml` and reload with `/graffbans reload`. Every server
of a network needs the same file.

```
/ban Steve hacking            first time: 1 day · second: 7 days · third: 30 days · then permanent
/mute Alex spam Flooding chat a reason typed after the template replaces its default reason
```

The template name goes where the duration would go. It works with `/ban`, `/tempban`, `/ipban`,
`/mute`, `/ipmute`, `/warn` and `/kick`, for templates of the matching type.

## Example

```yaml
hacking:
  type: ban
  reason: "Cheating"
  ladder: [1d, 7d, 30d, permanent]
  expire-ladder: 180d          # offences older than 180 days no longer count

spam:
  type: mute
  reason: "Spam"
  ladder:
    - 30m
    - 2h
    - {duration: 1d, reason: "Spam (third time)"}
    - 7d
```

## Options
Each option can be set for the whole template or, inside a `{...}` step, for one step only.

| Option | |
|---|---|
| `type` | `ban`, `mute`, `warn` or `kick` |
| `reason` | Used when the staff member gives none |
| `ladder` | One step per offence; the last one repeats. A step is a duration (`30m`, `7d`, `6 hours`, `1 month`), `permanent`, `-` (nothing of its own) or a map of options |
| `duration` | For templates without a ladder, or steps without their own duration |
| `expire-ladder` | Older offences stop counting, e.g. `90d`. Without it they always count |
| `ip` | `true` = punish the player's IP |
| `permission` | Needed to use the template, and to remove or change punishments made with it |
| `message` | What the punished player sees (ban screen, kick screen, mute or warning text) |
| `broadcast` | The announcement for this template |
| `flags` | Flags applied as if typed, e.g. `["-s", "server:survival"]`; no permission needed for them |
| `actions` | Commands run afterwards, by the staff member, or by the console with `console:` in front |

`message` and `broadcast` are MiniMessage and may use `<reason>`, `<duration>`, `<operator>`, `<id>`
and `<target>`. `actions` may use `$playerName`, `$playerUUID`, `$id`, `$reason` and `$executor`.

```yaml
xray:
  type: ban
  ladder:
    - {duration: 3d, message: "<red>X-ray is not allowed.</red> <gray>Back in <duration>.</gray>"}
    - {duration: 14d, actions: ["console:broadcast $playerName was caught using X-ray again"]}
    - permanent
```

## What counts as an earlier offence
Every earlier punishment with the template counts, also expired and removed ones, until
`expire-ladder` makes it too old. Warnings count only while they are in effect. `/staffrollback`,
`/unban -d`, `/prunehistory` and `/graffbans reset-templates` take punishments off the ladder.

## Template groups
Several templates can share one ladder with weights. Each earlier punishment with a template in
`weights` adds its weight; the sum, rounded down, is the step. When the group reaches a new step, that
step's actions run.

```yaml
template-groups:
  chat:
    type: mute
    weights: {spam: 0.5, toxicity: 1}
    ladder:
      - '-'
      - '-'
      - {actions: ["console:ban $playerName 1d Repeated chat offences"]}
    expire-ladder: 90d
```

## Mistakes in the file
A template with an error is skipped and the console says why; the others keep working. A file that is
not valid YAML stops start-up (or, on `/graffbans reload`, keeps the old templates).
