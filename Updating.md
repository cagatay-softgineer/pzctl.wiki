# Updating

Two separate things can be updated, and they are not related:

| What | Where | Covered |
|---|---|---|
| **pzctl itself** | Panel header | Below |
| **The game server** | Launcher tab | [Updating the game server](#updating-the-game-server) |

## pzctl

The version you are running is shown in the panel header, next to the PZCONTROL name, and printed when the daemon starts.

## Checking for a newer version

Press **check** next to the version in the header. If a newer release exists, a badge appears linking to it.

**It only checks when you press it.** pzctl makes no other outbound network request — mod discovery reads your disk rather than the Steam API, and nothing runs on a timer. A background check would quietly turn a tool that works offline into one that phones home, so it is a button you press.

If the machine has no internet, or GitHub is unreachable or rate-limiting, you get a plain message saying so. That is not an error state — a game server host with no outbound internet is a perfectly normal setup.

## Upgrading from the panel

If a newer release is found, pzctl offers to install it.

### Stop the game server first

**The upgrade will refuse while the game server is running.** Applying it restarts the pzctl daemon, and pzctl stops the game server cleanly when it shuts down — so upgrading with players connected would disconnect all of them.

Stop the server, upgrade, then start it again.

### What it changes, and what it does not

Only the `pzctl/` package — the program's own code — is replaced.

| Left alone | Why it matters |
|---|---|
| `pzctl.json` | Your admin password, RCON password and access token |
| `pzctl-data/` | Your console logs |
| Anything else in the folder | Including files that happen to be in the release zip |

Your previous version is **renamed, not deleted**, to `pzctl.previous-<timestamp>` next to the new one. If an upgrade goes badly, stop pzctl, delete the new `pzctl/` folder, and rename that one back.

### You must restart pzctl afterwards

This is the part people miss.

Replacing the files does **not** make the new version run. Python has already loaded the old code into memory and keeps using it until the process ends. The panel tells you this after upgrading, and the version in the header will still show the old number until you restart.

Close pzctl and start it again. Then the header shows the new version.

## Upgrading by hand

You never have to use the panel. Download the zip from the [Releases page](https://github.com/cagatay-softgineer/pzctl/releases), stop pzctl, replace the `pzctl/` folder in your server directory, and start it again.

Keep your `pzctl.json` — it is not in the zip, and replacing the folder does not affect it.

## If something goes wrong

The upgrade validates the download before it touches anything, so a corrupt or interrupted download leaves your install exactly as it was. If it reports a problem, nothing has changed and you can simply try again.

See [[Troubleshooting]] if pzctl will not start after an upgrade — the `pzctl.previous-*` folder is your way back.

---

# Updating the game server

The **Server update** card on the Launcher tab updates Project Zomboid itself, through SteamCMD.

This is separate from updating pzctl. Updating one does not update the other.

## What you need

SteamCMD must be installed. pzctl looks for it in this order:

1. The *steamcmd path* box on the Launcher tab (`steamcmd_path` in `pzctl.json`), if you have set one
2. Your `PATH`
3. The usual install locations

| | Checked |
|---|---|
| Windows | `C:\steamcmd`, `C:\Program Files\steamcmd`, `C:\Program Files (x86)\steamcmd`, `%USERPROFILE%\steamcmd`, and beside your server install |
| Linux | `~/steamcmd`, `~/Steam`, `/usr/games`, `/usr/bin`, `/usr/local/bin`, `/opt/steamcmd`, and beside your server install |

That third step exists because **SteamCMD adds nothing to your `PATH`.** It ships as a zip you extract yourself, so a perfectly normal install is invisible to a `PATH` lookup. Before v1.3.2 pzctl only checked the first two and reported "steamcmd not found" on machines that plainly had it.

If it still is not found, the error names the places it looked. Set *steamcmd path* to the full path of the executable and it will be used exactly as given.

It uses Steam app **380870**, the dedicated server. Anonymous login is used, so you do not need to own the game on the machine.

## Stop the server first

The update will refuse while the server is running. SteamCMD replaces files the running server has open, which is a good way to corrupt an install.

## What it protects you from

**A backup is taken before anything is downloaded.** A bad update is exactly when you want one, and exactly when people find they do not have one. If you have no world yet, that is fine — a fresh install is not treated as a failure.

**It checks the directory first.** This one matters more than it sounds. SteamCMD does not complain if `force_install_dir` points somewhere unexpected — it quietly installs a *second, complete copy* there and reports success. You would be left with an untouched old server and a brand new one somewhere you did not intend, with no error to explain it.

So pzctl refuses to run unless the target directory carries the marks of a real Project Zomboid server install — `StartServer64.bat`, `start-server.sh`, `jre64` and similar. If you see that refusal, pzctl is not installed inside your server directory. See [[Installation]].

## Watching it work

Progress appears in the **Dashboard console**, tagged `steamcmd`, exactly as SteamCMD prints it. An update can take several minutes, and the card shows elapsed time while it runs.

The card names the stage, because the first one is silent. **Backing up the world happens before SteamCMD is launched**, and on a large world that is minutes during which SteamCMD has printed nothing at all:

```
backing up the world first (34s)
updating - see console (112s)
```

When it finishes, the card names the backup it took, so you know what to restore if the update goes badly.

## SteamCMD may need running twice

**The first run can update SteamCMD itself and stop there, without touching the game at all.**

Its output ends with something like:

```
[----] Installing update...
[----] Update complete, launching Steamcmd...
```

That is SteamCMD upgrading its own bootstrap, not your server. It exits successfully, so it looks like the job is done — but nothing was installed. Run it again and the second run does the real work, ending with:

```
Success! App '380870' fully installed.
```

This mostly happens on a fresh SteamCMD, or one that has not been used for a while. If an update finishes suspiciously fast and the server still behaves as though it is on the old build, this is why: run it once more.

## Checking which build you actually have

There are **two** manifest files, and they disagree by design.

| File | What it says |
|---|---|
| `steamapps/appmanifest_380870.acf` (Steam's own folder) | Ignore it — it can sit on an old build forever |
| `<server folder>/steamapps/appmanifest_380870.acf` | **The real one** |

Because pzctl (and any sensible manual command) uses `force_install_dir`, SteamCMD keeps its own manifest **inside the install directory**. The Steam client's copy is not updated and will keep reporting an update as pending.

Look for `buildid` in the one inside your server folder. If it matches `TargetBuildID`, you are current.

The simplest check of all is the server log after a boot:

```
LOG  : General  ...> version=42.20.3 70207f62e0 demo=false.
```

## What it does not touch

Your world, your `servertest.ini`, your SandboxVars and your mods. SteamCMD replaces the server's own files; everything of yours lives in your Zomboid folder and is left alone.

## Afterwards

Start the server again from the panel.

**Keeping the server current matters** because Steam updates game clients automatically and dedicated servers it does not. Left alone, your server drifts behind your players' clients, and a large enough gap stops them connecting.

Confirm the update took effect from the version line in the log after a boot, not from the Steam client's manifest:

```
LOG  : General  ...> version=42.20.3 70207f62e0 demo=false.
```

If players still cannot join, work through [[Troubleshooting]] rather than assuming the build is at fault — a version gap is only one of several causes, and the log warning that looks most alarming (`No packet handler for type`) is a normal message that appears on every server.

If it will not start at all after an update, check the **Logs** tab — and remember a backup was taken just before, so [[Scheduling and Backups]] has your way back.
