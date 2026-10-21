# Web Panel

GraffBans has a web panel built in: no separate website, no PHP, nothing extra to install. Staff log in
with their own account, look up players, punish, change or remove punishments and answer appeals.
Players can appeal (see [[Appeals]]), and if you want, anyone can browse a public ban list.

> Part of the open beta (free while the beta lasts).

## Contents
- [Turning it on](#turning-it-on)
- [Making it reachable](#making-it-reachable): own subdomain, a path on your site, Cloudflare Tunnel
- [Staff accounts](#staff-accounts) and [roles](#roles)
- [Two-step login](#two-step-login)
- [What staff can do](#what-staff-can-do)
- [Public ban list](#public-ban-list) and [putting pages on your own site](#putting-pages-on-your-own-site)
- [Look](#look)
- [Security](#security)

---

## Turning it on

The panel runs on **one** server. On a network that is the proxy; on a single server, the server itself.
Every server shares the database, so the panel sees everything and its punishments reach every server
within about two seconds.

In that server's `config.yml`:
```yaml
web:
  enabled: true
  bind: 127.0.0.1        # only this machine; a reverse proxy in front makes it public (below)
  port: 8150
  base-url: "https://panel.myserver.com"   # the address people will open
```
Restart. The console says `Web panel listening on 127.0.0.1:8150`. If the port is taken, the console says
so and only the panel is missing; punishments keep working.

`base-url` matters: setup links, appeal links on ban screens and Discord notices are built from it.

---

## Making it reachable

The panel speaks plain HTTP. Put something in front of it that adds HTTPS. Pick one:

### A) Own subdomain with Caddy (simplest)
Caddy gets the HTTPS certificate by itself. `Caddyfile`:
```
panel.myserver.com {
    reverse_proxy 127.0.0.1:8150
}
```
`config.yml`: `base-url: "https://panel.myserver.com"` and `trust-proxy-headers: true`.

### B) Own subdomain with Nginx
```nginx
server {
    listen 443 ssl;
    server_name panel.myserver.com;
    ssl_certificate     /etc/letsencrypt/live/panel.myserver.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.myserver.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8150;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
`config.yml`: `base-url: "https://panel.myserver.com"` and `trust-proxy-headers: true`.

### C) A path on your existing website
Put the path into `base-url` and the panel lives under it, e.g. `https://myserver.com/panel`:
```yaml
web:
  base-url: "https://myserver.com/panel"
  trust-proxy-headers: true
```
The proxy must pass the path on **unchanged**:

Nginx (no path after the port in `proxy_pass`):
```nginx
location /panel/ {
    proxy_pass http://127.0.0.1:8150;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
Caddy (`handle`, not `handle_path`, which would cut the path off):
```
myserver.com {
    handle /panel* {
        reverse_proxy 127.0.0.1:8150
    }
}
```

### D) Cloudflare Tunnel (no open port needed)
For hosts where you cannot open a port or run a web server. Free; needs your domain on Cloudflare.
1. Cloudflare dashboard → **Zero Trust → Networks → Tunnels → Create a tunnel** (type *Cloudflared*).
2. Run the install command it shows on the machine where the panel runs.
3. Add a **public hostname**, e.g. `panel.myserver.com`, service **HTTP** → `localhost:8150`.
4. `config.yml`: `base-url: "https://panel.myserver.com"` and `trust-proxy-headers: true`.

On shared Minecraft hosting you often cannot run `cloudflared` next to the server. Then ask the host for an
extra port (many give one), set `bind: 0.0.0.0` and that port, and run the tunnel or proxy on another machine
that points at it. Without HTTPS the login page shows a warning.

> `trust-proxy-headers: true` only when a proxy on the **same machine** is in front: then the panel takes the
> visitor's address from the proxy (for rate limits and the audit log) and knows the page is HTTPS.

---

## Staff accounts

Accounts are tied to Minecraft accounts. Nobody types a username and password into the console.

1. A staff member types **`/graffbans web register`** in game.
2. They get a clickable link, valid **once** for **10 minutes**: `https://panel…/setup/…`
3. They open it and choose a password (at least 10 characters).
4. They log in with their **Minecraft name** and that password.

Their panel role is their highest `graffbans.web.<role>` permission (e.g. `graffbans.web.moderator`).
Everything they do in the panel is recorded under their Minecraft account: it shows in `/staffhistory`
and `/staffrollback` undoes it.

| Command | Who | |
|---|---|---|
| `/graffbans web register` | `graffbans.web` | A setup link for yourself |
| `/graffbans web register <player> <role>` | `graffbans.web.manage`, console | A setup link for someone else |
| `/graffbans web disable <player>` | `graffbans.web.manage`, console | Turn an account off; its sessions end at once |
| `/graffbans web enable <player>` | `graffbans.web.manage`, console | Turn it back on |
| `/graffbans web list` | `graffbans.web.manage`, console | All accounts |

The first owner account: from the console, `/graffbans web register <yourname> owner`.

**Forgot the password or lost the phone?** A new `/graffbans web register` link sets a new password and turns
two-step login off. It is safe because only someone who can join as that player gets the link.

Staff change their own password on **My account**; every other device is logged out.

## Roles

`config.yml` → `web.roles`. Defaults:

| Role | Can |
|---|---|
| `owner` | Everything |
| `admin` | Punish, remove, change, delete, decide appeals, see IPs, handle reports, staff report |
| `moderator` | Punish, remove, change, decide appeals, handle reports. Rank limits of the `moderator` group |
| `helper` | Look, punish **only with templates**, answer appeals, handle reports. Rank limits of the `helper` group |

Each role is a list of abilities: `view`, `punish`, `punish.template-only`, `unpunish`, `modify`,
`delete`, `appeals.reply`, `appeals.decide`, `see-ips`, and from the next beta `reports` (claim and close
player reports) and `staff-report` (the staff page; see [[Reports]]). (`audit` and `users` are reserved for the audit log
and account pages that come later; accounts are managed with `/graffbans web` for now.)

```yaml
web:
  roles:
    moderator:
      rank: 50
      limits-group: moderator     # config.yml limits group: longest ban, cooldowns
      require-2fa: false
      abilities: [view, punish, unpunish, modify, appeals.reply, appeals.decide]
```
If you write your own `roles`, they replace the default ones. A role without `limits-group` has no limits.

---

## Two-step login

On **My account**, staff turn on two-step login with any authenticator app (Google Authenticator, Microsoft
Authenticator, Authy, 1Password…): type the key shown (or tap the link on the phone), then the 6-digit code.
From then on every login asks for a code after the password. A code works only once.

Roles with `require-2fa: true` (default: `owner`, `admin`) must turn it on before they can use the rest of
the panel, and cannot turn it off.

---

## What staff can do

- **Dashboard**: the latest punishments.
- **Search** (top bar): a player name, a UUID or a punishment number (`#12`).
- **Player page**: what is in effect, full history, names, accounts on the same IP, and a **punish** form
  (type, template, duration, server, reason, silent, IP).
- **Punishment page**: details, **change** (new duration from now, new reason), **remove**, **delete**.
- **Appeals**: see [[Appeals]].
- **Reports** and **Staff** (next beta): see [[Reports]].
- **My account**: password and two-step login.

Every action runs the same GraffBans command as in game, as that staff member: templates, rank limits,
cooldowns, exempt players and cross-server sync all apply, and the command's answer is shown on the page.

---

## Public ban list

```yaml
web:
  public-pages: true
```
Anyone can then browse `<base-url>/bans`, `/mutes`, `/warnings`, `/kicks`, search a player and see their
history. **IP addresses are never shown**, and neither are silent (`-s`) punishments or punishments on a bare IP.
Off by default.

## Putting pages on your own site

The public pages and the appeal form can be shown inside your website with an iframe:
```yaml
web:
  embed-allowed-sites: ["https://myserver.com"]
```
```html
<iframe src="https://panel.myserver.com/bans" width="100%" height="800" style="border:0"></iframe>
<iframe src="https://panel.myserver.com/appeal" width="100%" height="700" style="border:0"></iframe>
```
Only the listed sites may do this. Staff pages (login, player pages, decisions) can **never** be put in an
iframe, on any site.

---

## Look

```yaml
web:
  theme:
    server-name: "My Server"        # header and page titles
    logo: logo.png                  # a file in plugins/GraffBans/web/, or an https:// address
    accent-color: "#e5484d"         # buttons and links
    mode: auto                      # auto (follows the visitor), dark or light
```
For more, put a `custom.css` into `plugins/GraffBans/web/`; it is loaded after the panel's own styles.
`/graffbans reload` applies the theme. Other `web` settings need a restart.

Panel texts are in the messages files (`web:` section), in English and Turkish.

---

## Security

- Off by default; listens on `127.0.0.1` unless you change `bind`.
- Passwords stored as PBKDF2 hashes; session and setup tokens stored hashed.
- Login: at most 5 tries per minute per address; 10 wrong passwords lock the account for 15 minutes.
- Sessions end after 12 hours, or after 1 hour without activity (`session-length`, `idle-timeout`).
- Every form is protected against cross-site requests; strict Content-Security-Policy on every page.
- Everything staff do is written to the audit log in the database, with their address.
- Text typed by players and staff is always shown as text, never as HTML.
