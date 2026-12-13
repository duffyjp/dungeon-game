# Architecture

How the code is arranged, and the invariants that are easy to break by accident. For *what
the game should be*, see [`../GAME_DESIGN_SPEC.md`](../GAME_DESIGN_SPEC.md).

## Shape of the thing

There is no build step beyond Vite and no server. `index.html` loads `src/boot.js`, which
constructs the one `Game` object and calls `game.boot()`. The same `dist/` output is served
by GitHub Pages.

```
index.html ─▶ src/boot.js ─▶ src/main.js (Game)  ── window.__strata (debug/QA handle)
                                   │
        ┌──────────────────────────┼───────────────────────────────┐
        ▼                          ▼                               ▼
   world/                       entity/                        ui/ + render/
   levelGen  levelView          player  enemy                  hud  menus  minimap  toasts
   levelAssets spawner          pickup  effects                  assets  animation  chromaKey
   collision propMeshes                                            audio/ (sfx, music)
        └──────────────── data/*.json + src/config.js ────────────┘
```

`src/selftest.js` drives the same object in the same page — there is no separate test build.

## Module map

| File | Responsibility |
|---|---|
| `src/boot.js` | Entry point: build `Game`, boot, then optionally run the in-page self-test. |
| `src/main.js` | The `Game` class: run/level lifecycle, frame loop, combat, loot, descent, death, settings, perf sampling. Everything cross-system goes through it. |
| `src/config.js` | `CFG`: every tunable a player can feel (speeds, cell size, tier ramps, light pool, minimap rate, audio levels). Overridable from the URL. |
| `src/input.js` | Keyboard/mouse/pointer-lock, the `L`-then-digits playtest cheat, mute, fullscreen key. |
| `src/selftest.js` | 40+ integration assertions run against a live `Game`, reported to the page and to `/__selftest`. |
| `src/world/levelGen.js` | Seeded maze: grid, rooms, braiding, entry/stair placement, `placeDecor`. Guarantees solvability. |
| `src/world/levelView.js` | Turns a generated grid into three.js geometry: walls, floors, mirrored tiling, displacement, torches. |
| `src/world/levelAssets.js` | Decides what a depth will draw (surfaces, prop kinds, enemy families for its tier, their clips) so it can be warmed before play. Same rules the renderer and spawner use. |
| `src/world/spawner.js` | Enemy count/placement per depth, loot alcoves, spawn distance and separation constraints. |
| `src/world/collision.js` | Circle-vs-grid collision, sliding along walls, line of sight. |
| `src/world/propMeshes.js` | Low-poly geometry for crates, barrels, bones, chains, arches, doors, pillars, staircase, torch sconces, plinths; procedural placeholders when art is absent. |
| `src/entity/player.js` | Movement, aim, health/armour, lives, respawn invulnerability, gold, weapon slots. |
| `src/entity/enemy.js` | Family AI (chase, flee, attack, archer shots), tier silhouette ramp, billboard facing, death. |
| `src/entity/pickup.js` | Item drops, magnet pickup, comparison prompt. |
| `src/entity/effects.js` | Slashes, splats, trails, damage numbers — all drawn on one shared quad with shared materials. |
| `src/loot/quality.js` | Drop table and the quality roll that makes the same sword arrive at different tiers. |
| `src/render/assets.js` | Asset registry, `warmAssets`/`warmAsset`, chroma-vs-real-alpha detection, cold-request counter, soft shadow texture. |
| `src/render/animation.js` | Animated WebP decode with WebCodecs, per-creature frame timing, `bodyRectFor` anchor maths. |
| `src/render/chromaKey.js` | Runtime keying of magenta-field art. |
| `src/ui/hud.js`, `menus.js`, `minimap.js`, `toasts.js` | DOM HUD, menu/settings/pause cards, 2D-canvas minimap, transient messages. |
| `src/audio/sfx.js`, `music.js` | Sound bank (decoded before play), biome music selection by filename prefix, crossfade and ducking. |
| `src/util/rng.js`, `grid.js`, `storage.js` | Seeded RNG, grid helpers, best-run persistence. |

## Run lifecycle

`startRun(seed, depth)` → `loadLevel(depth)` → `preloadLevelAssets()` (progress card) →
`warmGpu()` (upload textures, compile shader variants) → state `playing` → `loop()` →
`descend()` or `onPlayerDeath()` → menu. `menuworld` keeps a real level orbiting behind the
menu card, so the menu is not a static image.

