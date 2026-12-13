# Architecture decision records

Small records of decisions that were expensive to figure out, and would be expensive to
reverse by someone who has not figured them out. One file per decision; never edit a
record's decision — supersede it with a new one and update the status line here.

| # | Title | Status |
|---|---|---|
| [0001](0001-chroma-key-to-measured-alpha.md) | Chroma-key magenta art, then move to measured real alpha | Accepted (both paths live) |
| [0002](0002-load-time-asset-warming.md) | Warm every asset a depth needs before it plays | Accepted |
| [0003](0003-animation-model-and-container.md) | Wan 2.2 for sprite animation; boomeranged animated WebP as the container | Accepted |
| [0004](0004-static-build-on-github-pages.md) | Static `dist/` on GitHub Pages, `base: './'`, no runtime server | Accepted |
| [0005](0005-tests-must-not-require-machine-local-tools.md) | Tests probe for local tools and report skips, never failures | Accepted |
| [0006](0006-props-as-geometry-sprites-unlit.md) | Solid props are real geometry; sprites stay unlit billboards | Accepted |

Template: [`0000-template.md`](0000-template.md).
