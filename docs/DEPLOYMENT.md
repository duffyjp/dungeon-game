# Release and deployment

The game is static files. There is no server, no database, and nothing that runs after the
page loads, so "release" means: tests pass, `dist/` builds, Pages serves it.

## Live site

<https://duffyjp.github.io/dungeon-game/> — published from `main` by
`.github/workflows/deploy.yml`.

Because the repository is **private**, Pages serves it access-controlled: only GitHub users
the repository admits can load the site (fine on a paid plan; impossible on a free plan).
The workflow also uploads a **`strata-site` zip** as an artifact under the run's Artifacts
tab, which can be dropped onto Cloudflare Pages or Netlify from a private repo at no cost.

## Cut a release

1. Branch from `main`; make the change; get `npm test` and `test:game` green locally
   (see [`TESTING.md`](TESTING.md)).
2. Open a PR with screenshots of anything visible. Fill the template.
3. Merge. The workflow runs the suites, builds, and publishes. The URL appears on the run's
   summary page.
4. Confirm on the live URL with a hard refresh (a stale service-worker-free cache is not a
   thing here, but Pages CDN propagation is): open the site, start a run, descend once.

Manual dispatch: the Actions tab can run the workflow by hand.

## Before pushing — the checks that actually bite

```
npm run build
npm run check:build
```

`check:build` serves `dist/` as a plain static site and fails on:

- an **absolute path** in `index.html` — a project site is served under `/<user>/<repo>/`,
  which is why `vite.config.js` sets `base: './'`;
- a missing **`music/manifest.json`** (copied out of `assets/music/` by a build plugin,
  because a hosted page cannot read your source tree);
- a missing **`.nojekyll`** (kept in `public/`, so Pages does not run the site through
  Jekyll);
- **unreachable assets** — it runs `tools/assetAudit.mjs --check`, so an asset nothing in
  the code can name fails the build rather than downloading for every visitor.

It prints the file count and total size. Watch that number: the archive folder
`assets/images/_photoreal_v1/` was once globbed into the build and shipped ~113 MB instead
of the intended payload. The glob now carries a negated `images/_*/**` pattern.

## Size budget

Roughly 48 MB total, of which the soundtrack (≈30 MB) is the largest part. Pages limits:
1 GB storage, ~100 GB/month bandwidth — comfortable for sharing, not for a front page.
First visit to a new biome/monster tier costs about 2 MB on top.

To shrink deliberately: `npm run pack:lossy` (opaque PNGs → lossy WebP with a 30 dB PSNR
floor; anything worse stays PNG), `npm run pack:stills` (enemy stills → WebP fallbacks),
and re-run `npm run qa:assets` to catch art the game can no longer name.

## Machine-local expectations

The runner has **no ffmpeg** and **no LAN ComfyUI box**. Anything in `npm test` that needs
either will take the deploy down — a hard-coded `C:\ffmpeg\bin\ffmpeg.exe` in the video-kit
suite did exactly that for an hour. Probe, then skip with a count, and expose an escape
hatch (`FFMPEG=off`) so the skip path itself is testable.

## Rollback

Revert the merge commit and push; the workflow republishes `main`. There is no database to
migrate and no asset schema, so a revert is complete. For a hosted-only emergency, the
previous run's `strata-site` artifact is an exact deployable copy of the last good build.
