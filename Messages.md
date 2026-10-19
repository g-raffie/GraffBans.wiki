# Messages

Every text GraffBans shows is in `messages_en.yml` or `messages_tr.yml` (choose with `language` in
`config.yml`). Edit the file and run `/graffbans reload`.

Default files: [messages_en.yml](https://github.com/g-raffie/GraffBans/blob/main/configs/messages_en.yml) ·
[messages_tr.yml](https://github.com/g-raffie/GraffBans/blob/main/configs/messages_tr.yml)

## Format: MiniMessage
Messages use [MiniMessage](https://docs.advntr.dev/minimessage/format), the text format of modern
Paper and Velocity.

| You want | Write |
|---|---|
| Colour | `<red>text</red>`, `<#ff8800>text</#ff8800>` |
| Gradient | `<gradient:#ff0000:#ffaa00>text</gradient>` |
| Bold, italic | `<bold>`, `<italic>`, `<underlined>` |
| Hover text | `<hover:show_text:'<gray>More info'>text</hover>` |
| Clickable link | `<click:open_url:'https://example.com/appeal'>Appeal here</click>` |
| Click to run / suggest a command | `<click:run_command:'/rules'>`, `<click:suggest_command:'/helpop '>` |
| Copy on click | `<click:copy_to_clipboard:'text'>` |
| New line | `<newline>`, or a YAML block (`\|-`) as in `ban-screen` |

## Placeholders
| Placeholder | |
|---|---|
| `<target>` | The punished player (or IP) |
| `<operator>` | Who gave the punishment |
| `<reason>` | The reason |
| `<duration>` | Time left, or permanent |
| `<id>` | Punishment number |
| `<scope>`, `<server>` | Server scope |

Some messages have extra placeholders; the default text shows which. Names and reasons typed by
players are inserted as plain text, so nobody can inject colours or click actions through a reason.

## Useful keys
| Key | Shown |
|---|---|
| `ban-screen` / `ban-screen-permanent` | On the disconnect screen of a banned player |
| `kick-screen` | When kicked |
| `banned-from-server` | When a server ban keeps a player off one server of a network |
| `muted` / `muted-permanent` | When a muted player tries to chat |
| `warned`, `offline-warning` | On a warning, live or at next join |
| `broadcast.*` | Announcements; `silent-prefix` is put before silent ones |
| `date-format` | Date style in history and lists (server time zone) |

The `-permanent` variants and `broadcast.ipban` / `tempipban` / `ipmute` / `tempipmute` are empty by
default, which means the normal message is used.

Templates can override the screen and the announcement per template or step (`message`,
`broadcast`), see [[Templates]].
