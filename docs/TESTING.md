# Testing

What each command proves, what it needs installed, and what a failure usually means.
The README keeps the short list; this is the annotated one.

## Three tiers

**Tier 1 — Node only, no browser, no network.** Runs anywhere, including the Pages runner.

```
npm test        # = levels + loot + movement + case + png + video
```

| Script | Proves |
|---|---|
| `test:levels` (`validateLevels.mjs 200`) | 200 generated levels are solvable and satisfy the generation contract. |
| `test:loot` (`simulateLoot.mjs 6000`) | the drop/quality distribution stays inside its expected spread. |
| `test:movement` (`testMovement.mjs`) | collision, wall sliding, line of sight, `findOpenSpot`. Pure maths, no renderer. |
| `test:case` (`caseCheck.mjs`) | every asset key the source and data name matches the spelling on disk — a case-sensitive host (Pages) 404s otherwise. |
| `test:png` (`testPngAlpha.mjs`) | the alpha analyser itself: an RGBA file whose alpha is opaque everywhere is still called opaque. |
| `test:video` (`testVideoKit.mjs`) | compose a sprite on a measured backdrop and key it back out, on shipped art. |

`test:video` needs `ffmpeg` to read the shipped animated WebPs. Without it the suite
reports **skips, not failures** (`16 passed / 0 failed / 7 skipped`), and `FFMPEG=off`
forces that path so the skip logic can be tested on a machine that *has* ffmpeg.

**Tier 2 — needs an installed Edge or Chrome.**

```
npm run test:game      # boots the real game headlessly and runs src/selftest.js
npm run test:keys      # measures every sprite through the real keying pipeline
```

`test:game` starts its own Vite server on port 5181 (`strictPort`), launches headless
Edge/Chrome with a throwaway profile, and waits for the page to POST its verdict to
`/__selftest`. Reporting over HTTP is deliberate: Chromium on Windows re-execs and keeps
inherited pipes open, so scraping stdout hangs.

- `SELFTEST_BUDGET=` raises the page's *virtual time* budget (default 60000).
- The harness gives up after a fixed **90 s of wall clock**, which is a separate number —
  raising `SELFTEST_BUDGET` does not raise it.
- `npm run test:game -- --shot out.png` also writes what the browser rendered.
- If the browser cannot be found at all, exit code is 2 and the fallback is to open the
  game with `?selftest=1` and read the panel.

**Tier 3 — needs the LAN ComfyUI boxes.** Nothing here is part of `npm test`, and none of
it may become part of it: `anim:*`, `sfx:batch`, `music:*`, `alpha:batch`, `comfyRun`,
`graphCheck`, `findComfy`, `probeHost`, `comfyStats`.

## Visual QA (renders a report instead of numbers)

```
npm run qa:seams     seamcheck.png   every tile at 50% offset vs the engine's mirrored pass
npm run qa:keys      keycheck.png    every sprite after real keying, with measurements
npm run qa:props     propcheck.png   every solid prop, front and turned 40°
npm run qa:fx        fxcheck.png     every effect, as the engine draws it
npm run qa:alpha     alphacheck.png  keyed vs RGBA sprites, with alpha numbers
npm run qa:anim      animreview.png  every clip: frames, numbers, verdicts
npm run qa:arrow     an archer's arrow frozen in flight
npm run qa:bow       the player's arrow frozen down the corridor
npm run qa:bump      bumpcheck.png   bump-strength comparison
npm run qa:art       which manifest assets nothing references
npm run qa:assets    the same audit in report mode (`--check` runs inside check:build)
npm run qa:audio     self-test of the audio profiler
npm run qa:secrets   secretScan.mjs — hidden-route coverage in generated levels
```

Each starts its own Vite server on a free port, so these work while `npm run dev` runs.
The game page preloads a full depth's textures, so an empty screenshot is usually a
timeout: `SHOT_BUDGET=150000 npm run shot -- index.html out.png 1280 720 "?demo=1&seed=alpha&depth=5"`.
A shot can also fail while the art pipeline is mid-write; re-run after a batch lands.
`test:game` is immune because the self-test skips art preloading.

Ad-hoc: `node tools/pageShot.mjs <page.html> <out.png> <w> <h> "<query>"`.

## Built-site checks

```
npm run build
npm run check:build
```

`check:build` deliberately does **not** use the dev server: it serves `dist/` from an
ordinary static file server, runs the integration suite against that, loads every generated
image the way a first visit does, and fails on an absolute path in `index.html`, a missing
`music/manifest.json`, a missing `.nojekyll`, or assets nothing can reach. It prints the
file count and total size, which is how the 113 MB archive-folder regression gets caught
before a visitor pays for it.

## Reading a failure

| Symptom | Usual cause |
|---|---|
| `the browser never reported (did the page boot? …)` | the harness got no POST within 90 s. Open `?selftest=1` in a real browser, or run `pageShot … "?selftest=1"`, and read the panel: it separates "the page never booted" from "the suite failed something" from "the harness missed the report". |
| a fix is not reaching the browser | stale dev server — restart it (`npm run dev:restart`). `test:game` starts its own server, so a green suite can coexist with a stale tab. |
| asset 404 on Pages but not locally | filename case; run `npm run test:case`. |
| sprite keys badly / pink fringe | chroma-vs-alpha detection; run `npm run qa:keys` and `qa:alpha`. |
| a monster changes size when it starts walking | animation anchors; run `node tools/animAnchor.mjs` after any bake. |
