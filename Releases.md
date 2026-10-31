# 🏷️ Releases

## How to release

1. **Open a PR from `dev` into `main`.** `main` is protected, so the PR needs both `Tests (editmode)` and `Tests (playmode)` to pass and must be up to date with `main`.
2. **Merge it**, then tag the merge commit on `main` and push the tag:
   ```bash
   git checkout main && git pull
   git tag -a v1.2.0 -m "Arena Shooter v1.2.0"
   git push origin v1.2.0
   ```
3. **The Release workflow runs.** It tests, builds Windows 64-bit (the game's version comes from the tag), zips it as `ArenaShooter-v1.2.0-windows-x64.zip` and creates a **draft** release with auto-generated notes.
4. **Edit the notes and publish** the draft on the [Releases page](https://github.com/crismand/arena-shooter/releases).

### Release checklist

- [ ] `ROADMAP.md` in the repo and the [Roadmap](Roadmap) page updated
- [ ] The [Home](Home) "At a glance" table updated (latest release, test counts)
- [ ] An entry for the version added below
- [ ] Download the published zip, extract it and play for a minute

> [!NOTE]
> v1.0.0 was released by hand before CI existed. v1.1.0 was the first release built by the Release workflow.

## Versions

### v1.2.0 (2026-10-30)

[Release page and download](https://github.com/crismand/arena-shooter/releases/tag/v1.2.0) · tag on `abecccd` · [PR #3](https://github.com/crismand/arena-shooter/pull/3)

The ML-Agents player:

- **Watch AI** on the title screen: a reinforcement-learning agent plays the arena; any button returns to the title
- The agent (`ArenaAgent`, `AgentInput`) in its own `AS.Agents` assembly, which no game assembly references; ML-Agents 4.1.0 on Inference Engine
- A generated `Training` scene, a headless training build (**AS → Build → Training**), and `ml/` with the pinned Python environment, PPO config, `train.ps1` and `evaluate.py`
- Run `m1_001` (2M steps): 48.6 s survival and 11.5 kills on average, against 13.7 s and 2.6 for a random agent and 9.3 s and none for an idle one (see [ML Agent](ML-Agent#results))
- The model ships in the game through Git LFS; no Python needed to play
- 138 automated tests (85 EditMode, 53 PlayMode)

### v1.1.0 (2026-10-27)

[Release page and download](https://github.com/crismand/arena-shooter/releases/tag/v1.1.0) · tag on `307c719` · [PR #1](https://github.com/crismand/arena-shooter/pull/1), [PR #2](https://github.com/crismand/arena-shooter/pull/2)

- Instant restart: the arena resets in place instead of reloading the scene, and the camera cuts back to the player
- Title screen with Play, Settings, Quit and the best score
- Settings menu: music and effects volume, fullscreen, saved between sessions
- Settings and Quit in the pause menu
- Fix: movement input is read in `Update` instead of `FixedUpdate`
- Groundwork for the ML-Agents player: the `IPlayerInput` seam, per-arena event channels, `Arena.ResetArena()`
- GitHub Actions: tests on pushes to `dev` and PRs into `main`; release builds on tags
- README, ROADMAP and this wiki
- 102 automated tests (64 EditMode, 38 PlayMode)

### v1.0.0 (2026-10-23)

[Release page and download](https://github.com/crismand/arena-shooter/releases/tag/v1.0.0) · tag on `73fa800`

The first complete version, built in six steps:

- Movement, mouse and right-stick aiming, pooled bullets, arena and following camera
- Chaser, Shooter and Tank enemies; four authored waves, then endless scaling
- Spread, Rapid and Shield power-ups dropped by enemies
- Screen shake, hit-stop, particle bursts, sound effects and music
- Saved high score; pause menu, game over screen with Restart and Quit
- 73 automated tests (50 EditMode, 23 PlayMode) and a Windows build script

### Unreleased (on `dev`)

Nothing yet.
