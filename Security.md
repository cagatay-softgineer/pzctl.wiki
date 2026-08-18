# Security

## The model

pzctl is **single-admin**. There are no user accounts, no roles, and no per-user permissions — one token grants full control of the daemon and the game server.

Every `/api/*` route requires that token, supplied as an `X-PZ-Token` header or a `?token=` query parameter. The token is printed in the daemon console on startup and stored in `pzctl.json`.

| Client | Token handling |
|---|---|
| Loopback (`127.0.0.1`) | Injected into the page automatically |
| Any other machine | Prompted for once, then remembered |

Remote callers also get secrets redacted (`********`) on GET responses; the token itself is only ever handed to loopback clients.

## Default binding

The default bind is `127.0.0.1`. Nothing is reachable from another machine unless you explicitly pass `--host 0.0.0.0`.

## If you expose it

The panel is **plain HTTP with a bearer token**. There is no TLS and no rate limiting.

Do not put it directly on the open internet. Put it behind one of:

- A VPN
- An HTTPS reverse proxy
- A tunnel — first-class Cloudflare Tunnel support is planned ([#14](https://github.com/cagatay-softgineer/pzctl/issues/14), [#15](https://github.com/cagatay-softgineer/pzctl/issues/15))

## In a container

The panel binds to `0.0.0.0` inside the container, because that is how Docker
publishes a port. Whatever address you map 8077 to, **the access token is the only
thing protecting it** - the same position as running with `--host 0.0.0.0`.

RCON is deliberately not published from the container. See [[Docker]].

## Secrets on disk

`pzctl.json` stores your **admin password**, **RCON password**, and **access token** in cleartext. It is git-ignored by default — keep it that way, and treat the file as a credential.

The RCON password additionally lives in cleartext in the server INI, and RCON is an unencrypted protocol. Keep `rcon.host` on `127.0.0.1` unless you have a specific reason not to.

**Player passwords.** Adding a whitelisted user sends that player's password to the server over RCON. pzctl never writes it to the console or the log - the echo is redacted (see [[Moderation]]) - but RCON itself is unencrypted, so on a non-loopback binding the password crosses the network in the clear.

## Known limitations

These are accepted tradeoffs of the current design, not oversights:

- No TLS
- No rate limiting or brute-force protection on the token
- No audit log of who did what — there is only one identity
- No CSRF protection beyond the token requirement
- Anyone with the token can start, stop, reconfigure, and modify the game server, and read its console
- In-game access levels (admin, moderator, and so on) are a **separate** system belonging to the game - see [[Moderation]]. Granting someone in-game admin does not give them the pzctl panel, and vice versa

## Reporting a vulnerability

See `SECURITY.md` in the repository. Report privately via GitHub's private vulnerability reporting rather than opening a public issue.

Reports about running the panel on `0.0.0.0` without a proxy are a documented tradeoff rather than a finding — unless they describe a way to bypass the token check itself.
