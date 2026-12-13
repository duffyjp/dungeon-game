# 0003 — Wan 2.2 for sprite animation; boomeranged animated WebP as the container

- **Status:** Accepted
- **Date:** 2026-11-06
- **Deciders:** project owner

## Context

The game needed moving creatures. Options on the 5070 Ti box were Wan 2.2 image-to-video,
LTX-2, and MiniMax terms; the runtime needed frames addressable per creature, pausable, with
an idle pose, on a browser that must degrade cleanly.

## Decision

**Model:** Wan 2.2, chosen on licence — Apache 2.0, no revenue or field-of-use clauses —
rather than LTX-2's community licence or MiniMax's proprietary terms, which would put shipped
assets under conditions we have not agreed to (spec §13.8).

**Container:** one animated WebP per clip, frames 1…*N* then *N*−1…2 (boomerang, endpoints
not duplicated), loop forever, decoded by index with WebCodecs `ImageDecoder`.

**Gates, all measured:** frame counts must be 4n+1 (Wan's VAE compresses time by 4); the
backdrop is chosen per sprite by projecting its opaque pixels onto candidate hue axes (green
loses to blue on slimes, wins for spiders); motion floor 0.6% of frame coverage per step,
because a clip can pass every consistency gate and still be a photograph; silhouette bounding
box ≥ 0.85 of frame one (a clip that turns in place otherwise scores perfectly), exempting
`flee`; both ends of the motion/identity trade are gated.

## Consequences

- **Boomerang lives in the file**, not the runtime: a model clip drifts and never returns
  seamlessly, and reversing costs no pixels.
- **The file does not play itself.** An `<img>` of an animated WebP gives the canvas one
  frozen frame (verified). The game names frames, so pausing and per-creature phase work —
  and if `ImageDecoder` is missing, the feature switches off and behaves as before.
- Two API traps to remember: `ImageDecoder` wants an ArrayBuffer (a Blob throws something
  that reads like "API missing"), and this build reports a null `selectedTrack` with
  `complete: true` on frame one, so frame count comes from the RIFF chunks
  (`tools/webpParse.mjs`) — ffmpeg cannot re-read its own animated WebP and `webpmux` is not
  installed.
- Clips are cropped tight around the moving subject while the still is a padded square, so
  framing anchors are mandatory (`assets/anim/manifest.json`, `bodyRectFor`, and a self-test
  that fails above a 10% silhouette difference).
- Cost of the whole roster: 49 clips = **4.6 MB**. Same roster at 192 px with every frame
  projects near 18 MB, which is why size/quality are arguments, not constants.
- Generation is strictly one clip in flight; accepted clips are skipped, so an interrupted
  phase resumes.

## Rejected alternatives

- **LTX-2 / MiniMax** — licence, not quality.
- **Sprite sheets** — 8-bit indexed WebP was measured and rejected: 3× larger lossless and no
  smaller lossy than RGBA at q60, because ffmpeg re-expands it internally.
- **Playing the WebP as a `<img>`/`<video>`** — no per-creature phase, no pause, no idle
  pose, and no fallback path.
- **Rigged/skeletal models** — outside the art direction, which is painted billboards.
