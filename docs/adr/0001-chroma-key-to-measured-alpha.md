# 0001 — Chroma-key magenta art, then move to measured real alpha

- **Status:** Accepted (both paths live; new art prefers real alpha)
- **Date:** 2026-11-06
- **Deciders:** project owner

## Context

The image generator that produced the asset set (`Z-Image Turbo`) cannot emit an alpha
channel. Sprites therefore arrived as subjects painted on a solid chroma field, which the
runtime keyed out (`src/render/chromaKey.js`). Keying is lossy at the edge: a soft-edged
effect over stone floor showed a pink fringe, and the fringe was invisible in a thumbnail.

The second GPU box holds Qwen-Image-2.1, which *can* write alpha, so the obvious move was
"ask it to remove the background".

## Decision

Keep the chroma pipeline for existing art, and add a real-alpha path, with **measurement
gating promotion** rather than trust:

- `tools/pngAlpha.mjs` classifies a file from its pixels (clear / soft / opaque shares, and
  the soft band's colour). `src/render/assets.js` detects a genuine alpha channel and skips
  chroma keying for that asset, so both kinds of art share a folder.
- Ask with a specific framing: start the instruction with *"the image contains an alpha
  channel."*, end with *"transparent background"*, and switch the graph's prompt enhancer
  off so nothing paraphrases it away. Measured 29–30% clear / 15–18% opaque across three
  seeds.
- Run survivors through `tools/alphaDespill.mjs`, which pulls only the semi-transparent band
  toward the subject's core colour and leaves opaque pixels untouched.
- `tools/alphaBatch.mjs` + `tools/promoteAlpha.mjs`: promote only on background removed,
  subject present, and silhouette IoU ≥ 0.9 against the approved art; `npm run review:alpha`
  renders just the sub-0.9 cases for a human; every replaced file is backed up under
  `assets/images/_chroma_v1/`.

## Consequences

- Two asset kinds must be told apart forever; the self-test asserts both directions,
  including the exact false positive of an RGBA file whose alpha is 255 everywhere
  (`tools/testPngAlpha.mjs`, 8 checks, in `npm test`).
- The generator repaints the subject while removing the background, so it cannot convert
  approved art losslessly. Every result is judged, and 49 conversions produced a median IoU
  of 0.96 — good, not free.
- Provenance matters: the model that made a pixel is now a licence question, recorded in the
  manifest (see [`../ASSET_LICENSES.md`](../ASSET_LICENSES.md)).

## Rejected alternatives

- **Hand-keying in an image editor** — 88 assets, unrepeatable, and no measurement to catch
  a bad edge.
- **Server-side colour-mask cutout (`workflows/alpha_cutout.json`)** — `ColorToMask` returns
  a uniform mask at any threshold or polarity, so output is all-clear or all-opaque. The box
  has SAM3 nodes; that path is untried.
- **Trusting "the file is RGBA now"** — asked plainly to remove the background, the model
  paints the field white and writes alpha 255 across the frame: measured 0.0% clear, and it
  looks transparent at thumbnail size.
