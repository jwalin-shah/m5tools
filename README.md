# M5 Tools · Apple Silicon telemetry

I built three tools to answer different questions about my M5 Pro. [m5mon](m5mon/main.go) shows what is happening now. [m5logd](m5logd/main.c) keeps a compact history. [m5fand](m5fand/main.c) controls the fans separately and requires elevated privileges.

## What earns a log entry?

Suppose the last recorded CPU temperature was 58 °C and the GPU reading stays constant. The logger compares integer temperatures with the **last recorded value**. The example below shows why two small changes can produce one record.

| CPU reading | Change from last record | Logger decision |
| --- | --- | --- |
| 59 °C | +1 °C | Skip the temperature record |
| 60 °C | +2 °C | Write the CPU and GPU pair |
| 61 °C | +1 °C | Skip because 60 °C is now the reference |

The fan channel uses the same idea with a 100 RPM threshold. When either fan crosses it, the logger writes both speeds. Other channels have their own rules.

[Build and check the tools](#build--test) · [Inspect the sampling loop](m5logd/main.c#L198-L215)

## Architecture & Dataflow

```
                        ┌─────────────────────────────────────────────┐
                        │  AppleSMC (IOKit) — temps, fans, power keys │
                        └───────┬─────────────────────────────┬───────┘
                    smc -l / -k │ reads & writes              │ smc -f / -l
                                ▼                             ▼
                 ┌──────────────────────────┐   ┌──────────────────────────┐
                 │ smc CLI                  │   │ sysctl / mach kernel     │
                 │ (vendored in smc/,       │   │ interfaces               │
                 │  GPLv2, IOKit framework) │   │                          │
                 └──────────┬───────────────┘   └──────────┬───────────────┘
                            │ ~/.local/bin/smc (deployed binary)
            ┌───────────────┼──────────────────────────────┼─────────────────┐
            ▼               ▼                              ▼                 ▼
 ┌────────────────────┐ ┌────────────────────┐ ┌────────────────────┐ ┌──────────────┐
 │ m5fand (C99, root) │ │ m5logd (C99, user) │ │ m5mon (Go, stdlib) │ │  vm_stat, ps, │
 │ 2 s loop:          │ │ 2 s loop:          │ │ TUI 2 s refresh or │ │  sysctl, pmset│
 │  Tp*/Tg* temps →   │ │ CPU/mem/thermal/   │ │ one-shot -json     │ │  ioreg probes │
 │ peak → hysteresis  │ │ temps/fans → write │ └────────────────────┘ └──────────────┘
 │ → sigmoid curve    │ │ delta records only │          ▲
 │ → F0Tg/F1Tg RPM    │ └────────┬───────────┘          │ shells out to smc
 └─────────┬──────────┘          ▼                       │ + 10 more commands
           ▼           ~/Library/Logs/m5logd.m5l         │ per 2 s tick
 ~/Library/Logs/       (32-byte "M5LOGv2" header,        ▼
  m5fand.log            7-byte delta record headers)  stdout/JSON
```

**Dataflow per component:**

- **`m5fand` (C99, `clang -std=c99`, runs as root).** Every 2 seconds it runs
  one `smc -l` call, parses the max temperature for CPU die sensors
  (`Tp*` prefix) and GPU die sensors (`Tg*` prefix), takes the hotter of the
  two, snaps it to a 2 °C grid, applies hysteresis (hold 3 steps when cooling,
  2 steps when heating), looks up a 30-point sigmoid fan curve
  (`cv_t`/`cv_h`/`cv_s` arrays in `m5fand/main.c`), and writes the target RPM
  to both fans via SMC keys `F0Tg`/`F1Tg` (first forcing fan mode with
  `w1("F0md",1)`/`w1("F1md",1)` at startup). Logs `cpu | gpu | rpm` lines to
  `~/Library/Logs/m5fand.log`.
- **`m5logd` (C99, links `-lm`, runs as the user).** Every 2 seconds it reads
  P/E cluster utilization (`hw.perflevel0/1.cpu_usage` via sysctl), memory
  pressure (`host_statistics64` + `vm.page_free_count` + `vm.swapusage`),
  thermal pressure (`kern.temperature.thermal_pressure`), and CPU/GPU die
  temps + fan RPM via `smc -l`/`smc -f`. It writes **only deltas** to
  `~/Library/Logs/m5logd.m5l` — a custom M5LOGv2 binary log.
- **`m5mon` (Go 1.26.4, standard library only).** An interactive ANSI TUI with
  a 2-second refresh rendering per-core temps, fan speeds, memory, load,
  battery, top processes, and zombie/stuck detection — or a one-shot
  `-json` report (`SystemReport` struct) for scripting. Not a daemon; no
  LaunchAgent ships for it.
- **`smc` (vendored C, GPLv2).** The classic smc command-line tool
  (`smc/smc.c`, `smc/smc.h`, IOKit framework, key-info cache with
  `OSSpinLock`). All three tools above shell out to the **installed** binary
  at `~/.local/bin/smc`; see Known Limitations for the vendored-vs-deployed
  gap.

## Components

| Component | Language | Privilege | Persistence |
|---|---|---|---|
| `m5fand/` | C99 (`-Wall -Wextra -pedantic -O2`) | root LaunchDaemon | `launchd/com.jwalinshah.m5fand.plist` |
| `m5logd/` | C99 (`-lm`, mach/sysctl APIs) | user LaunchAgent | `launchd/com.jwalinshah.m5logd.plist` |
| `m5mon/` | Go 1.26.4, stdlib only | user, interactive | none (TUI / `-json` one-shot) |
| `smc/` | C, IOKit framework | build-time dependency of the deployed `smc` binary | not built by top-level `make` |

### Fail-closed sensor safety

`m5fand` treats sensor failure as a thermal emergency, never as a reason to
run quiet:

- **No `smc` binary** → it prints a FATAL error and exits 1 at startup; macOS
  reverts to its own fan management rather than running blind at minimum RPM
  (`97b4a6e fix: m5fand failsafe — exit if smc missing`).
- **Zero-temp reads** (sensor glitches returning 0 °C) → a 3-strike counter;
  on the third consecutive zero cycle it forces both fans to the curve maximum
  (5269 RPM) and exits 1 (`2ba614d fix: 3-strike failsafe — ignore startup
  zero-temp blips`).

## Engineering Decisions & Rejected Alternatives

### C99 daemons + Go stdlib TUI, not a single language or framework

The daemons are ~150–220 lines of C99 each, compiled with `cc` directly
against POSIX and mach/sysctl headers — no dependency manager, no runtime,
no GC. The interruptibility and durability concerns are trivial in that
shape: `m5logd` is a `while(1) { sample; delta-check; fwrite; fflush; sleep(2); }`
loop and its on-disk format is byte-stable. The interactive monitor, by
contrast, is string-parsing and rendering heavy (regex over `smc`/`vm_stat`/`ps`
output, ANSI escape rendering, sorted process tables) — a single-file Go
program using only the standard library gives `go vet` static checking and
JSON encoding for free. Rejected: Swift (ties the daemons to an Xcode
toolchain for a hotpath that must survive OS upgrades), Rust (toolchain
weight for a 200-line daemon), and a unified-Go rewrite (rewriting the SMC
failsafe paths that already proved themselves in production buys nothing).

### Binary delta log (M5LOGv2) instead of text logs

`m5logd` writes a 32-byte header (`"M5LOGv2"` magic + `kern.boottime`) and
7-byte record headers (4-byte µs delta, 1-byte type tag, 2-byte length) with
typed payloads — record types 1–5 for CPU cluster util, memory, thermal
pressure, temps, and fan RPM. A record is only emitted when its value
actually changes, with per-channel thresholds (±50 MB memory, ≥2 °C temp,
≥100 RPM fan). The result measured in production is **~100 records/day at
idle vs ~43k lines for a text log at the same 2 s cadence** (header comment,
`m5logd/main.c`). The format evolved from M5LOGv1: commit `c512be5
(feat: m5logd v2)` added `REC_TEMP`/`REC_FAN` records so CPU/GPU die temps
and fan RPM are captured alongside utilization. Rejected: line-delimited JSON
or syslog (write amplification and rotation churn at 2 s cadence), and
time-series databases (a daemon dependency for a single-host 100-row/day
signal). The tradeoff — a reader tool (`m5log`) must understand the format —
is tracked in the wayfinder tickets below.

### Root/user launchd split, not one root daemon

`m5fand` runs as **root** (`UserName` key in `com.jwalinshah.m5fand.plist`)
because writing SMC fan keys requires it. `m5logd` runs as the **user**
(`exec ${HOME}/.local/bin/m5logd` in `com.jwalinshah.m5logd.plist`) because
read-only sysctl/mach probes don't. Rejected: running the logger as root too
(it would put a continuously-writing log file owned by root in the user's
`~/Library/Logs`), or running the fan daemon as the user (SMC writes would
silently fail). This follows least-privilege: only the ~150-line control loop
that mutates hardware gets UID 0. Both plists are `RunAtLoad` + `KeepAlive`
so a failsafe exit triggers an immediate `launchd` restart, and the plists
are versioned in this repo as the authoritative copies (deployed via Nix
`configuration.nix` in the dotfiles repo).

## Real Problems & Known Limitations

- **Fan curve is compile-time.** The 30-point sigmoid
  (1382 RPM @ 30 °C → 5269 RPM plateau from 68 °C up, 2 °C steps) is a static
  C array; changing acoustics/thermals requires edit → `make` → `make install`
  → `launchd` restart. Wayfinder ticket 🔴 #1: move the curve to a config
  file read at startup.
- **`m5mon` shell-out overhead.** Each 2-second tick spawns a dozen external
  processes — three `smc -l` calls (one in `readSMCall`, one per
  `readSMCuint16` for `AP2u`/`AP3u`), plus `vm_stat`, three `sysctl` calls,
  two `ps` calls, `pmset`, `system_profiler`, and `ioreg` via `sh -c`. Fine
  at idle, non-trivial under load. Wayfinder 🟡 #3: batch SMC queries into
  one invocation per tick.
- **Vendored `smc/` vs deployed `~/.local/bin/smc` runtime detection.**
  The daemons never speak to IOKit directly; both C daemons and `m5mon`
  resolve the **installed** `smc` binary at runtime (`$HOME/.local/bin/smc`,
  then `which smc`, then `/usr/local/bin/smc`). The in-tree `smc/` directory
  is the GPLv2-licensed source the deployed binary was built from, but the
  top-level `Makefile` does **not** build it (`TOOLS = m5fand m5logd m5mon`),
  so the deployed binary and this source can drift apart. If no `smc` is
  found, `m5fand` fails closed (exit 1); `m5logd` falls back to a
  `/usr/local/bin/smc` path without an executability check (all sensors read
  as unavailable); `m5mon` degrades to zeroes for SMC-backed fields.
- **No unit tests for the C daemons.** `make test` for `m5fand`/`m5logd`
  only asserts the binary exists and is executable; `m5mon` also runs
  `go vet ./...`. Fan-curve math, delta-encoding thresholds, and sensor
  parsing are verified manually on real hardware. Wayfinder 🟡 #2.
- **`m5log` reader not in this repo.** The `.m5l` binary format is
  unreadable without the separate `m5log` tool (wayfinder 🔵 #4); losing it
  strands the telemetry history.
- **Path skew between Makefile and plist.** `m5fand/Makefile` installs to
  `~/.local/bin/m5fand`, but `com.jwalinshah.m5fand.plist` launches
  `/usr/local/bin/m5fand`. Deploys must reconcile both.
- **No CI and no generic port.** This repo targets one machine class
  (M5 Pro sensor keys `Tp*`/`Tg*`/`TPD*/TVD*`, key `AP2u`/`AP3u`,
  `MAX_RPM 5269.0`). On other Apple Silicon Macs, the sensor key map must be
  re-derived.

## Build & Test

Requires macOS on Apple Silicon, Xcode Command Line Tools (`cc`, `codesign`),
and Go 1.26.4.

```sh
make            # build all three tools (m5fand, m5logd, m5mon)
make test       # per-tool checks: binary exists+exec; m5mon also runs go vet ./...
make -C m5fand  # build a single tool (same for m5logd, m5mon, smc)
make install    # copy to ~/.local/bin/ and codesign --sign - --force
make clean
```

Verified on this branch: `make` and `make test` pass — `m5fand` and `m5logd`
compile cleanly under `-std=c99 -Wall -Wextra -pedantic -O2`, and `m5mon`
builds with `go vet` green. `install` codesigns each binary (`codesign --sign - --force`) because
macOS 26 refuses to execute unsigned copies (`383d9ab`).

To run `m5mon` interactively after install: `m5mon` (TUI) or `m5mon -json`
(one-shot JSON report with keys `sensors`, `cluster_utilization`, `memory`,
`battery`, `top_processes`, `anomalies`, …).

## Repository layout

```
m5fand/   root fan daemon (main.c, Makefile)
m5logd/   user telemetry logger (main.c, Makefile), M5LOGv2 writer
m5mon/    Go TUI + -json reporter (main.go, go.mod, Makefile)
smc/      vendored GPLv2 smc CLI source (source of deployed ~/.local/bin/smc)
launchd/  authoritative launchd plists (m5fand root, m5logd user)
docs/     agent operating notes
wayfinder/map.md  living map: current state, sharp edges, tickets
```
