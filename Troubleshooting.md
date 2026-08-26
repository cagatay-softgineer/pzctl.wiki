# Troubleshooting

## The server will not start, and pzctl says so immediately

**No admin credentials set.** The dedicated server cannot boot headless without an admin username and password — it would sit waiting on an interactive prompt forever. pzctl blocks the start and tells you rather than appearing to hang.

Set them on the **Launcher** tab.

## The Server INI / Sandbox tabs are empty

Expected on a fresh install. `servertest.ini` and `servertest_SandboxVars.lua` do not exist until the server's **first successful boot** generates them.

Start the server once, then reload the panel.

## The server starts, then dies repeatedly, then pzctl gives up

This is crash-loop detection working as intended. After `max_restarts` failures inside `restart_window_sec`, pzctl stops trying rather than restarting forever.

**The most common cause is a bad Workshop mod.** To investigate:

1. Open the **Logs** tab and press **diagnose crash**. This reads the game's logs and reports any mod they name — see [[Diagnosing crashes]]. It is the fastest route to an answer when it finds something.
2. If nothing is named, read the `debug` log yourself on the same tab. Boot failures and Java exceptions land there.
3. Read the pzctl console on the Dashboard, or `pzctl-data\logs\console-YYYY-MM-DD.log`, for what happened around the exit.
4. Bisect the `Mods` list: disable half, start, repeat. Slow, but it always works — and it is the fallback when the logs name nobody.

Other causes worth checking:

- **A mod was updated on the Workshop** and no longer matches what the server expects. Use **Check for mod updates** on the Mods tab to ask the server directly, remembering that a clean result only means nothing was flagged
- **A load-order problem** — a mod loading before a library it depends on
- **A Java version mismatch**, which produces cryptic startup failures

## The server will not start after changing memory settings

`-Xms` memory must actually be reservable or the JVM refuses to start. If you set `xms` higher than what the machine can give, the server fails at launch rather than starting small.

Also check you have not inherited the stock `StartServer64.bat` value — it ships allocating **16 GB**, which is more than most hosts have.

## RCON will not connect

See [[RCON Setup]]. The usual cause is that `RCONPassword` was set in the INI but the server has not been restarted since — the listener only opens at boot.

## Config changes are not taking effect

**Sandbox** changes are read at boot. Restart the server.

**Server INI** changes can often be applied without a restart — use **Save & apply live** instead of **Save**. If you used plain Save, the values are on disk but the running server has not picked them up.

Live apply can still leave a setting inactive, for two reasons:

- The option is one pzctl refuses to push because the server consumes it at startup — ports, RCON settings, and `Mods`/`WorkshopItems`/`Map`. These are reported as needing a restart.
- The server declined it. pzctl reports whatever the server replies rather than assuming success, so check the message it showed you.

Live apply also needs RCON configured. Without it the button reports that and does nothing — the file is still saved. See [[RCON Setup]].

## I restored the wrong backup

Recoverable — pzctl keeps two copies of what you replaced.

1. **The world it replaced** is still on disk, renamed to
   `<server_name>.replaced-<timestamp>` next to your save folder. Stop the
   server, move the bad world aside, rename this one back.
2. **A backup taken just before the restore** is in your backup folder,
   created automatically. It is the newest archive with a timestamp
   immediately before the restore. Restore that one.

Either route gets you back. Prefer the first — it is a direct rename with no
unzipping involved.

## Restore says "server is running"

Deliberate. Writing over a world the server currently has open would corrupt
it, so restore refuses rather than doing it anyway.

Stop the server from the panel, then restore. pzctl does not stop it for you,
because that would disconnect anyone playing on a single button press.

A **crashed** server does not block a restore.

## My backup folder is enormous

Project Zomboid runs its **own** backups independently of pzctl's, and `BackupsOnStart` defaults to `true` — so every pzctl-initiated restart triggers a PZ-side backup as well.

Check `BackupsCount`, `BackupsOnStart`, `BackupsPeriod` and `BackupsOnVersionChange` in the server INI alongside pzctl's own `backup.retention`. See [[Scheduling and Backups]].

Two further contributors if you have used restore: each restore writes an extra safety archive, and the `<server_name>.replaced-*` folders it leaves behind are full copies of a world that are **never** pruned automatically.

## Players are kicked when they join, and mods are installed

Often an anti-cheat check reacting to a mod. The server log names the type when a
check fires - lines like `Type 12 = Lua Checksum Mismatch`.

Find the number, then turn off **that** type on the Anti-cheat card of the Server INI
tab and restart. Types 12 and 21 are the ones mods trip most often.

Turn off only the type involved. Disabling all 24 removes protection you probably
want, and usually is not what fixes it. See [[Moderation]].

## The server update button does nothing

Fixed in **v1.3.2**. If you are on an older version, upgrade — see [[Updating]].

Two separate faults produced the same symptom, and both are worth knowing because
the workarounds still apply if you are stuck on an older build.

**SteamCMD was not found.** pzctl only checked your `PATH`, and SteamCMD adds
nothing to `PATH` — it is a zip you extract yourself. A perfectly normal install
at `C:\steamcmd` was invisible. Workaround on older versions: set the *steamcmd
path* box on the Launcher tab to the full path of `steamcmd.exe`.

**The request hung on the backup.** The world backup ran before the panel got a
reply, so on a large world the browser gave up waiting while the status endpoint
still reported nothing in progress. There was no way to tell that apart from the
button being dead. Workaround: wait and watch the **Dashboard console** and your
backup folder rather than the card.

From v1.3.2 the card names the stage — `backing up the world first (34s)` — so a
long silent wait is explained rather than looking like a failure.

