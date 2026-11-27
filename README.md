# Victory-suri-NVIDIA

[![CI](https://github.com/insidergaminggg-byte/Victory-suri-NVIDIA/actions/workflows/ci.yml/badge.svg)](https://github.com/insidergaminggg-byte/Victory-suri-NVIDIA/actions/workflows/ci.yml)

A fork of [VIctory](https://github.com/Marvisak/VIctory), the compatibility
layer that runs an Xbox Series title natively on Windows from files the user
supplies, tuned for NVIDIA cards.

> **No game files are included or provided.** This repository holds no game
> code, assets, keys, saves or build output. You need your own legally
> obtained copy of the title. This project is not affiliated with or endorsed
> by the title's developer or publisher.

## What this is

The title's x86-64 code runs unchanged inside VIctory's process. VIctory
supplies the platform underneath it (loader, runtime services, Direct3D 12 back
end, shader recompiler) and converts the title's data on the user's machine.
See [docs/architecture.md](docs/architecture.md).

This build is **not written from scratch**. It is the play13 build
(2026-11-26), made of three layers:

- **Base:** upstream VIctory as carried by the cool_fox fork.
- **Ported:** fixes and features from about a dozen public forks (VIctory
  upstream, avatarmanz, Belobug, mavis, trustno1, xeltax, jman, Vice-Tay,
  VI-BR-PORT and others). Each was reviewed and tested, and most sit behind a
  switch that is off by default.
- **Own work:** about 70 commits of NVIDIA memory and residency tuning,
  measurement tooling, and the merges needed to make the ports work together.

The source was exported from commit `59cc8d7d` without its history.

## My PC

This is the machine the fork is played on:

| Part | |
|---|---|
| CPU | Intel Core i7-12700KF |
| RAM | 32 GB DDR5 |
| GPU | NVIDIA GeForce RTX 5080 |
| Ray tracing | **on**: the title's own ray-traced indirect light (`-RayTracing`, which sets `VICTORY_BVH_BUILDER=1`) |
| Frame rate | **up to 25 fps**, with ray tracing on |

How it is started on this PC:

```powershell
scripts\play.ps1 -Exe "<your copy>\<the title's executable>" -RayTracing
```

## Status

**Playable, but not smooth yet.** On the RTX 5080 above, with ray tracing on,
it has reached 25 fps. The figures below were measured on the PC
the switch set was tuned on (i9-12900F, RTX 3080 10 GB, 32 GB RAM, Windows 11,
1920x1080, Series S profile, ray tracing off, same open-world route), not on
the RTX 5080 above.

| | play12, default switches | **play13, tuned switches** |
|---|---|---|
| Average frame rate | 3-4 fps | **13.1-13.4 fps** |
| Frame time p50 / p95 | 208 / 374 ms | **70-74 / 104-121 ms** |
| 1% low | 1.8 fps | **4.9-5.4 fps** |
| Cost per 1,000 draws | 36-42 ms | **10.9-11.6 ms** |

The goal is a stable 30 fps. What limits it now, and how the gain was found,
is in [WRITEUP.md](WRITEUP.md).

## Requirements

- Windows 10 or 11, x64, a CPU with AVX2.
- A Direct3D 12 GPU with shader model 6.6 and mesh shaders. This fork is
  played on an RTX 5080 with ray tracing on (see [My PC](#my-pc)); its memory
  tuning was measured on an RTX 3080 10 GB.
- Rust through [rustup](https://rustup.rs) (`winget install --id Rustlang.Rustup -e`).
  The first `cargo` command fetches the toolchain pinned in
  [rust-toolchain.toml](rust-toolchain.toml).
- The MSVC C++ build tools: Visual Studio or its Build Tools with the
  "Desktop development with C++" workload.
- Several GiB of free Windows commit at startup. If `crashes.log` reports
  Windows error 1455, close other programs or enlarge the paging file.

## Build

```powershell
cargo build --profile diag -p victory --features diagnostics   # target\diag\victory.exe
```

The `diag` profile is release code generation plus the diagnostics switches,
and it is the build all measurements are of. A plain release build is
`cargo build --release --locked -p victory` (`target\release\victory.exe`).

## How to run it

1. Point VIctory at your own files. Every path must be outside the repository.

   ```powershell
   copy victory.example.toml victory.toml   # then edit the paths in it
   cargo run -p victory -- config           # check them
   ```

2. Start the title with the settings this fork is played with:

   ```powershell
   scripts\play.ps1 -Exe "<your copy>\<the title's executable>"
   ```

   | Option | Effect |
   |---|---|
   | `-Safe` | without the newer, faster paths: the first thing to try when something is wrong |
   | `-RayTracing` | the title's own ray-traced indirect light: lit interiors, about a third slower |
   | `-Fsr4K quality\|balanced\|performance` | PC FidelityFX upscaling to 3840x2160 |
   | `-Build diag\|release` | which build to run (default `diag`) |
   | `-More @{VICTORY_PANEL='1'}` | any other switches, such as the on-screen performance panel |

   Run it from a normal window, not as administrator.

`Play-VIctory.cmd` is a one-click launcher for a release build with the
`pareto-residency` switch set. Set `VICTORY_GAME_DIR` to the folder with your
own copy first.

Saves, settings and `crashes.log` go to `%LOCALAPPDATA%\victory\data`, and
converted data to `%LOCALAPPDATA%\victory\cache`. Both can be moved in
`victory.toml`.

**Input:** XInput pads. With no pad connected, the keyboard stands in for one:
W A S D and I J K L are the sticks, the arrows are the D-pad, Enter / Backspace
/ X / Y are A / B / X / Y, Q / E and Z / C are the shoulders and triggers, and
Esc / Tab are Menu / View.

## Tests

None of the tests need game data.

```powershell
cargo test --workspace --exclude victory-gpu --locked
cargo test --release -p victory-gpu -- --test-threads=1   # needs a real D3D12 card (SM 6.6)
```

CI runs Clippy and the first suite, with and without diagnostics, on every
push. GitHub's runners have no GPU, so the `victory-gpu` tests run only
locally.

## Asset policy

Nothing from the title, or from any other proprietary source, is ever
committed. Everything derived from it is built on the user's machine, outside
the repository. Install the check that enforces this on every commit:

```powershell
cargo xtask install-hooks
```

The rules, and the one exception (the BCPack format's constant tables), are in
[docs/asset-policy.md](docs/asset-policy.md).

## Repository layout

| Path | Role |
|---|---|
| `apps/victory` | command-line front end (`victory run`, `translate`, `inspect`, `config`, ...) |
| `crates/victory-loader` | prepares, maps, binds and starts the title image |
| `crates/victory-hle` | console API implementations and host pass-through |
| `crates/victory-gpu` | D3D12.X objects, command lists and GPU memory on host D3D12 |
| `crates/victory-shader` | Xbox shader containers to host shaders (DXIL) |
| `crates/victory-formats` | texture layouts, BCPack, audio codecs |
| `crates/victory-pipeline` | converters and the content-addressed cache |
| `crates/victory-game` | title-specific formats, build identities and hooks |
| `crates/victory-core`, `victory-pe` | config, logging, the asset guard; PE reading |
| `xtask` | asset-policy check and git hooks |
| `scripts` | launchers |

## Further reading

- [WRITEUP.md](WRITEUP.md): what this fork changed, measured, and what comes next.
- [docs/architecture.md](docs/architecture.md): how the parts fit together.
- [docs/README-fxceless.md](docs/README-fxceless.md): the earlier fork's README,
  with the full command list and the debugging switches.
- [docs/findings.md](docs/findings.md): what was learned on an RX 7900 XTX.
- [docs/replay.md](docs/replay.md): recording one frame's GPU work and replaying it.
- [docs/fork-ray-tracing.md](docs/fork-ray-tracing.md): the title's ray tracing
  and what has been built for it.
- [docs/bug-journal.md](docs/bug-journal.md): the GPU residency bug journal.

## Credits

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the base of everything here.
- The cool_fox fork, and the authors of every fork whose work is ported
  here (listed above). Further credits are in
  [docs/README-fxceless.md](docs/README-fxceless.md#credits).

## License

GPL-3.0-or-later, like upstream. See [LICENSE](LICENSE). Keep the licence when
you share this code.
