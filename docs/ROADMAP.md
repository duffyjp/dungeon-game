# Roadmap

Deliberate gaps and the next useful moves. Live bugs and rough edges are GitHub issues;
this file explains why something is still open and what would close it.

## Now

- **The integration suite is red on a fresh clone.** `?selftest=1` reported **107 passed /
  8 failed** on 2026-12-13 (seed `272729`), including *depth 10 `stairSenseDepth` = 5 with
  no visible wall* — the stairs are reachable but not visible from the position the player is
  told to sense. See the issue list; each failure needs a decision about whether the
  generator or the assertion is wrong.
- **`npm run test:game` cannot self-report here.** The page runs the suite, the harness
  gets no POST within its fixed 90 s and prints `0 passed / 1 failed`. Until that is fixed,
  CI is blind to the 8 failures above, which is the worst combination. Needs a human to run
  it with DevTools open (`?selftest=1`) and see whether the fetch to `/__selftest` happens.
- **SFX licence answer in writing** (Stable Audio 3, 35 shipped files). Options are in
  [`ASSET_LICENSES.md`](ASSET_LICENSES.md). Cheapest close: get the terms recorded; otherwise
  regenerate with a permissive model, keeping the WebAudio recipes as the floor.

## Next

- **Break up `src/main.js`** (1219 lines) — run lifecycle, combat, loot and QA staging all
  live in one class, so every change touches it and every merge conflict is in that file.
  Suggested first cut: QA/demo staging (`standAtNearestLoot`, `stagePreviewEnemy`,
  `buildSeedSnapshot`) into `src/debug/`, then combat into `src/entity/combat.js`.
- **Split `src/selftest.js`** (912 lines) into grouped suites with a registry, so a check
  can be named in an issue and re-run alone.
- **A single asset-resolution module** used by both the renderer and `tools/assetAudit.mjs`.
  Today the audit mirrors the key rules by hand, which is how it reported 47 of 50 live
  clips as dead weight.
- **Docs drift process.** A documentation pass on 2026-12-13 found ~20 stale figures in
  README and the spec (payload size quoted as 48 / 53 / 42 / 29 MB, "42 integration checks"
  vs ~107, "12 point lights" vs `CFG.lightPool: 6`, "88 images" vs 82 manifest records, a
  `Space` attack binding that does not exist). Rule going forward: state a number either as
  a measurement with a date, or point at the command that prints it. `qa:assets`,
  `check:build` and `test:case` are already the machine-checkable half.
- **Undocumented npm scripts** are now listed in [`TESTING.md`](TESTING.md); a few tools
  (`animSize`, `clipIo`, `decalAlpha`, `dispCost`, `fixEncoding`, `gritShip`,
  `normalFromAlbedo`, `pngio`, `webpParse`) remain one-line internal helpers with no doc.

## Later / player experience

- **Touch and mobile play.** Pointer lock and fullscreen are desktop-shaped; there is no
  touch control path. Needs a decision about whether mobile is a target at all.
- **Audio mix review by a human.** Levels are matched numerically (−6 dBFS sfx peak, −20 dBFS
  music mean, 1.2 s crossfade, 0.2 duck), which is not the same as a good mix in headphones.
- **Difficulty curve playtest.** The depth ramps (`+18% hp`, `+15% dmg`, speed capped at 1.35)
  are tunable but unvalidated by long sessions; `test:loot` checks distribution, not fun.
- **Accessibility**: no rebinding UI, no reduced-flash option for screen shake, no colourblind
 -safe quality tiers.
- **Seeded-run sharing** — a seed is reproducible but there is no way to hand someone a
  URL that also restores loadout, which would make bug reports much cheaper.

## Explicitly not planned

- Multiplayer, servers, accounts. The static-host constraint in
  [`adr/0004`](adr/0004-static-build-on-github-pages.md) is a feature.
- Lighting the sprites (see [`adr/0006`](adr/0006-props-as-geometry-sprites-unlit.md)).
- Skeletal/rigged creatures.
