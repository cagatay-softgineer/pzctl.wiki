# Installation

## Requirements

- Python **3.11 or newer**
- An existing Project Zomboid **Dedicated Server** install (the directory containing `jre64\`, `StartServer64.bat`, etc.)

pzctl has no other dependencies.

## Install

Drop the `pzctl/` folder and `PZ-Control.bat` into your dedicated server install directory — the same folder as `StartServer64.bat`.

This repository does not ship the game server itself, only the control layer.

Optionally copy `pzctl.json.example` to `pzctl.json` in that directory to pre-fill settings. If you skip this, the daemon creates `pzctl.json` with defaults and a freshly generated random token on first launch.

## Run

Double-click `PZ-Control.bat`, or from the server directory:

```
python -m pzctl --open
```

The panel is served at <http://127.0.0.1:8077/>.

### Flags

| Flag | Effect |
|---|---|
| `--open` | Open the panel in your browser on startup |
| `--start` | Start the game server immediately |
| `--host 0.0.0.0` | Expose the panel to your LAN (token required from other machines) |
| `--port 9000` | Listen on a different port |
| `--no-schedule` | Ignore timed restarts and backups for this run |

`Ctrl+C` shuts the daemon down, stopping the game server cleanly first.

## First-time setup

1. Start the daemon and open the **Launcher** tab.
2. Set an **admin username and password**.

   The server refuses to boot headless without one — it would sit waiting on an interactive prompt forever. pzctl blocks the start and tells you, rather than appearing to hang.

3. Press **Start**.

   The first boot generates `%USERPROFILE%\Zomboid\Server\servertest.ini` and `servertest_SandboxVars.lua`. Until that happens, the Server INI and Sandbox tabs have nothing to display — this is expected on a fresh install, not a bug.

4. Configure RCON — see [[RCON Setup]]. Set `RCONPassword` and `RCONPort` on the **Server INI** tab, mirror them on the **Launcher** tab, restart, then use the **test** button.

## Where things live

| Path | Contents |
|---|---|
| `pzctl.json` | Daemon settings, next to the server executable. Git-ignored — it holds passwords and your access token. |
| `pzctl-data\logs\` | pzctl's own console capture, one file per day |
| `%USERPROFILE%\Zomboid\Server\` | The game's INI and SandboxVars files |
| `%USERPROFILE%\Zomboid\Backups\` | Default backup destination |
