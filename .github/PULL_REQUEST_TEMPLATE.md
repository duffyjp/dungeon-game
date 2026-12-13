## What

One or two sentences on the change and why.

## Screenshots

**Required for anything visible.** Drop images here (drag-and-drop works).

- Menu: `node tools/pageShot.mjs index.html menu.png 1280 720 "?orbit=0"`
- Running: `node tools/pageShot.mjs index.html play.png 1280 720 "?demo=1&seed=alpha&depth=5"`
- Art/keying changes: the matching `npm run qa:*` report, so the numbers come with the picture.

## How I verified

- [ ] `npm test`
- [ ] `npm run build && npm run check:build`
- [ ] `npm run test:game` (or: cannot run here because ______ — say so, don't skip silently)
- [ ] Manual: state the seed/depth you used and what you did.

## Risk / scope

- Docs-only: [ ] yes (then no changes under `src/`, `data/`, `tools/`, `assets/`)
- Asset changes: [ ] yes — provenance recorded in the manifest? masters kept out of git? see `docs/ASSET_LICENSES.md`
- Tuning changes: [ ] yes — values moved in `src/config.js`, not inline?

## Notes for the reviewer

Anything that looks strange and is deliberate. Link the ADR if a decision is being extended.
