# Vellwyn: self-hosting

Vellwyn is a self-hosted, local-first note app: an alternative to Notion, Obsidian and AFFiNE. Your notes live on your
devices and sync through your own server. More about the app: [vellwyn.com](https://vellwyn.com).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/pages-dark.webp">
  <img alt="A page in Vellwyn, with folders and pages in the sidebar" src="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/pages-light.webp" width="100%">
</picture>

**What you get**

- **Pages and databases:** a block editor, and databases as tables, boards, lists, galleries,
  calendars, timelines and charts. Every row is a page.
- **Canvas:** notes, shapes, drawings and diagrams on an endless board.
- **Graph and backlinks:** see how your notes connect.
- **Works offline:** pages open from your device, and changes merge when you are back online.
- **AI and agents (optional):** use your own AI provider, and connect agents over MCP, the CLI or the API.
- **Import:** bring your notes from Notion, Obsidian, AFFiNE, Markdown or CSV, and export them again anytime.
- **Everywhere:** the web, Mac, Windows and Linux apps, and your phone's browser.
- **Plugins:** add GitHub cards, Excalidraw drawings and more from the plugin store; Chart and Countdown blocks are
  built in. Make your own with [vellwyn/plugins](https://github.com/vellwyn/plugins). See [Plugins](#plugins).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/databases-dark.webp">
  <img alt="A database in Vellwyn shown as a table, with status, owner and due date" src="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/databases-light.webp" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/canvas-dark.webp">
  <img alt="A canvas in Vellwyn with connected shapes, a diagram and a note" src="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/canvas-light.webp" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/graph-dark.webp">
  <img alt="The graph view in Vellwyn, showing how pages link to each other" src="https://raw.githubusercontent.com/vellwyn/selfhost/main/images/graph-light.webp" width="100%">
</picture>

This kit runs the published Docker image next to PostgreSQL with pgvector. It is free for up to 10 members; see
[Members and license keys](#members-and-license-keys).

## Quick start

You need Docker with Compose. In an empty folder, with these files in it:

```sh
cp .env.example .env
# set AUTH_SECRET in .env: openssl rand -base64 32
docker compose pull
docker compose up -d
```

Open `PUBLIC_URL` (`http://localhost:3000` by default). The first account you create becomes the administrator; after
that sign-up is closed.

Settings go in `.env` next to `docker-compose.yml` (Docker Compose reads it automatically; `.env.example` lists them):

| Setting                                                | Default                 | Meaning                                                                                                                                                                         |
| ------------------------------------------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AUTH_SECRET`                                          | required                | At least 32 characters. Signs sessions and sync tickets. Generate it once with `openssl rand -base64 32` and keep it with your backups: changing it signs everyone out.         |
| `PUBLIC_URL`                                           | `http://localhost:3000` | The exact address people type in the browser, with scheme and no trailing slash (`https://notes.example.com`). Sign-in, sync and changes accept only this URL or `APP_ORIGINS`. |
| `APP_ORIGINS`                                          | the Vellwyn apps        | Origins of apps that may connect, comma-separated, no paths or `*` (the defaults are in `.env.example`). Set it empty to allow no apps. Apps use a token, never cookies.        |
| `SIGNUP`                                               | `closed`                | `open` lets anyone create an account; `closed` allows only the first one.                                                                                                       |
| `TRUST_PROXY`                                          | `false`                 | Set to `true` when one reverse proxy sits in front (see below).                                                                                                                 |
| `SMTP_URL`, `SMTP_FROM`                                | unset                   | Optional email: invites, password reset, verification. See [Email](#email-optional).                                                                                            |
| `GOOGLE_CLIENT_ID`, `_SECRET`                          | unset                   | Optional Sign in with Google with your own OAuth client; set both or neither. See [Sign in with Google](#sign-in-with-google-optional).                                         |
| `AI_PROTOCOL`, `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL` | unset                   | Optional AI for everyone on the server. See [AI and agents](#ai-and-agents-optional).                                                                                           |
| `AI_LINK_DRAFTS`, `YOUTUBE_TRANSCRIPTS`                | on                      | AI drafts of shared links (needs server AI) and YouTube transcripts in them; `false` turns one off. See [AI and agents](#ai-and-agents-optional).                               |
| `PLUGINS`                                              | `on`                    | `off` hides Settings > Plugins and runs only the built-in Chart and Countdown blocks. See [Plugins](#plugins).                                                                  |
| `PLUGIN_DIRECTORY`                                     | `on`                    | Whether the apps fetch Vellwyn's signed plugin directory. See [Plugins](#plugins).                                                                                              |
| `PLUGIN_DEV_MODE`                                      | `off`                   | Lets people run unsigned plugins from a folder. See [Plugins](#plugins).                                                                                                        |
| `LICENSE_KEY`                                          | unset                   | Optional Business or Community license key (more than 10 members). Can also be pasted in Settings > License; this variable wins. An invalid key never stops the server.         |
| `POSTGRES_PASSWORD`                                    | `vellwyn`               | Password of the bundled database. The database is not published outside the compose network. Change it before the first start (letters and digits only).                        |
| `VELLWYN_BIND`, `VELLWYN_PORT`                         | `127.0.0.1`, `3000`     | Where the app's port is published. Loopback by default, so only a reverse proxy on the same machine reaches it; use `0.0.0.0` to expose it directly.                            |

The browser needs a secure context for sign-in and offline storage: use `https://` (or `localhost`). Under `https://`,
the session cookie uses the `__Host-` prefix (`Secure`, `Path=/`, no `Domain`), which prevents sibling subdomains from
planting cookies. Host Vellwyn on its own hostname over HTTPS, without untrusted apps on other ports of that host
(browsers scope cookies by host, not port, and cannot enforce `__Host-` over plain HTTP).

The Capture API only needs its token. Any other script that uses a session cookie must send `PUBLIC_URL` as its
`Origin` header when it changes something.

`VELLWYN_VERSION` pins an image version (for example `0.3.0`); the default follows the latest release.

## Behind a reverse proxy (HTTPS)

Run exactly **one** reverse proxy in front of Vellwyn, and set `TRUST_PROXY=true` and `PUBLIC_URL=https://your.domain`.
The server then reads the client IP (used for sign-in rate limits) from the **last** `X-Forwarded-For` entry, the one your
proxy added. Without a proxy, or with two proxies chained, keep `TRUST_PROXY=false`; otherwise the rate limits can be
bypassed or shared by everyone. The proxy must pass WebSocket upgrades on `/api/sync`.

Caddy (certificates are automatic, WebSockets work out of the box):

```caddyfile
notes.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

nginx:

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
    server_name notes.example.com;
    # listen 443 ssl; ssl_certificate ...;   (your certificate setup)
    client_max_body_size 55m;                 # files up to 50 MB

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;   # replace, do not append: the last entry is trusted
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 1h;
    }
}
```

A proxy with a lower body limit refuses bigger files: the app then lists them under Settings > Sync as "Too large for
this server" with Retry and Download, and they stay on the device that added them.

## Data and backups

Everything lives in two folders next to `docker-compose.yml`:

- `./pg`: the PostgreSQL data (pages, accounts, workspaces).
- `./data`: uploaded images and files.

Back up both, together with your `AUTH_SECRET`. A consistent database backup while the app runs:

```sh
docker compose exec -T db pg_dump -U vellwyn vellwyn | gzip > vellwyn-$(date +%F).sql.gz
tar czf vellwyn-data-$(date +%F).tgz data
```

To restore: start only the database (`docker compose up -d db`), load the dump into the empty database with
`gunzip -c backup.sql.gz | docker compose exec -T db psql -U vellwyn vellwyn`, unpack `data`, then
`docker compose up -d`.

The app's own backup (Settings > Storage > Backup, a `.vwbackup` file per workspace) holds up to 500 MB of files for
now. Above that it offers an incomplete backup with the notes, the files not on the server yet and as many others as
fit, labelled as incomplete. Back up `./data` on the server for the rest.

## Email (optional)

Vellwyn works without email. With it, invitations are emailed, people can reset their own password ("Forgot
password?"), and email addresses can be verified. Without it, an owner copies the invite link and sends it themself, and
the operator resets passwords with the command below.

Point `SMTP_URL` at any SMTP service in `.env`, then restart:

```sh
SMTP_URL=smtps://USER:PASSWORD@smtp.example.com:465
SMTP_FROM=Vellwyn <no-reply@notes.example.com>
```

| Setting     | Default                                   | Meaning                                                                                                                                                                                                                                                                                          |
| ----------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `SMTP_URL`  | unset (no email)                          | `smtps://user:password@host:465` for TLS, or `smtp://user:password@host:587` for STARTTLS (required: the server refuses to log in without it). Percent-encode special characters in the user and password (`@` is `%40`, `:` is `%3A`, `/` is `%2F`), and write a literal `$` as `$$` in `.env`. |
| `SMTP_FROM` | `Vellwyn <no-reply@your PUBLIC_URL host>` | The sender. Most services only accept an address on a domain you verified with them.                                                                                                                                                                                                             |

Typical values (check your provider's current documentation for the host, port and account type):

- **Google Workspace / Gmail:** `smtps://you@yourdomain.com:APP_PASSWORD@smtp.gmail.com:465` with an app password
  (needs 2-step verification), or the SMTP relay service.
- **Amazon SES:** `smtps://SMTP_USERNAME:SMTP_PASSWORD@email-smtp.REGION.amazonaws.com:465` with the SMTP credentials
  from the SES console (not your AWS keys), and a verified sender domain.
- **Postmark:** `smtp://TOKEN:TOKEN@smtp.postmarkapp.com:587` (the server token is both user and password), with a
  verified sender signature.
- Others (Mailgun, Brevo, Resend, your own Postfix): use their SMTP host, port and credentials the same way.

Check the setting without starting a conversation in the app:

```sh
docker compose exec vellwyn vellwyn-server send-test-email you@example.com
```

It sends one email and prints the server's reply, or the exact error. At startup the server also checks the connection
once and logs a warning (it still starts) if that fails. Emails are sent in the background and retried three times, so a
provider outage never blocks anyone; the invite dialog still shows each link to copy.

On a server with `SIGNUP=open` and email on, people must verify their email address before they can sign in. On
invite-only servers (`SIGNUP=closed`) verification is offered but never required, so a broken email setup cannot lock
anyone out. The first account (the administrator) never needs it.

## Sign in with Google (optional)

People can sign in with "Continue with Google" on the web, desktop and Android apps once you register your own Google
OAuth client. Without it, nothing changes: accounts use an email and password.

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project, then set up the **OAuth consent
   screen** (Google Auth Platform): app name, support email, audience **External**, and publish it to
   **In production** (only the `openid`, `email` and `profile` scopes are used, so Google doesn't review the app).
2. Under **Clients**, create an **OAuth client ID** of type **Web application** with this authorized redirect URI
   (your `PUBLIC_URL`, `https:` required for anything but `localhost`):

   ```
   https://notes.example.com/api/v1/auth/callback/google
   ```

3. Put the client's id and secret in `.env` (set both or neither; `docker-compose.yml` already passes them on) and
   restart with `docker compose up -d`:

   ```sh
   GOOGLE_CLIENT_ID=1234567890-abc.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=GOCSPX-...
   ```

The server logs `google sign-in: on` at startup. Rules:

- The first account (the administrator) must be made with an email and password; Google sign-in is refused until it
  exists.
- A new account through Google follows `SIGNUP` and the member limit like any other sign-up: on an invite-only server
  (`SIGNUP=closed`) Google signs in existing members only.
- An existing account is connected automatically when its email matches the Google account's and both are verified.
  Otherwise members sign in with their password and choose **Settings > Account > Connect Google**, which also works
  for a Google account with another email.
- Vellwyn keeps only the Google account's ID and email address: no profile picture and no Google tokens.

## AI and agents (optional)

**AI in the app** (Ask AI in the editor, the workspace chat) works in two ways:

- **Your server's AI, for everyone:** set a provider in `.env` and restart with `docker compose up -d`.
  `AI_PROTOCOL` is `openai-compatible` (OpenAI, OpenRouter, Ollama, most gateways) or `anthropic`; `AI_BASE_URL` and
  `AI_MODEL` are required with it, `AI_API_KEY` only when the provider needs one. A wrong combination stops the server
  at startup with a message. The key stays on the server: the apps never see it.

  ```sh
  AI_PROTOCOL=openai-compatible
  AI_BASE_URL=https://api.openai.com/v1
  AI_API_KEY=sk-...
  AI_MODEL=gpt-4.1-mini
  ```

  For a model on the same machine (Ollama), the container cannot reach `localhost` on the host: use the host's address,
  or `http://host.docker.internal:11434/v1` with `extra_hosts: ["host.docker.internal:host-gateway"]` under the
  `vellwyn` service.
  With server AI set up, a shared link can also get an AI draft: a short summary added to the page. The server reads
  the link and sends its text, your note on the page, your workspace's AI context, your folder names and a few page
  titles to your provider. `AI_LINK_DRAFTS=false` turns drafts off. For YouTube links the draft uses the video's
  transcript; `YOUTUBE_TRANSCRIPTS=false` uses the description only.
- **Each person's own key:** without server AI, anyone can add their own provider or a local model in
  **Settings > AI**. Those requests go from their device straight to the provider, not through your server.

**Agents and scripts:** each member can create API tokens for one workspace in **Settings > API tokens** (read only, or
read and write). With a token:

- the `vellwyn` command-line tool: `npm i -g @vellwyn/cli`, then
  `vellwyn auth login --url https://notes.example.com --token rn_...`;
- MCP clients (Claude Desktop, Claude Code, Cursor, ...) over HTTP at `https://notes.example.com/api/v1/mcp` with the header
  `Authorization: Bearer rn_...`, or through the CLI with `vellwyn mcp`.

## Plugins

Workspace owners and admins add plugins in Settings > Plugins. The plugins come from a directory that Vellwyn signs and
serves from `artifacts.vellwyn.com`; people's browsers and apps fetch it directly, not your server. A plugin runs in a
sandbox and only gets what was allowed when it was added.

A plugin's settings are stored with the workspace in your database, so they are in your database backup. A key someone
gives Vellwyn for another service stays on that person's device and is never sent to your server.

- `PLUGINS=off` hides Settings > Plugins. Installed plugins stop running, and only the built-in Chart and Countdown
  blocks work.
- `PLUGIN_DIRECTORY=off` turns the directory off: nothing is fetched, and only the built-in plugins run.
- `PLUGIN_DEV_MODE=on` is for people writing plugins. It lets anyone who can use this server load a plugin folder on
  their own device. That code is **not signed or checked by anyone**, and it runs on the workspaces that person can
  open. It stays on that device and is never shared with other members. Leave it off unless you need it.

## Forgot a password

With email set up, "Forgot password?" on the sign-in page emails a reset link. Without it, or if email is
not working, print a one-time reset link as the operator (valid for 30 minutes):

```sh
docker compose exec vellwyn vellwyn-server reset-password you@example.com
```

Open the printed link in a browser to choose a new password.

## Updating

```sh
docker compose pull
docker compose up -d
```

Database migrations run when the server starts and are safe to run again. `docker compose logs -f vellwyn` shows what
it is doing. Take a backup first (see Data and backups).

## Members and license keys

A server allows **10 member accounts** for free. Bot accounts don't count. When it reaches 10, nobody new can sign up
or accept an invite until someone is removed, and Settings > License shows the limit to the admin. Existing accounts
keep working.

More members need a license key, pasted in Settings > License or set as `LICENSE_KEY`:

- **Business key:** for companies and other commercial use, up to the number of members in the key. Email
  info@vellwyn.com for a quote.
- **Community key:** free, for personal and non-commercial servers (families, clubs, schools, non-profits) with more
  than 10 members. Email info@vellwyn.com with what the server is for and roughly how many people use it. Community
  keys last 6 months by default; ask again for a new one before it ends.

When a key expires, nobody new can join past 10 members until you add a new key. Existing accounts keep working.

**Activation.** A Business or Community key is activated once on the server that uses it: the server sends the key, a
random installation ID and its version to `app.vellwyn.com`, and gets an activation back. Nothing else leaves your
server, and there are no later check-ins. A key is active on one server at a time.

- **Moving a key:** press Deactivate in Settings > License on the old server, then add the key on the new one. If the
  old server is gone, email info@vellwyn.com to reset it.
- **No internet on the server:** open "Activate without internet" in Settings > License, email the request code to
  info@vellwyn.com, and paste the activation code you get back.
- **Backups:** restoring a backup of the database keeps the activation. A fresh database is a new installation and
  needs activating (deactivate the old one first, or ask for a reset).
- **Outbound access:** activation needs HTTPS to `app.vellwyn.com` once. If it fails, the key stays saved and
  Settings > License offers Try again.

Supporter keys never need activation and never contact us.

Want to support Vellwyn? Open Settings > Support us to get a Supporter license: it adds a Supporter badge and a
thank-you, and changes nothing else.

To see the key, the activation and the member limit from the command line:

```sh
docker compose exec vellwyn vellwyn-server license-status
```

## License

Vellwyn is licensed under the terms in the [LICENSE](LICENSE) file. Third-party components and their licenses are
listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Reporting bugs

Open an issue in this repository. Say which version you run (Settings > About) and include the relevant lines from
`docker compose logs vellwyn`, without secrets.
