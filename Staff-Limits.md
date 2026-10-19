# Staff Limits

The `limits` section of `config.yml` decides how far each staff rank may go.

```yaml
limits:
  groups:
    moderator:
      permission: graffbans.group.moderator
      tempban: 30d
      tempmute: 30d
    helper:
      permission: graffbans.group.helper
      tempban: 15d
      tempmute: 7d
      require-template: true     # helpers may only punish with templates
    other:
      permission: none           # everyone else with punish permissions
      tempban: 7d
      tempmute: 1d
      cooldown-ban: 20s
      cooldown-mute: 20s
  reduce-to-limit: true
  console-cooldown: 1s
```

A staff member belongs to every group whose `permission` they have; `none` means everyone.

| Key | | When in several groups |
|---|---|---|
| `tempban`, `tempmute` | Longest timed ban / mute | the highest applies |
| `cooldown-ban`, `-mute`, `-warn`, `-kick` | Time between two punishments of that kind, for the staff member and for the target (default 5s) | the lowest applies |
| `cooldown-redo` | How soon after an unban / unmute the same player may be banned / muted again (default 1s) | the lowest applies |
| `require-template` | Only template punishments allowed | |

- **`reduce-to-limit`**: `true` cuts a longer duration down to the limit, `false` refuses it.
- **`console-cooldown`**: protects a player from being punished twice by the console within this time
  (e.g. two anti-cheat plugins reacting at once).
- Permanent punishments are not limited here: they need the `/ban` or `/mute` permission. Templates
  are not limited either; use `require-template` to allow only templates.
- Cooldowns are checked in the database, so they hold across a whole network.
- `graffbans.group.unlimited` skips duration limits and `require-template`;
  `graffbans.cooldown.bypass` (or `.ban`, `.mute`, `.warn`, `.kick`) skips cooldowns. Operators have both.
- Your own `groups` replace the example groups entirely. `groups: {}` turns limits off.

Durations accept the short form (`7d`) and words (`15 days`, `1 month`).
