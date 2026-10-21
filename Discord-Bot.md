# Discord Bot

> **Coming in the next beta.** The bot is not in 0.1.0-beta.1 yet.

With the GraffBans bot, new appeals and reports arrive in Discord **with buttons**: staff accept or deny an
appeal, or claim and close a report, without opening the panel. The bot is built into GraffBans; there is
nothing else to install or host. Without a bot, the [webhooks](Appeals#discord-notices) keep working.

- It runs on the server that runs the [[Web Panel]] (`web.enabled: true`) and nowhere else.
- It never reads messages and asks Discord for no extra access ("intents").
- Who may press which button comes from their **Discord roles**, set in `config.yml`.

## Setting it up

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**, give it
   a name (e.g. "GraffBans").
2. **Bot** → **Reset Token** → copy the token. Keep it secret: anyone with it controls the bot.
3. **OAuth2 → URL Generator**: tick the scope `bot`, then the permissions **View Channels**, **Send Messages**
   and **Embed Links**. Open the generated link and add the bot to your Discord server.
4. In Discord: **User Settings → Advanced → Developer Mode** on. Now a right-click on a channel or a role
   shows **Copy ID**.
5. In `config.yml` on the panel's server:
   ```yaml
   discord:
     bot:
       token: "paste the token here"
       appeals-channel: "123456789012345678"   # new appeals, replies and decisions
       reports-channel: "234567890123456789"   # new reports
       roles:
         "345678901234567890": [appeals.decide, reports]   # e.g. Moderator
         "456789012345678901": [reports]                   # e.g. Helper
   ```
6. Restart the server. The console shows `Discord bot logged in as GraffBans`.

Make sure the bot may see and post in both channels (channel permissions can override the server's).

## What staff see

**Appeals** (`appeals-channel`): each new appeal with the punishment, the player's text and the buttons
**Accept** and **Deny**, plus **Open in panel** when the panel has a real address (`web.base-url`). Replies
and decisions made in the panel go to the same channel. Reducing a punishment is done in the panel.

**Reports** (`reports-channel`): each new report from any server, with **Claim**, **Resolved** and **Reject**.
After a claim, Resolved and Reject stay.

After a press the message shows who did it ("Accepted by Discord: kate") and the used buttons disappear.
Someone without a fitting role gets a message only they can see. If someone else was faster, or the appeal was
already decided in the panel, the presser is told so.

## Abilities

| Ability | Buttons |
|---|---|
| `appeals.decide` | Accept, Deny on appeals |
| `reports` | Claim, Resolved, Reject on reports |

A member gets the abilities of all their listed roles together.

## How actions are recorded

Discord actions are not tied to panel accounts. They are recorded as **`Discord: <username>`**, in punishment
history ("removed by"), on reports and appeals, in the audit log, and as their own row in the staff report.
Accepting an appeal runs the normal `/unban #id` (or `/unmute`), so every server on the network hears about it.

## Good to know

- Set either `reports-channel` or `discord.reports-webhook`, not both. While the bot posts reports, the
  webhook stays quiet.
- Reports made while the bot was off are not posted later; they are in the panel and in `/reports`.
- Channel IDs and roles reload with `/graffbans reload`; a new token needs a restart.
- "the token in config.yml discord.bot.token is wrong" in the console: copy the token again (step 2).
- "403" when posting: give the bot View Channels, Send Messages and Embed Links in that channel.
