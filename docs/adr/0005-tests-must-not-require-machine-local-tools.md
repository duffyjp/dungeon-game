# 0005 — Tests may not require a machine-local tool

- **Status:** Accepted
- **Date:** 2026-11-07
- **Deciders:** project owner

## Context

A hard-coded `C:\ffmpeg\bin\ffmpeg.exe` inside `tools/testVideoKit.mjs` took the GitHub Pages
deploy down for an hour: the workflow runs `npm test`, `npm test` includes `test:video`, and a
runner has no ffmpeg (and no git-ignored `sprite_sources/` masters either). The same class of
problem applies to the LAN ComfyUI boxes, which a hosted runner can never reach.

## Decision

**A test may not require a machine-local tool, and may not fail when one is absent.**
Tools resolve an external dependency by probing — `FFMPEG` env var, then `PATH`, then the
known Windows location — and report anything they cannot exercise as a **skip with a
reason**:

```
video kit: 16 passed / 0 failed / 7 skipped: ffmpeg not installed (WebP sprites cannot be decoded)
```

`FFMPEG=off` forces the skip path, so the degradation itself is testable on a machine that
*has* the binary. Nothing in `npm test` may touch the network.

## Consequences

- Skip counts are visible output and are read by whoever ships; a suite that skips
  everything is a problem, just not a red one.
- Coverage differs between a laptop and the runner, so the CI report is not the whole story.
  Tier-2 checks (headless browser) and Tier-3 checks (LAN GPU) are listed separately in
  [`../TESTING.md`](../TESTING.md).
- Tools that generate art must land output in `experiments/` and require an explicit
  promote step, since they cannot run where the game is built.

## Rejected alternatives

- **Install ffmpeg in the workflow** — a 200 MB dependency on every build to test asset
  decoding that the deploy does not perform.
- **Delete the suite** — it is the only thing that proves the keyer round-trips on shipped
  art.
- **`if: always()` with a warning annotation** — silently equivalent to no gate.
