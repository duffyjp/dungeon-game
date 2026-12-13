# Asset provenance and licensing

Every shipped pixel, clip and sound came from a model. Some of those models have terms.
This is the document to read **before** generating anything that might ship.

## Why this is a document and not a footnote

The image graph that produced the first asset set is Apache 2.0, so the game shipped with a
clean chain of title. Later passes used a non-commercial research model and a gated audio
model. That was a reviewed decision, and it is only defensible while it stays auditable:
"which pixels came from where" has to be a lookup in `assets/images/manifest.json`, not a
memory.

## Current positions

| Source | Used for | Licence posture |
|---|---|---|
| **Z-Image Turbo** (ComfyUI, `workflows/z_image_turbo.json`) | all first-pass textures, enemies, items, props, VFX, UI | Apache 2.0 — ship freely; record seed + prompt. |
| **Qwen-Image-2.1** (int8, `workflows/qwen_image_edit.json`) | the alpha-conversion pass over 49 billboards | Qwen Research License: research/evaluation only; commercial use needs a separate agreement; a quantised conversion inherits the terms. Reviewed by the repository owner on **2026-11-06** and accepted for this project. |
| **Wan 2.2** (image-to-video, `workflows/wan22_i2v.json`) | all 49 animated sprite clips | Apache 2.0 — chosen *over* LTX-2 (community licence) and MiniMax (proprietary) precisely for this. See spec §13.8 and `docs/adr/0003-animation-model-and-container.md`. |
| **Stable Audio 3 medium** (`workflows/stable_audio_sfx.json`) | the 35-event sound-effect bank | Tagged `stable-audio-community`; upstream repos are gated behind Stability's terms. **Ask before shipping more of its output.** The answer belongs in the manifest, not in a guess. |
| **ACE-Step 1.5** | the 8 shipped music cues | Owner's own backlog material, re-encoded; provenance recorded in `assets/music/credits.json`, which ships inside the build. |
| MiniMax-Music3, others in `experiments/` | rejected / superseded | Do not ship. |

## Rules

1. **Record at generation time.** Every asset in `assets/images/manifest.json` carries slug,
   prompt, seed, size, steps, filename prefix, source URL — and now the **model and licence**
   for anything not Z-Image. `workflows/*.json` carries the same note beside the graph.
2. **`experiments/` never ships.** It is gitignored and outside the asset glob. Promoting an
   experiment means moving it into `assets/images/` (or `assets/anim/`, `assets/audio/`) and
   writing the provenance entry in the *same* change.
3. **Masters stay out of git, on disk.** `sprite_sources/`, `asset_sources/`,
   `music_sources/` hold PNG/WAV masters that the lossy shipping containers were derived
   from. Losing them means the art cannot be re-packed or re-animated.
4. **Deletions archive, not erase.** `tools/assetAudit.mjs --delete` writes the provenance
   entry to `assets/images/removed.json` before removing the file.
5. **A licence question is answered in writing here**, dated, with who reviewed it. The
   2026-11-06 Qwen acceptance is the pattern.

## Open question

The SFX bank (35 files) predates any written answer about Stable Audio's terms. If the
project ever leaves personal/free hosting, that bank is the exposure. Options: get the
answer in writing, or regenerate the bank with a permissively-licensed model and keep the
WebAudio recipes as a floor. Tracked in `docs/ROADMAP.md`.
