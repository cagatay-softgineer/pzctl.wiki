# Moderation

Kicking, banning and unbanning players, from the **Dashboard**.

Everything here runs through the game's own admin commands, so it behaves exactly as it would if you typed the command yourself — pzctl adds the buttons, the validation, and the audit trail.

## Online players

Each player in the **Online** list has two buttons:

| Button | Command sent |
|---|---|
| **kick** | `kickuser "name" -r "reason"` |
| **ban** | `banuser "name" -ip -r "reason"` (the `-ip` part only if you ask for it) |

Both prompt for an optional reason, which is recorded in the log.

**Kick** happens on one click. **Ban** asks you to confirm, then asks separately whether to ban the IP address as well.

That difference is deliberate. A kicked player can rejoin straight away, so a misclick costs nothing. A ban outlives the session and has to be undone by hand — and an IP ban can catch everyone in a household rather than the person you meant.

## Players who are not online

The **Moderation** card takes a target and an action for anyone not in the Online list:

| Action | Command | Target format |
|---|---|---|
| unban player | `unbanuser "name"` | Account name |
| ban Steam ID | `banid <id>` | Numeric Steam ID |
| unban Steam ID | `unbanid <id>` | Numeric Steam ID |
| ban IP | `banip <ip>` | IPv4 address |
| unban IP | `unbanip <ip>` | IPv4 address |

## There is no ban list

pzctl cannot show you who is currently banned.

The game stores bans in its database rather than a readable file, and there is no documented admin command that lists them. Rather than show a list that might be wrong, pzctl shows none — which is why unbanning works by typing the name or ID rather than picking from a list.

Keep your own note of who you banned and why. The log helps (see below), but it only covers bans made through pzctl.

## The audit trail

Every action is written to the pzctl console log, visible on the Dashboard and saved to `pzctl-data\logs\console-YYYY-MM-DD.log`:

```
moderation: ban 'rj' - reason: spawn kill (with IP ban)
```

The line is written **before** the command is sent, so the record exists even if the command fails or the connection drops halfway. A failure adds a second line marked as an error.

This is the only durable record of moderation actions pzctl keeps — there is no separate audit file, and no per-admin attribution, because pzctl has a single admin identity (see [[Security]]).

## Requirements

The server must be running. Moderation commands go over RCON when it is configured, and fall back to the server's console input when it is not — but without RCON you will not see the server's reply, only that the command was sent. See [[RCON Setup]].

## What is rejected

Names and addresses become part of a command string, so pzctl validates them before sending:

- Player names containing a quote, a carriage return or a newline are refused. These could otherwise end the argument early and append a second command.
- Steam IDs must be numeric; IP addresses must be valid IPv4.

Reasons are treated more leniently, since they are free text you typed: quotes and newlines are stripped out rather than the whole reason being rejected.

If a target is refused, nothing is sent to the server at all.

## Whitelist

The **Whitelist** card on the Dashboard controls who may join.

### Enforce

The toggle writes the `Open` setting in your server .ini. Note that `Open` describes the *server*, not the whitelist, so the two are inverted:

| Whitelist | `Open` |
|---|---|
| enforced | `false` |
| off | `true` |

pzctl handles the conversion — the toggle means what it says. The card also tells you which state you are in, in words, because this is an easy thing to get backwards and the consequence of being wrong is a server open to everyone.

Turning the whitelist on does **not** need a restart when the server is running and RCON is configured; it uses the same live-apply path as the Server INI tab. If the live push is refused, the setting is still saved and takes effect at the next start — the message tells you which happened.

### Adding and removing users

| Action | Command sent |
|---|---|
| Add | `adduser "username" "password"` |
| Remove | `removeuserfromwhitelist "username"` |

Adding a user requires a password, because that is what the game's command takes — you are creating their account credentials.

### Your player passwords are not logged

Every command pzctl sends is normally echoed to the console and written to `pzctl-data\logs\`. That would put a new player's password in a file in cleartext.

It does not. The whitelist path sends the real command to the server but writes a redacted form to the console and the log:

```
> adduser "bob" "********"
```

The password goes to the server and nowhere else. The username is still logged, so you keep a record of who was added.

Two things this does **not** protect against:

- **RCON is unencrypted.** The password crosses the network in the clear. On the default loopback binding that is fine; over a network, use a VPN or tunnel — see [[Security]].
- **The server stores its own record** of the account. pzctl has no say in that.

### There is no whitelist listing

As with bans, pzctl cannot show you who is currently whitelisted — the game keeps that in its database with no documented command to read it back. Removing a user works by typing their name.

### Rejected joins

pzctl does not currently show you who tried to join and was turned away. That needs a log format nobody has confirmed yet, and guessing at it would produce a list that quietly misses people — see [issue #45](https://github.com/cagatay-softgineer/pzctl/issues/45).

For now, a player who is not whitelisted has to tell you out-of-band that they could not get in.

## Access levels

The **Set role** control on the Moderation card gives a player an in-game role.

This is the player's role *inside the game*. It is not related to the pzctl panel, which has a single admin token and no user accounts of its own — see [[Security]].

### The levels

Highest to lowest:

| Level | Roughly |
|---|---|
| `admin` | Everything: all commands, server settings, player management, debug |
| `moderator` | Kick, ban, teleport, chat moderation, spectate |
| `overseer` | Invisibility, godmode, spectate and chat, but cannot interact with the world |
| `gm` | Spawn items and zombies, teleport, godmode — visible to players |
| `observer` | Spectate only, no interaction and no chat |
| `none` | **Demotes.** Removes all elevated access |

**Use `none` to take access away.** There is no `user` level, and giving an unrecognised level fails quietly rather than reporting an error — you would think you had demoted someone when you had not.

Promoting to `admin` asks you to confirm, since it hands over every command and the server settings.

### Unrecognised levels

pzctl sends what you choose and lets the server judge it, rather than refusing anything outside the list above. If a future game build adds a role, it will work without pzctl needing a change. The trade is that a typo produces silence rather than an error, which is why the panel offers the six as a dropdown.

## Not yet available

- **Anti-cheat presets** ([issue #34](https://github.com/cagatay-softgineer/pzctl/issues/34)) — applying one policy across all eight `AntiCheat*` options at once
- **A pending-join queue** ([issue #45](https://github.com/cagatay-softgineer/pzctl/issues/45)) — seeing who was turned away from a whitelisted server