## The panel will not load from another machine

The default bind is `127.0.0.1`, which is loopback-only. Start with `--host 0.0.0.0` to expose it — then read [[Security]] first, because the panel is plain HTTP.

## Where the logs are

The game's logs are readable from the **Logs** tab in the panel — you do not need to go to the filesystem for them. See [[Web Panel]].

On disk:

| Path | Contents |
|---|---|
| `pzctl-data\logs\console-YYYY-MM-DD.log` | pzctl's own capture of the server console, one file per day |
| `Zomboid/Logs/` | The game's logs, rotated per session |
| `Zomboid/server-console.txt` | The game's console log — location varies by version, so pzctl checks here and in `Logs/` |

Note the game **rotates its logs per session with a timestamp prefix**, so the file is `25-08-17_12-00-00_DebugLog-server.txt` rather than a fixed name. Sorting that directory by date is the quickest way to find the session you care about — or just use the Logs tab, which lists newest first.

Only pzctl's own logs are in `pzctl-data\`; everything else belongs to the game.

## pzctl will not start after an upgrade

Your previous version is still there. The upgrade renames it rather than deleting it.

1. Stop pzctl if it is running
2. In your server folder, delete the new `pzctl/` directory
3. Rename `pzctl.previous-<timestamp>` back to `pzctl`
4. Start pzctl again

Your `pzctl.json` and `pzctl-data/` are untouched by an upgrade, so nothing else needs restoring.

## I upgraded but the version has not changed

Expected until you restart. Replacing the files does not swap the code that is already running - Python keeps the loaded modules in memory for the life of the process.

Close pzctl and start it again. See [[Updating]].

## The log says "No packet handler for type" - is my server broken?

**No. This warning is normal and you can ignore it.**

```
WARN : Packet f:1 ... at PacketsCache.<init> > No packet handler for type:
Drink, EatBody, SandboxOptions, ReceiveCommand, Ping, ... SendItemListNet.
```

It appears once, on the **first client connection** after each boot - not at
startup, which is why it can look like it was caused by whatever you changed most
recently.

The giveaway that it is harmless is the list itself. It contains `Ping`,
`ChatMessageFromPlayer` and `SyncPerks`. If those genuinely had no handler, no
Project Zomboid server would work at all. These packets are dispatched by an older
code path than the handler registry that emits the warning, so the registry reports
them once and the server carries on.

What follows it in a healthy log:

```
WARN : Packet ... > No packet handler for type: Drink, EatBody, ...
LOG  : General ...> Steam client ... is initiating a connection.
LOG  : Network ...> Connected new client ... ID # 0.
LOG  : General f:126 ...> SaveAll took 410 ms.
```

The frame counter (`f:126`) advancing after the connect is what tells you a player
is really in the world. If you see that, the join worked.

## Players say the server is lagging

Open the **Resources** card at the top of the dashboard and look at CPU - both
lines. See
[[Resource trends]] for how to read them.

The trap is looking at only one. A server pinned at 100% of a single core is in
serious trouble, but on a four-core machine that reads 25% machine-wide, so the
machine line looks fine. The reverse happens too: something else on the host - a
backup, an antivirus scan, a second server - can flatten the machine while the
game process looks calm.

Check memory in the same place. A server sitting at its `xmx` ceiling for a long
stretch is the pattern behind "just restart it nightly"; [[Configuration]] covers
the heap settings.

Note these are operating system figures. Project Zomboid exposes no tick-rate
that pzctl can read, so healthy resources do not by themselves prove the game
loop is keeping up - they only rule out the most common cause.

## Players cannot join

This warning is not the cause - see above. Work through these instead.

**Is anything reaching the server at all?** Look for `is initiating a connection`
in the log when someone tries. If nothing appears, the traffic never arrives and the
problem is network-side, not server-side:

- The server must be listening. Check both the game port and the UDP port from your
  `.ini` (`DefaultPort` and `UDPPort`).
- Forward **UDP**, not TCP, for both ports.
- Windows Firewall must allow the server's own JVM -
  `<server folder>\jre64\bin\java.exe`. A rule for some other Java installation does
  not count.
- If your ISP uses CGNAT, port forwarding cannot work at all. Compare your router's
  WAN IP against your public IP - if the router shows `100.64-100.127.x`, `172.16-31.x`
  or `10.x`, there is another NAT above you and you need a public IP from your ISP.
- Most online port checkers only test TCP, so one reporting your UDP game port
  "closed" may be telling you nothing.

**Do the builds match?** A server behind the client build can refuse connections.
Check the version line in the log against your client, and see [[Updating]] - note
SteamCMD may need running twice, and that the Steam client's manifest keeps claiming
an update is pending even after a successful one.

**Is a password or whitelist blocking them?** Check `Password` in the `.ini` and the
whitelist - see [[Moderation]].

## Docker: the world lost progress when I stopped the container

The stop grace period was too short. pzctl waits up to 90 seconds for the world to
save; Docker's default is 10, after which it kills the process mid-save.

`docker-compose.yml` sets `stop_grace_period: 120s` for exactly this. If you run the
container by hand, pass `--stop-timeout 120`. See [[Docker]].

## Docker: the Mods tab is empty

pzctl finds Workshop content by walking up from its own location, so the container
has to keep Steam's directory shape - the server under `steamapps/common/`, mods
under `steamapps/workshop/`.

Changing `PZ_SERVER_DIR` to a path outside that shape makes mod discovery find
nothing, with no error. Keep the default unless you have a reason. See [[Docker]].

## Still stuck

Open an issue with your OS, Python version, the action that triggered the problem, and the relevant log output. See `CONTRIBUTING.md`.
