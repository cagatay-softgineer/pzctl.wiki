# Configuration

Everything lives in `pzctl.json`, next to the server executable. Edit it from the **Launcher** tab or by hand — the daemon reads it at startup.

This file is git-ignored because it holds your admin password, RCON password, and access token in cleartext. `pzctl.json.example` shows the shape.

## Full example

```json
{
  "server_name": "servertest",
  "zomboid_dir": "C:\\Users\\<you>\\Zomboid",
  "cache_dir": "",
  "admin_username": "admin",
  "admin_password": "",
  "steam": true,
  "java": {
    "xms": "4g",
    "xmx": "4g",
    "gc": "-XX:+UseZGC",
    "extra_args": []
  },
  "http": {
    "host": "127.0.0.1",
    "port": 8077,
    "token": ""
  },
  "supervisor": {
    "autostart": false,
    "auto_restart": true,
    "max_restarts": 5,
    "restart_window_sec": 900,
    "backoff_sec": [5, 15, 30, 60, 120],
    "stop_timeout_sec": 90
  },
  "rcon": {
    "enabled": true,
    "host": "127.0.0.1",
    "port": 27015,
    "password": ""
  },
  "schedule": {
    "restarts": [],
    "backups": []
  },
  "backup": {
    "dir": "C:\\Users\\<you>\\Zomboid\\Backups",
    "retention": 14,
    "include_config": true
  }
}
```

Note that Windows paths need escaped backslashes in JSON (`C:\\Users\\...`).

## Identity

| Key | Meaning |
|---|---|
| `server_name` | The server name PZ uses, and therefore which profile is active. Determines which config files and save folder are loaded — `servertest` means `servertest.ini` and `servertest_SandboxVars.lua`. Switch it from the Profiles card rather than by hand; see [[Profiles]]. |
| `zomboid_dir` | Your Zomboid data directory, normally `%USERPROFILE%\Zomboid`. |
| `cache_dir` | Optional override for the game's cache directory. Empty means default. |
| `admin_username` / `admin_password` | Required. The server will not boot headless without admin credentials — it would block on an interactive prompt. |
| `steam` | Whether to run with Steam integration enabled. |
| `steamcmd_path` | Path to `steamcmd` for updating the game server. Blank means find it on `PATH`. See [[Updating]]. |
| `steam_app_id` | Steam app to update, default `380870` (the dedicated server). |

## `java`

| Key | Meaning |
|---|---|
| `xms` | Initial heap size. **This memory must actually be reservable or the server will not start.** |
| `xmx` | Maximum heap size. |
| `gc` | Garbage collector flag. Defaults to `-XX:+UseZGC`, which is what the game's own startup script ships with. |
| `extra_args` | Additional JVM arguments, as a list of strings. |

The stock `StartServer64.bat` ships allocating 16 GB. If you are copying values from it, lower them to match your actual RAM — this is a common first-run failure.

## `http`

| Key | Meaning |
|---|---|
| `host` | Bind address. `127.0.0.1` (default) means the panel is unreachable from other machines. |
| `port` | Panel port, default `8077`. |
| `token` | API access token. Leave empty and pzctl generates a random one on first launch. |

See [[Security]] before changing `host`.

## `supervisor`

| Key | Meaning |
|---|---|
| `autostart` | Start the game server as soon as the daemon starts. |
| `auto_restart` | Restart the server after an unintentional exit. |
| `max_restarts` | Restarts allowed inside `restart_window_sec` before pzctl treats it as a crash loop and stops trying. |
| `restart_window_sec` | The window that `max_restarts` is counted over. |
| `backoff_sec` | Escalating delays between restart attempts. |
| `stop_timeout_sec` | How long to wait for a clean shutdown before escalating. |

Crash-loop detection exists so a server that is broken — usually by a bad mod — does not restart forever. When it trips, check the console output; see [[Troubleshooting]].

## `rcon`

| Key | Meaning |
|---|---|
| `enabled` | Use RCON for commands when available. |
| `host` / `port` | Where the server's RCON listener is. Must match `RCONPort` in the server INI. |
| `password` | Must match `RCONPassword` in the server INI. RCON stays disabled server-side while that is empty. |

See [[RCON Setup]].

## Anti-cheat settings

These live in the **server** .ini rather than `pzctl.json`:
`AntiCheatProtectionType1` to `AntiCheatProtectionType24`, boolean, all on by
default. Manage them from the Anti-cheat card on the Server INI tab - see
[[Moderation]].

## `logging`

Controls how much the game server writes to its logs. Both are lists of the game's
`DebugType` category names, applied at launch:

| Key | Becomes |
|---|---|
| `debug` | `-debuglog=<comma separated>` |
| `disable` | `-disablelog=<comma separated>` |

Empty by default, which leaves the server's own defaults alone. See [[Logging]].

## `schedule`

Both `restarts` and `backups` are lists of job objects:

```json
{ "enabled": true, "time": "04:00", "warn_minutes": [30, 15, 5, 1] }
```

| Key | Meaning |
|---|---|
| `enabled` | Whether the job runs. |
| `time` | Daily trigger time, `HH:MM`, 24-hour. |
| `warn_minutes` | Minutes before the event to broadcast an in-game warning. Restart jobs only. |

Jobs are currently **daily only**. See [[Scheduling and Backups]].

## `backup`

| Key | Meaning |
|---|---|
| `dir` | Where backup archives are written. |
| `retention` | How many archives to keep; older ones are pruned. |
| `include_config` | Include the INI, SandboxVars and spawn regions in the archive alongside the save. |

Note that Project Zomboid has its **own** backup system configured in the server INI (`BackupsOnStart` defaults to `true`), which runs independently of pzctl's. See [[Scheduling and Backups]].
