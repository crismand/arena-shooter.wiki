# 🤖 ML Agent

Plan for training a reinforcement-learning agent to play the arena with [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents). The short version lives on the [Roadmap](Roadmap); this page has the design and the training setup.

> [!NOTE]
> This is a plan. Nothing past step 2 exists yet, and the numbers below (rewards, hyperparameters, training time) are starting points to tune, not measured results.

## Releases

Steps 1 to 3 are refactors the game needs anyway and shipped in **v1.1.0**, alongside instant restarts and new menus. Steps 4 to 7 are **v1.2.0**, which ends with the trained agent shipped as an "AI plays" mode. See the [Roadmap](Roadmap).

## Goal of milestone 1

A PPO agent, trained only from rewards, that clearly beats a random agent on mean survival time and kills (read from TensorBoard), and whose exported `.onnx` model plays the real arena in the editor.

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
| 4. ML-Agents package | `com.unity.ml-agents` and an `AS.Agents` assembly referencing AS.Core, AS.Player and ML-Agents. No game assembly depends on it. | |
| 5. Agent and training scene | `ArenaAgent` and a `Training` scene without UI, music, screen shake or hit-stop. | |
| 6. Python training | The `ml/` folder, a training build, first runs. | |
| 7. AI plays | The trained model in `Assets/_Project/Models/`, shipped as an attract mode on the v1.1.0 title screen or a Watch AI option. | |

## Agent design (first pass)

| | |
|---|---|
| **Observations** | A 2D ray perception sensor (about 16 rays, tagged enemy, enemy projectile and wall), plus own velocity, health fraction, aim direction and weapon cooldown |
| **Actions** | Continuous ×4: move x/y and aim x/y. Discrete ×1: fire or hold |
| **Rewards** | +0.5 per kill, −0.1 per hit taken, −1 on death, +0.001 per step alive. Kills and hits come from the existing event bus events |
| **Episode end** | Death, or about 3,000 steps |

The kill reward has to outweigh the survival reward, or the agent learns to run in circles. Reward shaping is where most of the tuning goes.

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
   └─ README.md
```

`ml/.venv/`, `ml/results/` and `Builds/Training/` are git-ignored.

## Training

- **Python:** the `mlagents` package has historically required Python 3.10, so it gets its own venv in `ml/.venv`. Pin the versions that match the Unity package when step 6 starts.
- **In the editor:** `mlagents-learn ml/config/arena_ppo.yaml --run-id=m1_001`, then press Play. Slow, but the place to debug rewards.
- **Headless:** an **AS → Build → Training** entry next to the Windows build produces a headless player; run it with `--env=Builds/Training/… --num-envs=4 --no-graphics --time-scale=20`.
- **Watching:** `tensorboard --logdir ml/results`. Cumulative reward, episode length and policy entropy are the first three to look at.
- **Starting config:** PPO, `batch_size: 1024`, `buffer_size: 10240`, `learning_rate: 3e-4`, two hidden layers of 256, `max_steps: 2e6`.
- **New content:** fine-tune from an earlier run with `--initialize-from=<run-id>` instead of starting over.

Training never runs in CI. The GameCI test jobs only need the ML-Agents package to resolve.

## Later milestones

- **Playtester:** agents at several skill levels run each wave, arena or boss many times and log deaths, clear times and damage taken, for tuning difficulty.
- **Self-play duels:** a 1v1 mode trained with ML-Agents self-play and ELO, giving a ladder of AI opponents.
- **Imitation:** record human play and train with behavioral cloning or GAIL, alone or mixed with RL.
- **Curriculum:** train across several arenas once they exist, which the per-arena events from step 2 make possible.
