# Roadmap

Planned work is tracked on the [pzctl roadmap project board](https://github.com/users/cagatay-softgineer/projects/2) — 38 issues across 11 milestones, sequenced into phases.

Every issue traces to a documented Project Zomboid server capability rather than a guess.

## Phases

**Phase 1 is complete.** Shipped: the test suite (#12, with CI running on every push and pull request), the backup restore workflow (#4), and the game log viewer (#6).

**Phases 1 and 2 are complete.** Shipped so far: the test suite and CI (#12), backup restore (#4), the game log viewer (#6), live config changes (#23), kick/ban moderation (#2), whitelist management (#1) and the mod update check (#31).

Phase 3 is under way: crash diagnosis (#7) has shipped. It is the largest block - the bulk of the remaining operational work.

| Phase | Focus |
|---|---|
| **1 - Safety net** ✅ | Tests, backup restore, log viewing — all shipped |
| **2 - Daily value** ✅ | Live config, kick/ban, whitelist, mod update check - all shipped |
| **3 - Depth** | The bulk of operational features |
| **4 - GM tools** | Event-running and world manipulation |
| **5 - Big lift** | Cross-platform support |

Tests come first because several queued features modify the line-preserving INI and SandboxVars writers, where a silent bug corrupts someone's server config rather than throwing an error.

## Milestones

| Milestone | Theme |
|---|---|
| Player & Moderation Tools | Whitelist, kick/ban, access levels, anti-cheat |
| Backup & Recovery | Restore workflow, off-host destinations |
| Diagnostics & Logs ✅ | Game log viewing, crash diagnosis, verbosity — complete |
| Scheduling & Notifications | Flexible job scheduling, Discord webhooks |
| Mods & Workshop | Update detection, load-order linting |
| Reliability Hardening | Test suite, Linux/macOS support |
| Remote Access | Cloudflare Tunnel |
| Game Master Tools | Spawning, teleport, weather, hordes |
| Live Configuration | Changing options without a restart |
| Performance & Monitoring | JVM tuning, health checks |
| Server Lifecycle | SteamCMD updates, multiple world profiles |

## Notable dependencies

- **#35 blocks #36, #37, #38** — the GM pickers all need the game-data catalog
- **#23 → #24** — drift detection only matters once live config changes exist
- **#4 before #29** — a bad SteamCMD update is exactly when restore is needed
- **#12 before #13** — do not port to a second platform without tests

## Open questions

Some planned work rests on things that could not be confirmed from documentation and need checking against a real install:

- ~~**Item icons** and the `.pack` question~~ — **resolved.** A dedicated server ships no textures at all: no textures directory, no item PNGs, no `.pack` archives. No pack parser is needed, and no icons are possible. The GM pickers are name/ID only. See [[Game data]].
- **The `-statistic` startup flag.** No source documents its output format, and community reports say it was dropped from the stock startup script. Its replacement for health monitoring is the perf log plus port-liveness checks.

## Contributing

See `CONTRIBUTING.md`. The constraints that apply to everything:

- Standard library only — no new dependencies without discussion
- Config writers must keep preserving comments, key order, and unknown keys
- Game metadata is read at request time, not copied into pzctl
