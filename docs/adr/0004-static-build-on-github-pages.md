# 0004 — Static build on GitHub Pages, `base: './'`, no runtime server

- **Status:** Accepted
- **Date:** 2026-11-06
- **Deciders:** project owner

## Context

The game is HTML, ES modules, CSS and generated images. Nothing runs after the page loads.
The repository is **private**, which changes what Pages can do.

## Decision

Publish `dist/` from `.github/workflows/deploy.yml` on every push to `main`, with Vite
`base: './'` so every reference in `index.html` is relative. Keep `.nojekyll` in `public/`,
and have a build plugin copy `assets/music/manifest.json` into the output because a hosted
page cannot read the source tree. The workflow also uploads a `strata-site` zip artifact.

## Consequences

- **Relative paths are load-bearing.** A project site is served under `/<user>/<repo>/`; one
  absolute path in `index.html` 404s there and works fine on `localhost`. `npm run
  check:build` fails the build on it, and deliberately does not use the dev server — it
  serves `dist/` from an ordinary static file server.
- **Case-sensitivity is load-bearing.** Windows treats `Wall_Crypt.png` and
  `wall_crypt.png` as one file; the Linux runner and Pages do not, and the game papers the
  404 over with a grey placeholder. Hence `test:case` in `npm test`.
- **Archive folders must be excluded from the asset glob**, and `check:build` prints the
  file count and size so a glob mistake is caught before a visitor pays for it.
- **Private repo ⇒ access-controlled site**: only collaborators can load it (needs a paid
  plan; a free plan cannot serve Pages from a private repo at all). Friends either become
  collaborators or take the artifact to Cloudflare Pages / Netlify. Making the repo public
  requires no other change.
- Size ceiling: ~48 MB site, 1 GB storage, ~100 GB/month — sharing, not launching.

## Rejected alternatives

- **A small Node server** — nothing to host; a static host is free and has no uptime to own.
- **Absolute paths with a `/dungeon-game/` prefix** — hard-codes the deployment layout and
  breaks local preview.
- **Keeping audio synthesised at runtime only**, to save bytes — abandoned once the shipped
  bank landed; recipes remain as the fallback for a missing file.
