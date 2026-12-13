# 0006 — Solid props are real geometry; sprites stay unlit billboards

- **Status:** Accepted
- **Date:** 2026-11-05
- **Deciders:** project owner

## Context

Everything started as generated PNGs on quads. That is cheap and looks flat: the player's
headlamp and the torch lights had nothing to shape, so crates, doors, pillars and the
staircase read as stickers. Turning the same lights on the creature sprites was the obvious
"fix", and wrong.

## Decision

`src/world/propMeshes.js` builds crates, barrels, bones, chains, arches, doors, pillars, the
staircase, torch sconces and loot plinths as low-poly geometry with lit
`MeshStandardMaterial`. Creature, item and effect sprites stay **unlit `MeshBasicMaterial`**,
because the generated art has lighting baked in.

## Consequences

- **Do not light the sprites.** It double-lights baked art and is the most tempting
  regression in the codebase.
- Prop material and texture clones are cached across levels and marked `userData.shared`, so
  `clearLevel()` must not dispose them.
- A prop kind with **no art is skipped, never drawn**: `rubble` and `cobweb` used to fall
  through to a nonexistent `props/rubble` and the engine drew its procedural grey blob in the
  middle of a corridor. `makeProp` now builds both as geometry, and the billboard path checks
  `hasAsset` first. The integration suite asserts the whole kind list, so a new kind cannot
  reintroduce it.
- **"Wall-mounted" means mounted.** Torches hang on the nearest wall face — bracket plate on
  the masonry, arm and flame over the corridor — and a torch in a cell open on all four sides
  is skipped rather than floated in mid-air. The suite fails if any sconce points at open
  space.
- **Metalness without an environment map goes chalky.** Nothing here has reflections, so a
  high-metalness material has only the headlamp to bounce and blows out to pale grey right in
  front of it. Iron is authored dark, low metalness, high roughness; the flame is authored
  saturated with `toneMapped: false`, because ACES drags a bright warm emissive toward white
  (which is why the torch read as a cream cone for a while).
- **Solid props never spawn on the entry cell, the staircase cell, or the ring of cells
  around the staircase** (`placeDecor` in `world/levelGen.js`) — while props were transparent
  cutouts the overlap was invisible; as geometry it put a door physically on top of the way
  down.
- Ground shadows are drawn (`getSoftShadowTexture()`), not the generated `vfx/contact_shadow`
  sprite, which keyed out with a hard edge and looked like a hole in the floor under a pale
  creature.

## Rejected alternatives

- **Full 3D creatures** — the whole art pipeline, licence chain and animation decision assume
  painted billboards.
- **Lighting sprites with a baked-in gradient** — reintroduces the flat look from the other
  side, and fights the headlamp.
- **Keeping props as cutouts and faking depth** — the player could see through doors at an
  angle, and the interaction (blocking) had no geometric meaning.
