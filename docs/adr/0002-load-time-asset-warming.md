# 0002 — Warm every asset a depth needs before it plays

- **Status:** Accepted
- **Date:** 2026-11-07
- **Deciders:** project owner

## Context

Assets were fetched just-in-time. The first wraith of a new tier, the first wall of a new
biome and the first step of any animated monster each downloaded and decoded **mid-fight**.
Profiling found a related cost the network panel could not show: three.js uploads a texture
on first draw and compiles a material on first use, which put a **1078 ms stall on level
entry** and left shader programs climbing from 12 to 21 during combat. Even a cached file
pays a `304` revalidation: 56 ms for one 26 KB effect.

## Decision

A depth computes what it will draw before it exists, and pays for it behind a progress card.

- `src/world/levelAssets.js` is the single place that answers "what does this depth need":
  biome surfaces and their derived maps, the prop kinds the level actually generated, the
  enemy families the spawner may place at that tier, and their animation clips. It uses the
  same rules the renderer and spawner use, so it cannot drift from them silently.
- `src/render/assets.js` exposes `warmAssets` / `warmAsset` and a **cold-request counter**.
- `src/main.js` runs `preloadLevelAssets()` then `warmGpu()` (upload textures, compile every
  shader variant the level will use) before `state = 'playing'`.
- About two seconds *after* the level starts, the next band's monsters, the next biome's
  surfaces and this biome's music cues warm in the background.
- The sound bank (35 files) is decoded while the menu is up.

## Consequences

- There is now a wait the player sees, so the progress card has to be honest and the payload
  small: a cold biome/tier band costs ~2 MB, paid once per band rather than per depth.
- `levelAssets.js` is a correctness dependency for the visual game: if it under-predicts, the
  self-test fails (it empties the texture cache, loads a depth that changes both biome and
  tier, and fails on anything unwarmed). If it over-predicts, bytes download for nothing —
  `npm run qa:assets` catches assets nothing can name.
- Effects must not dispose their materials, or the prewarmed program is freed and the next
  hit recompiles: effects share one quad and are prewarmed by `prewarmEffects()`.
- Harness budgets had to rise (220 s → 420 s in the build check) because decoding 32 frames
  is real work virtual time does not fast-forward; the failure mode was a misleading
  "page did not boot".

## Rejected alternatives

- **Ship everything at boot**: first paint becomes a 48 MB download.
- **Keep just-in-time and hide it with crossfades**: fixes visuals, not the 1 s entry stall.
- **Preload one level ahead only**: the first *new biome* still paid the whole cost at a
  transition.
