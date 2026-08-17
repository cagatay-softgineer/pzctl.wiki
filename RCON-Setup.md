# RCON Setup

## Why bother

pzctl sends commands one of two ways:

| Path | Behaviour |
|---|---|
| **RCON** (configured) | You see the server's reply in the panel |
| **stdin** (fallback) | The command is written to the server's input; you get no structured response |

RCON also lets pzctl poll the live player count, and it is **required** for **Save & apply live** on the Server INI tab - applying settings without a restart depends on the server's replies, which stdin cannot give. Without RCON, the panel is flying blinder than it needs to.

## Setup

RCON is disabled server-side until a password is set. It is not enough to configure it in `pzctl.json` — the **game server** must be told to listen.

1. On the **Server INI** tab, set:
   - `RCONPassword` — a non-empty password
   - `RCONPort` — the listening port
2. Mirror both onto the **Launcher** tab, so pzctl knows where to connect and with what credentials.
3. **Restart the server.** These are read at boot.
4. Press **test** next to the RCON settings on the Launcher tab.

The header's RCON indicator reads `ready` once a connection succeeds.

## Common problems

**`test` fails immediately.**
Usually the server has not been restarted since `RCONPassword` was set. The INI edit alone does not open the listener.

**`test` fails with the password set and the server restarted.**
Check that `RCONPort` in the INI and `rcon.port` in `pzctl.json` match, and that nothing else is bound to that port.

**RCON status shows `off` while the server runs.**
`rcon.enabled` may be `false` in `pzctl.json`, or `rcon.password` may be empty.

## Security

The RCON password is stored in cleartext in both `pzctl.json` and the server INI. RCON itself is an unencrypted protocol and should never be exposed to the internet — keep `rcon.host` on `127.0.0.1` unless you have a specific reason and a private network to do it on.

See [[Security]].

## What RCON can do

Project Zomboid's admin commands cover more than pzctl surfaces as buttons - item and vehicle spawning, teleporting, weather control and whitelisting among them. You can type any of them into the Dashboard command box today.

Player moderation ([[Moderation]]) and live config apply already have proper UI.

Making the most useful ones first-class is a substantial part of the [[Roadmap]].
