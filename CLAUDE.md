# ScummVM_SAGA_080 (ScummVM for the V4) — project notes

This project is part of **Apollo Projects**: the central project
instructions (knowledge base first, lessons back to it, toolchain
ApolloCrossDev, the test devices, work style) apply here. This file holds
only what is specific to this port.

Read at the start of every session: `ROADMAP.md` (status, open items,
decisions) and `MEMORY.md` (working facts). The port's README is
`.github/README.md` (features, `scummvm.ini` keys, build, source
layout); ScummVM's own docs are `README.md` and `doc/`.

## What this project is

ScummVM 2026.4.0 with a native AmigaOS 3 backend for the V4, released as
**ScummVM_SAGA_080** on Aminet: games full screen on SAGA (16/8-bit,
triple/double/direct buffering), audio on ARNE (AHI fallback), the
launcher in a Workbench window through the SAGA PiP (Picasso96 fallback),
Intuition input, a dos.library file system, Tremor/zlib/libpng.
Developed by Renaud Schweingruber (TuKo).

Repository: **WDrijver/scummvm-saga** (public), Willem's fork of
**TuKo1982/scummvm** (itself a fork of `scummvm/scummvm`), branch
**`amigaos3-port`** (the default). TuKo's repository is the port's
origin: add it as a remote (`git remote add tuko
https://github.com/TuKo1982/scummvm`) and bring his work in from there;
changes for TuKo go to him as pull requests. (`WDrijver/scummvm` is an
unrelated old copy, hence the name.)

The port's code is in `backends/platform/amigaos3/`,
`backends/graphics/amigaos3/`, `backends/mixer/amigaos3/`,
`backends/events/amigaos3/`, `backends/fs/amigaos/amigaos3-*` and
`dists/amigaos3/build-deps.sh`; the full tree is 2.3 GB, so a sparse
checkout of those paths is enough for most work.

## Target and toolchain (exception, see ROADMAP)

- Built with ApolloCrossDev GCC 6.5 (`m68k-amigaos-gcc`, libnix) on a
  Linux host, with `-m68040 -m68881` (`.github/README.md`, "Building"),
  plus 68k assembler routines in the SCUMM engine.
- The RTG and AHI paths exist for 68040/68060 machines; only the V4 has
  been tested.

## Rules

- **ScummVM's AI guidelines** (`AI-GUIDELINES.md`) bind anything that
  goes to upstream ScummVM: no AI (co-)authorship, an `Assisted-by:` tag,
  human-written commit and PR messages, ScummVM's code conventions and
  commit prefixes (`AMIGAOS3:`, `TINSEL:`). Never open an upstream issue
  or pull request without Willem's and TuKo's OK.
- **Commit prefixes** on the port branch follow ScummVM's style
  (`AMIGAOS3: ...`), and every release bumps the `$VER` cookie
  (`ScummVM_SAGA_080 2026.4.0.N`) and gets a tag
  `ScummVM_SAGA_080-<version>`.
- **Game data** is the user's own: never commit or distribute it.
- **Testing:** on a V4 with the user's games; each hand test for Willem
  names the game, the display mode (`amiga_video`, buffering, pixels)
  and the audio path.
- **Keep project files off TuKo's history.** CLAUDE.md, MEMORY.md and
  ROADMAP.md live only on this fork; a pull request to TuKo or upstream
  comes from a topic branch without them. ScummVM's `.gitignore` ignores
  `CLAUDE.md`, so it is tracked with `git add -f`.
- **Public repository:** no lab addresses, tokens or private tool names.
- **Licence:** GPL-3.0 or later (`COPYING`, `LICENSES/`).
