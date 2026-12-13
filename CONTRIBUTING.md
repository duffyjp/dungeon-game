# Contributing

STRATA: Descent is a static browser game: three.js, plain ES modules, no framework, no
server code. Everything below is what a change has to survive before it merges.

## Setup

```
npm install
npm run dev          # http://localhost:5177
```

Node 20+ (developed on 26). On machines where `node` is not on `PATH`, prepend the Node
folder to `$env:PATH` — several tools shell out to `node` and to `npm` by name.

## What to read first

| Doc | For |
|---|---|
| [`GAME_DESIGN_SPEC.md`](GAME_DESIGN_SPEC.md) | what the game is meant to be, and why it is the way it is |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | how `src/` is laid out and which invariants not to break |
| [`docs/TESTING.md`](docs/TESTING.md) | which command proves what, and what it needs installed |
| [`docs/adr/`](docs/adr/) | decisions that look obvious in hindsight and were not |
| [`docs/ASSET_LICENSES.md`](docs/ASSET_LICENSES.md) | before generating or shipping any art, sound, or model |

## Branches and pull requests

- One branch per change: `fix/<short-name>`, `feat/<short-name>`, `docs/<short-name>`.
- `main` is what deploys to GitHub Pages, so it must stay green at all times.
- Keep a PR to one kind of change. A docs-only PR must not touch `src/`, `data/`, `tools/`
  or `assets/` — those merge without a review of gameplay risk.
- Every PR fills the template. **A change that is visible needs a screenshot in the PR
  body** (`npm run shot -- index.html my-shot.png 1280 720 "?demo=1&seed=alpha&depth=3"`).
  For menu/HUD work, screenshot the menu and the running game; for art work, use the
  matching `qa:*` report so the numbers come with the picture.

## Definition of done

```
npm test
npm run build && npm run check:build
npm run test:game
```

- `npm test` is the Node-only suite (levels, loot, movement, filename case, PNG alpha,
  video keying). It must pass on a machine with no GPU box on the network.
- `check:build` serves `dist/` as a plain static site and fails on absolute paths, a
  missing music manifest, missing `.nojekyll`, and on assets nothing can reach.
- `test:game` boots the real game headlessly and runs the integration checks. It needs an
  installed Edge or Chrome. If a change affects loading, animation, combat or the HUD, a
  green Node suite is not enough.

Anything that can only be verified by hand says so in the PR, with the exact steps.

## Rules that came from incidents

- **A test may not require a machine-local tool.** `test:video` needed `ffmpeg`, and the
  hosted Pages build failed for an hour. Tools probe for a binary and report a *skip*
  rather than a failure when it is missing. The same applies to LAN ComfyUI servers: no
  test in `npm test` may touch the network.
- **A test may not hard-code a path.** Use the probe-then-skip pattern, and honour
  `FFMPEG=off` so the skip path can be tested on a machine that has the binary.
- **Never trust "it saved a file".** Generated art, clips and audio are measured before
  they are kept (`tools/pngAlpha.mjs`, `tools/animMeasure.mjs`, `tools/sfxBatch.mjs`).
  A gate that a bad output can pass is worse than no gate, because it hides the next one.
- **An audit must not guess.** `tools/assetAudit.mjs` first reported 47 of 50 animation
  clips as dead weight because it invented the naming rules instead of reading the code
  that resolves keys. Deleting the wrong asset destroys a prompt/seed provenance entry.
- **Do not "fix" the sprites by lighting them.** Generated art has lighting baked in; the
  billboards are deliberately unlit. Props are geometry and *are* lit. See
  `docs/ARCHITECTURE.md#billboards-and-props`.
- **Frame-rate-independent determinism.** Level, spawns, drops and quality rolls come from
  one seeded RNG per run. `Math.random()` is for cosmetics only, or a seed stops being
  reproducible and every screenshot-based bug report becomes unrepeatable.

## Coding style

ES modules, no build-time transforms beyond Vite, no dependencies outside `three`.
Comments explain *why* and carry the measurement that justified the value — match the
existing files. Numbers that a player can feel belong in `src/config.js`, not inline.

## Reporting problems

Open an issue with a screenshot and a short blurb; say which seed and depth reproduce it.
If a problem cannot be verified without a human (feel, audio, pointer-lock, fullscreen),
say what you need tested and on what hardware.
