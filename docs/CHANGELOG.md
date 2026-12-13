# Changelog

Notable changes, newest first. History is grouped by what a player or a contributor would
notice; `git log` has the commit-level detail. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); this project has no release tags yet, so
entries are dated by the day they landed on `main`.

## Unreleased — 2026-11-07

### Added
- **Menu backdrop is a live depth.** A real generated crypt orbits behind the card (one
  turn in ~100 s), torches flicker, standing monsters breathe. `?orbit=0` and
  `?menuworld=0` for QA.
- **Fullscreen on the gesture that starts a run**, with a Settings toggle and `?fullscreen=0`;
  `V` toggles, `Esc` leaves. iOS Safari cannot do this, and says so.
- **Frame profiler and A/B knobs**: `?profile=1` (p50/p95/p99/max, CPU vs submit, draws,
  programs), `?noscene=1`, `?ratio=`, `?lights=`, `?disp=`, `?aa=0`.
- **Docs**: `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `docs/TESTING.md`,
  `docs/DEPLOYMENT.md`, `docs/ASSET_LICENSES.md`, `docs/ROADMAP.md`, `docs/adr/`,
  issue and PR templates.

### Fixed
- **~1 s stall at level entry** eliminated by uploading textures and compiling shader
  variants during loading (`[gpu] depth 1: 596 textures, 38 programs in 0.4s`).
- **Shader recompiles mid-fight** (programs climbing 12 → 40 while playing): effects now
  share one quad and never dispose their materials, and are prewarmed before play.
- **Invisible monsters** — a grace-period bound and a test that had been hiding the bug.
- **Standing monsters no longer swap to a second illustration**; they draw their walk-cycle
  frame and keep breathing.
- **Sound bank decoded before play**; music cues warmed in the background so a new track
  starts at sample one.
- **Load race exposed by the menu screenshots** — assets a depth will draw are warmed before
  the level exists.
- Minimap repaint throttled to 20 Hz.

### Changed
- `test:video` no longer requires ffmpeg on the runner: it probes and reports skips. This
  had been failing every Pages build.

## 2026-11-06

### Added
- **Sprite animation shipped**: 49 boomeranged animated-WebP clips (walk + attack for all
  23 enemy drawings, flee for the three spiders), 4.6 MB, decoded per frame with WebCodecs
  and switched off entirely where the API is missing. Generation on Wan 2.2 with measured
  gates for motion, identity and turning.
- **Animation anchors** (`assets/anim/manifest.json` + `bodyRectFor`) so a creature keeps its
  on-screen size between still and animated frames.
- **Real alpha channels** for the sprite set, replacing the magenta chroma field: 49
  billboards batched, measured, and promoted behind a silhouette-overlap gate (`--min-iou`,
  default 0.9) with `_chroma_v1/` backups.
- **Per-depth asset loading behind a progress card**, plus background warming of the next
  band.
- **Lossy packing** for opaque art (`pack:lossy`, PSNR-floored) and enemy stills
  (`pack:stills`).
- **Asset audit** (`qa:assets`) wired into `check:build` as `--check`; removals archive
  provenance to `assets/images/removed.json`.
- **Sound-effect bank**: 35 events generated with Stable Audio 3, measured for clipping,
  dead air, hard cuts and length, level-matched to −6 dBFS. WebAudio recipes remain the
  fallback.
- **Soundtrack**: replaced the MiniMax-generated attempt with the owner's own ACE-Step 1.5
  cues, re-encoded, level-matched to −20 dBFS mean, biome-selected by filename prefix with a
  1.2 s crossfade; `credits.json` ships in the build.
- **Wall displacement mapping** with the vertex cost measured before shipping, plus `?bump=`
  and `?disp=` A/B controls.
- GitHub Pages deploy: test → build → publish, plus a `strata-site` artifact for other hosts.
- **File-name case audit** (`test:case`) so a hosted build cannot 404 an asset.

### Fixed
- Fresh animation clips could be invisible because of how they were addressed; clips are now
  addressed by path.
- Screenshot runs collided on a fixed port; `pageShot` can now photograph a running server.

## 2026-11-05

- Project start: seeded procedural maze, first-person three.js renderer, HUD, loot and
  quality system, combat, enemy families and tiers.
- Torches attached to walls; two missing assets generated.
- First pass converting sprite placeholders into real 3D prop geometry.
- Ammo (arrows) and ranged-attack balance added.
