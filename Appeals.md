# Appeals

Banned and muted players can appeal in the [[Web Panel]]. Staff answer them there, and a Discord channel can
get a notice for every new appeal, reply and decision.

> Part of the open beta (free while the beta lasts).

## How it works for the player

Every ban and mute gets an **appeal code**, e.g. `K7Q2MX9P`. Only the punished player sees it: on the ban
screen, in the mute message and (on a network with a lobby for banned players) when they arrive there.
That is the proof they own the account: nobody else can appeal in their name.

1. The ban screen says: *Appeal at https://panel.myserver.com/appeal with code K7Q2MX9P*.
2. On that page they type the code and see their punishment.
3. They write why it should be removed or shortened (50 to 4000 characters) and may leave a Discord name or
   e-mail.
4. They get a private link to follow the appeal: they read staff answers there and can answer back.
5. When staff decide, the page shows the result.

## How it works for staff

**Appeals** in the panel menu shows the number of open appeals. Each appeal shows the punishment, the
conversation and, for staff who may decide, three choices:

| Decision | What happens |
|---|---|
| **Accept** | The punishment is removed (reason: "Appeal #12 accepted") |
| **Reduce** | The punishment gets a new, shorter duration from now |
| **Deny** | The punishment stays. The same punishment can be appealed again after `retry-after` |

An optional note to the player goes into the conversation. Accept and reduce run the normal `/unban` and
`/ban -m` commands as the staff member, so their permissions and rank limits apply.

Who may do what (panel roles, see [[Web Panel]]): `appeals.reply` answers, `appeals.decide` decides.
By default helpers answer, moderators and up decide.

## Turning it on

The panel must run somewhere (`web.enabled` on one server) with the right `web.base-url`. Then, **on every
server**:
```yaml
appeals:
  enabled: true          # show the appeal address and code to punished players
  types: [ban, mute]     # what can be appealed
  retry-after: 7d        # after a denial
  per-hour: 3            # new appeals per address per hour
```
`/graffbans reload` applies it.

The line comes from `appeal-line` in the messages file and appears where `<appeal>` stands in `ban-screen`,
`banned-lobby` and `muted`. If you changed those messages before, add `<appeal>` to yours. `<appeal_url>` and
`<appeal_code>` can also be used on their own.

Older punishments and ones imported from LiteBans get their code the first time the player sees them.

## Discord notices

1. In Discord: the channel's **Edit Channel → Integrations → Webhooks → New Webhook → Copy Webhook URL**.
2. In `config.yml` of the server that runs the panel:
   ```yaml
   discord:
     appeals-webhook: "https://discord.com/api/webhooks/..."
   ```
3. `/graffbans reload`.

The channel then gets:
- **New appeal**: player, punishment, reason, time left, the appeal text, contact;
- **Player answered**: their message;
- **Decision**: accepted / reduced / denied, by whom, and the note.

Each notice links to the appeal in the panel. Mentions are always off, so a player writing `@everyone` in an
appeal pings nobody. The texts are in the messages file (`discord:` section).

From the next beta, the [[Discord Bot]] can post appeals with **Accept** and **Deny** buttons instead.

## Rules that protect you

- One open appeal per punishment.
- Codes cannot be guessed quickly (10 tries per minute per address).
- At most `per-hour` new appeals per address.
- Deleting a punishment (`-d`, `/prunehistory`, `reset-database`) deletes its appeals too.
