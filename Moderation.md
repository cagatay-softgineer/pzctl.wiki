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

## Not yet available

- **Access levels** — promoting a player to moderator or admin ([issue #3](https://github.com/cagatay-softgineer/pzctl/issues/3))
- **Whitelist management** ([issue #1](https://github.com/cagatay-softgineer/pzctl/issues/1))

Both are available today by typing the command into the Dashboard console box.
