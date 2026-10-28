# 🤖 ML Agent

Plan for training a reinforcement-learning agent to play the arena with [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents). The short version lives on the [Roadmap](Roadmap); this page has the design and the training setup.

> [!NOTE]
> This is a plan. Nothing past step 3 exists yet, and the numbers below (rewards, hyperparameters, training time) are starting points to tune, not measured results.

## Releases

Steps 1 to 3 are refactors the game needs anyway and shipped in **v1.1.0**, alongside instant restarts and new menus. Steps 4 to 8 are **v1.2.0**, which ends with the trained agent shipped as a Watch AI mode. See the [Roadmap](Roadmap).

## Goal of milestone 1

A PPO agent, trained only from rewards, that beats both a random agent and an idle one on mean survival time and on mean kills over the evaluation run (see [Training](#training)), and whose exported `.onnx` model plays the real arena in the editor.

Out of scope for milestone 1: self-play, imitation learning, curriculum, and several arenas per scene.

## Why the order

Two things in the current code block training, and both also block more arenas and bosses:

- **Input is tied to devices.** `PlayerController` and `PlayerAim` read the `InputReader` asset directly, and aiming turns a mouse position in screen pixels into a direction. An agent has no mouse.
- **Restart reloaded the scene.** `GameManager.Restart()` called `SceneManager.LoadScene`. Training resets thousands of times, and moving between arenas or retrying a boss wants the same in-place reset.

Step 2 gave each arena its own event channel, so several arenas can now share a scene without hearing each other; only the one that forwards to the global bus drives the HUD, score and effects. Step 3 made `Arena.ResetArena()` put a run back to its start in place, which an episode will call.

## Steps

| Step | What it adds | Status |
|---|---|---|
| 1. Input seam | `IPlayerInput` (move, aim direction, fire) between the player and the Input System. `HumanPlayerInput` implements it for keyboard, mouse and gamepad; an `AgentInput` will too. Pure refactor, plus a PlayMode test that drives the player from a scripted source. | ✅ Shipped in v1.1.0 |
| 2. Arena container | An `Arena` root owns an event channel; gameplay under it publishes there, and it forwards to the global bus unless it's an unwatched training arena. | ✅ Shipped in v1.1.0 |
| 3. In-place reset | `Arena.ResetArena()` publishes `ArenaReset`, and each system puts its own part back: the player is restored, enemies, bullets and pickups go back to their pools without counting as kills, and the wave director starts over before wave 1. `GameManager.Restart()` uses it, and so will the agent's episodes. | ✅ Shipped in v1.1.0 |
| 4. ML-Agents package | `com.unity.ml-agents` and an `AS.Agents` assembly referencing AS.Core, AS.Player and ML-Agents. No game assembly depends on it. The Python `mlagents` version that matches the package is pinned in `ml/requirements.txt` in the same change. | |
| 5. Agent and training scene | `ArenaAgent`, `AgentInput`, the ray sensor tags and a `Training` scene; see [Training scene](#training-scene). Tests: an EditMode test that `AgentInput` turns actions into move, aim and fire (a near-zero aim returns false so the barrel holds), a PlayMode test that an episode reset leaves the arena clean, and an asset validation test that enemy, projectile and wall prefabs carry their tags. | |
| 6. Python training and evaluation | The `ml/` folder, a training build, first runs, and the evaluation run against random and idle agents. | |
| 7. Watch AI | The trained model in `Assets/_Project/Models/`, behind a Watch AI button on the title screen; any input returns to the title. An idle attract mode can come later. | |
| 8. Release | README, Home, Releases, this page and the Roadmap updated, and the v1.2.0 tag. | |

## Agent design (first pass)

| | |
|---|---|
| **Observations** | A 2D ray perception sensor (about 16 rays, tagged enemy, enemy projectile and wall), plus own velocity, health fraction, aim direction and weapon cooldown |
| **Actions** | Continuous ×4: move x/y and aim x/y. Discrete ×1: fire or hold |
| **Rewards** | +0.5 per kill, −0.1 per hit taken, −1 on death, +0.001 per step alive. Kills and hits come from the existing event bus events |
| **Episode end** | Death, or about 3,000 steps |

The kill reward has to outweigh the survival reward, or the agent learns to run in circles. Reward shaping is where most of the tuning goes.

## Training scene

The `Training` scene holds one `Arena` with `forwardToGlobal` off, so nothing on the global bus (HUD, score, sounds, screen shake) hears it. Two more things need care:

- **Nothing may set `Time.timeScale`.** `HitStop` freezes time on hits, and `GameManager` stops it on pause and game over. Training runs the academy at a time scale of 20, and either one would fight it. The scene has no `GameManager`; `ArenaEpisode` calls `Arena.ResetArena()` itself when an episode begins.
- **The sensor needs tags.** The 2D ray perception sensor detects objects by tag, but the game sorts objects by layer (`Layers`) and defines no tags. Step 5 adds Enemy, EnemyProjectile and Wall tags and sets them on the prefabs and the arena walls.

## Layout

The training code lives in this repo, so the agent code and the config that trained a model are versioned together.

```
arena-shooter/
├─ Assets/_Project/
│  ├─ Scripts/Agents/        AS.Agents.asmdef, ArenaAgent, AgentInput, ArenaEpisode
│  ├─ Scenes/Training.unity
│  └─ Models/                trained .onnx files, committed once a run succeeds
└─ ml/
   ├─ config/arena_ppo.yaml
   ├─ requirements.txt       pinned mlagents and torch (CUDA build)
   ├─ train.ps1              mlagents-learn with our defaults
   ├─ evaluate.py            trained vs random vs idle agents, mean survival and kills
   └─ README.md
```

`ml/.venv/`, `ml/results/` and `Builds/Training/` are git-ignored.

## Training

- **Python:** the `mlagents` package has historically required Python 3.10, so it gets its own venv in `ml/.venv`. The Unity package and the Python package are released in pairs, so both are pinned in step 4, in the same change: for Unity 6 that is the 4.x line of `com.unity.ml-agents`, which runs models on Inference Engine. Take the exact pair from the ML-Agents release notes at that point.
- **In the editor:** `mlagents-learn ml/config/arena_ppo.yaml --run-id=m1_001`, then press Play. Slow, but the place to debug rewards.
- **Headless:** an **AS → Build → Training** entry next to the Windows build produces a headless player; run it with `--env=Builds/Training/… --num-envs=4 --no-graphics --time-scale=20`.
- **Watching:** `tensorboard --logdir ml/results`. Cumulative reward, episode length and policy entropy are the first three to look at.
- **Starting config:** PPO, `batch_size: 1024`, `buffer_size: 10240`, `learning_rate: 3e-4`, two hidden layers of 256, `max_steps: 2e6`.
- **Evaluation:** `ml/evaluate.py` runs the headless build for a fixed number of episodes each with the trained model, a random agent and an idle one, and prints mean survival time and mean kills. This is the milestone's pass mark, and the start of the playtester below.
- **New content:** fine-tune from an earlier run with `--initialize-from=<run-id>` instead of starting over.

Training never runs in CI. The GameCI test jobs only need the ML-Agents package to resolve.

## Later milestones

- **Playtester:** agents at several skill levels run each wave, arena or boss many times and log deaths, clear times and damage taken, for tuning difficulty.
- **Self-play duels:** a 1v1 mode trained with ML-Agents self-play and ELO, giving a ladder of AI opponents.
- **Imitation:** record human play and train with behavioral cloning or GAIL, alone or mixed with RL.
- **Curriculum:** train across several arenas once they exist, which the per-arena events from step 2 make possible.
