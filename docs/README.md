# Docs

| Doc | Read it when |
|---|---|
| [`../GAME_DESIGN_SPEC.md`](../GAME_DESIGN_SPEC.md) | You need to know what the game is meant to be. It is a design document with a long memory: §13.x are post-incident notes, and where implementation proved the design wrong, the spec was updated. |
| [`../README.md`](../README.md) | You want to run, test, or screenshot the game. |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | You are about to make a change. Branches, PR rules, definition of done, rules that came from incidents. |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | You need the module map, the run lifecycle, and the invariants that are easy to break. |
| [`TESTING.md`](TESTING.md) | You want to know which command proves what, what it needs installed, and how to read a failure. |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | You are shipping to GitHub Pages, or a build is failing on the runner. |
| [`ASSET_LICENSES.md`](ASSET_LICENSES.md) | Before generating or shipping any image, clip or sound. |
| [`CHANGELOG.md`](CHANGELOG.md) | You want to know what changed and when. |
| [`ROADMAP.md`](ROADMAP.md) | You are looking for something worth doing, or wondering why a known wart is still there. |
| [`adr/`](adr/) | You are about to undo something that looks strange. Each record says why it was chosen and what it costs. |

## House rules for docs here

- **A doc claim is a test case.** Any number in a doc that code or data can settle should
  match code or data. The numbers drift constantly — the 2026-12 documentation pass found
  ~20 stale figures (payload size, "42 integration checks", "12 point lights", light pool,
  asset counts) — so prefer pointing at the command that prints the number over restating it.
- **Design and implementation plans live in this folder** and get updated when new
  information arrives, not at the end.
- **Write down the failed idea.** Half the value of the spec's §13.x entries is that they
  record the approach that looked good and did not work. An ADR is the right shape for a
  decision whose rejection would be expensive: context, decision, consequences.
- **Do not let a doc describe a machine.** Paths like `C:\Program Files\nodejs\` belong in a
  "if your PATH is unusual" note, not in a runbook step.
