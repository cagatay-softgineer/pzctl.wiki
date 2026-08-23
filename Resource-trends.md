# Resource trends

*Added in v1.3.0. Moved to the top of the dashboard in v1.3.1.*

The **Resources** card sits at the top of the Dashboard tab, above the console,
and charts CPU, memory, disk and network for the last two hours. It is on by
default and needs no configuration.

On a wide screen the four graphs sit side by side; the row becomes two-up and
then single column as the window narrows.

The panel used to show memory as a single live number, which answers "how much
right now" and nothing else. These graphs answer the questions that actually come
up: has memory been climbing all evening, was the machine out of CPU when players
complained, and is the disk about to fill and take the backups with it.

## Reading the graphs

**Two lines, not one.** CPU and memory are each plotted twice:

| Line | Colour | Means |
|---|---|---|
| server | green | the Project Zomboid process |
| machine | blue | everything running on the host |

They answer different questions, and either one alone will mislead you.

A server pinned at 100% of one core is in trouble, but on a four-core machine
that is only 25% machine-wide - the blue line looks calm. Equally, a machine
being flattened by something else entirely (a backup, an antivirus scan, another
game server) shows a high blue line while the green one looks fine. **When
players report lag, look at both.**

The **server** line is scaled against *all* cores, so a single saturated core on
a four-core machine reads 25%, not 100%.

## The windows

The **5m / 30m / 1h / 2h** buttons change how far back the graph reaches.
Samples are taken every 5 seconds and averaged down to fit, so the longer
windows are smoother - a brief spike visible at 5m may be averaged away at 2h.
If you are chasing something short, use 5m.

Two hours is the whole history. Older samples are discarded.

## Hovering

Move the pointer across any graph and the number above it follows the cursor
instead of showing the latest reading, with a tooltip giving the exact time and
both series. That is how you answer "what was it doing when the server hung at
half past nine".

## Gaps

A break in a line means **no reading was taken**, not a reading of zero. Causes:

- pzctl was restarted - history lives in memory and starts over
- the server was stopped, so there was no process to measure
- the metric is not readable on this platform

This distinction is deliberate. Drawing a gap as zero would invent an idle period
that never happened, which is exactly the wrong thing to show someone
investigating a stall.

## What each metric measures

**CPU** - percentage of total processor capacity. The core count is shown beside
the machine figure.

**Memory** - the server's resident memory, and the machine's used memory, both as
a share of physical RAM. The headline number is the server's, in GB. Compare it
against your `xmx` setting: a server sitting at its heap ceiling for a long
stretch is the pattern behind "just restart it nightly" advice. See
[[Configuration]] for the heap settings.

**Disk** - free space on the volume holding your **save directory**, since that
is the one that grows without bound. The header tile turns amber below 10% free.
A full disk does not stop the game server, but it does stop backups, silently -
see [[Scheduling and Backups]].

**Network** - bytes per second in and out, summed across all real network
interfaces (loopback excluded). This is the whole machine, not just the game
server, so anything else using the connection is included.

## Where the numbers come from

No extra dependency and no agent - pzctl reads the operating system's own
counters directly:

| | Windows | Linux |
|---|---|---|
| CPU | `GetProcessTimes`, `GetSystemTimes` | `/proc/<pid>/stat`, `/proc/stat` |
| Memory | `GlobalMemoryStatusEx` | `/proc/meminfo` |
| Network | `GetIfTable` | `/proc/net/dev` |
| Disk | `shutil.disk_usage` | `shutil.disk_usage` |

Where a platform cannot answer, that metric shows a gap rather than a wrong
number, and nothing else in the panel is affected.

## If a graph is empty

**Everything blank right after starting pzctl** - expected. CPU and network are
rates, so they need two samples about 5 seconds apart before the first point
appears.

**The server lines are blank but the machine lines are not** - the game server is
not running. There is no process to measure.

**One metric is permanently blank** - it cannot be read on this machine. Disk and
memory work everywhere; CPU and network depend on the platform counters above.

## Cost

Sampling reads a handful of counters every 5 seconds and keeps about 1,400 rows
in memory. It is not a meaningful load on a machine already running a game
server, and the history is never written to disk.

## Not a tick rate

These are operating system figures. Project Zomboid exposes no health or
tick-rate endpoint that pzctl could ask, so nothing here reports how the *game
loop* is doing - only the resources it is consuming. The same reasoning is why
the port check reports "in use" rather than "healthy"; see [[Troubleshooting]].
