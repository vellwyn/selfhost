# Vellwyn: self-hosting

Vellwyn is a self-hosted, local-first note app. This kit runs the published Docker image next to PostgreSQL with
pgvector.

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

| Setting                        | Default                 | Meaning                                                                                                                                                                         |
| ------------------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AUTH_SECRET`                  | required                | At least 32 characters. Signs sessions and sync tickets. Generate it once with `openssl rand -base64 32` and keep it with your backups: changing it signs everyone out.         |
| `PUBLIC_URL`                   | `http://localhost:3000` | The exact address people type in the browser, with scheme and no trailing slash (`https://notes.example.com`). Sign-in, sync and changes accept only this URL or `APP_ORIGINS`. |
| `APP_ORIGINS`                  | the Vellwyn apps        | Origins of apps that may connect, comma-separated, no paths or `*` (the defaults are in `.env.example`). Set it empty to allow no apps. Apps use a token, never cookies.        |
| `SIGNUP`                       | `closed`                | `open` lets anyone create an account; `closed` allows only the first one.                                                                                                       |
| `TRUST_PROXY`                  | `false`                 | Set to `true` when one reverse proxy sits in front (see below).                                                                                                                 |
| `SMTP_URL`, `SMTP_FROM`        | unset                   | Optional email: invites, password reset, verification. See [Email](#email-optional).                                                                                            |
| `LICENSE_KEY`                  | unset                   | Optional Business license key (more than 10 members). Can also be pasted in Settings > License; this variable wins. An invalid key never stops the server.                      |
| `POSTGRES_PASSWORD`            | `vellwyn`               | Password of the bundled database. The database is not published outside the compose network. Change it before the first start (letters and digits only).                        |
| `VELLWYN_BIND`, `VELLWYN_PORT` | `127.0.0.1`, `3000`     | Where the app's port is published. Loopback by default, so only a reverse proxy on the same machine reaches it; use `0.0.0.0` to expose it directly.                            |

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

## License

Vellwyn is licensed under the terms in the [LICENSE](LICENSE) file. Third-party components and their licenses are
listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Reporting bugs

Open an issue in this repository. Say which version you run (Settings > About) and include the relevant lines from
`docker compose logs vellwyn`, without secrets.
