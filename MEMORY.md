# MEMORY.md: ScummVM_SAGA_080 working facts

Facts that change; rules are in CLAUDE.md, plans in ROADMAP.md. Started
2026-12-12 at the import into Apollo Projects; there was no CLAUDE.md,
AGENTS.md or old local Claude memory for this port.

## State (2026-12-12)

- Port version **2026.4.0.2** (2026-11-27): DOS locks freed at exit,
  robust child stop. 2026.4.0.1 (2026-11-27) is the first release of the
  native backend. Later the same day: plain-text volume paths in
  `scummvm.ini`, libpng for the launcher grid view, the port README.
- `amigaos3-port` is ScummVM 2026.4.0 plus 6 commits (one of them a
  TINSEL big-endian fix that could go upstream; branch
  `tinsel-be-sample-tag`). Upstream `master` is 4,732 commits ahead.
- The port's commits carry a Claude `Co-Authored-By:` trailer, which
  ScummVM's AI guidelines do not accept upstream.
- Willem has read access on TuKo1982/scummvm; on 2026-12-13 he forked
  it as **WDrijver/scummvm-saga** (all three branches). `WDrijver/scummvm`
  is an unrelated old copy (not a fork, last push 2023-01-19).
- ScummVM's `.gitignore` ignores `CLAUDE.md` (upstream keeps agent files out);
  it was added with `git add -f`.
- Local sparse clone on the MacMini: `~/ApolloProjects/scummvm` (root
  files and `backends/platform/amigaos3/`); remotes `origin` = the fork,
  `tuko` = TuKo1982/scummvm.
