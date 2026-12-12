# ROADMAP.md: ScummVM_SAGA_080

The progress tracker for the V4 port of ScummVM. Keep it current.

## Status

- ScummVM_SAGA_080 2026.4.0.2 (2026-11-27). Joined Apollo Projects on
  2026-12-12.

## Joining Apollo Projects (2026-12-12)

- [ ] **Target and toolchain exception (Willem):** proposed text for the
      hub instructions: "Exception, ScummVM_SAGA_080: a port of upstream
      ScummVM (C++, GPL-3.0+); built with ApolloCrossDev GCC 6.5 for
      `-m68040 -m68881`, with RTG/AHI paths for 68040/68060 machines; only
      the V4 is tested. Upstream ScummVM's AI guidelines apply to anything
      sent upstream."
- [ ] Decide whether to build with `-m68080` for the V4 release.

## Open items

- [ ] Offer the TINSEL big-endian sample fix upstream (human-written
      PR, AI guidelines; TuKo's call).
- [ ] Rebase onto the next ScummVM release when it comes.

## Decisions

- 2026-12-13: Willem forked TuKo1982/scummvm as WDrijver/scummvm-saga;
  this project's files live there.
- 2026-11: native backend without SDL, modelled on the Atari port.
- 2026-12-12: joined Apollo Projects.