Key entry points in `src/main.js`: `boot()` (183), `startRun()` (264), `_loadLevel()` (328),
`preloadLevelAssets()` (548), `warmGpu()` (515), `descend()` (615), `pause()`/`resume()`
(643/650), `onPlayerDeath()` (658), `loop()` (695), `update()` (755), `attack()` (894),
`damagePlayer()` (992), `onEnemyDeath()` (1030), `onPickup()` (1060), `equip()` (1128),
`spawnProjectile()` (1164).

## Invariants

Break one of these and something subtle regresses; several are asserted by the self-test.

### Determinism
All level, spawn, drop and quality decisions come from one seeded RNG per run
(`src/util/rng.js`). `Math.random()` is allowed only for cosmetics. A seed must reproduce a
level exactly — every screenshot-based bug report depends on it.

### Billboards and props
Props (`world/propMeshes.js`) are geometry with lit `MeshStandardMaterial` so the headlamp
and torch lights shape them. Creature and effect sprites are deliberately **unlit**
`MeshBasicMaterial`: the generated art has lighting baked in. Lighting the sprites is a
regression, not a fix.

Prop materials and their texture clones are cached across levels and marked
`userData.shared`; `clearLevel()` must not dispose them.

A prop kind with no art is skipped, never drawn as a placeholder blob.

### Anything visible must be in the scene
`spawnProjectile()` both pushes the projectile onto `game.projectiles` and adds it to the
scene graph. Adding to a logic list alone produces a shot that spends ammo and deals damage
while being invisible.

A projectile's direction comes from the *shooter*, not the viewer's facing.

### Idle monsters are animation frames
A standing creature draws frame one of its walk cycle (`CFG.idleSpan`, `CFG.idleRate`), not
the separate generated still — otherwise an orc that stops moving turns into a different
drawing. The stills are a fallback only when animated WebP cannot be decoded.

### Assets are warmed before they are needed
A depth computes what it will draw (`world/levelAssets.js`) and loads it behind the progress
card; `render/assets.js` counts cold requests and the self-test fails if a level draws
anything unwarmed. The sound bank is decoded before play, music cues are warmed in the
background.

### GPU work happens during loading
Textures are uploaded and shader variants compiled in `warmGpu()`; effects share one quad and
**never dispose their materials** (disposing frees the compiled program and caused mid-fight
recompiles on a GPU with no parallel shader compile).

### Menu chrome vs play chrome
`showMenu()`/`enterMenuChrome()`/`exitMenuChrome()` switch off run-only parts (banner, HUD,
viewmodel, `level_start` music, input). The self-test asserts the viewmodel is hidden in
`menu-view` and visible while playing.

## Tuning surface

`src/config.js` is the only place gameplay-feel numbers live. URL overrides read at boot in
`src/main.js` (lines ~40–75): `?bump=N`, `?disp=N`, `?lights=N`, `?ratio=N`, `?aa=0`,
`?noscene=1`, `?profile=1`. Demo/QA parameters (`?demo=1`, `?seed=`, `?depth=`, `?at=`,
`?preview=`, `?tier=`, `?freeze=`, `?pause=`, `?orbit=`, `?menuworld=0`, `?fullscreen=0`)
are documented in the README table.

## Data tables

| File | Drives |
|---|---|
| `data/levels.json` | per-band grid sizes, biome identity, density |
| `data/enemies.json` | family stats, tier ramps, behaviour, art keys |
| `data/items.json` | weapon/armor families, drop weights, value |
| `data/quality.json` | quality tiers and modifiers (`useQualityTable` in `main.js`) |
| `data/biomes.json` | biome surfaces, prop palettes, music prefix |

## Known structural debts

- `src/main.js` is 1219 lines and owns run lifecycle, combat, loot, HUD glue and QA staging
  (`standAtNearestLoot`, `stagePreviewEnemy`, `buildSeedSnapshot`). It works, but every
  system change touches it.
- The self-test is a single 912-line file with an implicit order dependency; adding checks
  means reading it end to end.
- Two asset-resolution paths exist (image manifest and animation manifest keyed
  `sprite|action`); `tools/assetAudit.mjs` has to mirror both by hand, which is where its
  first version went wrong.

See [`adr/`](adr/) for the reasoning behind the load-order, animation container and
keying decisions.
