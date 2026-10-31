# 🤖 ML Agent

A reinforcement-learning agent, trained with [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents) (PPO), that plays the arena. It shipped in **v1.2.0** as the **Watch AI** button on the title screen. This page covers how it's built, how it was trained, how it did, and what's next. The short version is on the [Roadmap](Roadmap).

## Results

The goal of milestone 1: a PPO agent, trained only from rewards, that beats both a random agent and an idle one on mean survival time and on mean kills, and plays the real arena in the game.

Run `m1_001`, 2M steps, evaluated over 50 episodes per policy with `ml/evaluate.py` (deterministic actions for the trained model):

| Policy | Survival (s) | Kills | Died |
|---|---|---|---|
| Idle | 9.3 ± 1.6 | 0 | 100% |
| Random | 13.7 ± 9.2 | 2.6 ± 1.7 | 100% |
| **Trained** | **48.6 ± 14.3** | **11.5 ± 7.0** | **48%** |

Training episodes stop after 60 s of game time, so the 52% that didn't die lasted the whole episode. Mean reward reached about 4.6 by the end of training.

Watching it play in the game shows three gaps; see [What's next](#whats-next).

## Steps

| Step | What it added | Shipped in |
|---|---|---|
| 1. Input seam | `IPlayerInput` (move, aim direction, fire) between the player and the Input System. `HumanPlayerInput` implements it for keyboard, mouse and gamepad, and `AgentInput` for the agent. | v1.1.0 |
| 2. Arena container | An `Arena` root owns an event channel; gameplay under it publishes there, and it forwards to the global bus unless it's an unwatched training arena. | v1.1.0 |
| 3. In-place reset | `Arena.ResetArena()` publishes `ArenaReset`, and each system puts its own part back: the player is restored, enemies, bullets and pickups go back to their pools without counting as kills, and the wave director starts over before wave 1. | v1.1.0 |
| 4. ML-Agents package | `com.unity.ml-agents` 4.1.0 (on Inference Engine) and the `AS.Agents` assembly. `mlagents` 1.1.0 pinned in `ml/requirements.txt` in the same change. | v1.2.0 |
| 5. Agent and training scene | `ArenaAgent`, `AgentInput`, the sensor tags and the `Training` scene. | v1.2.0 |
| 6. Training and evaluation | The `ml/` folder, the training build, run `m1_001` and the evaluation above. | v1.2.0 |
| 7. Watch AI | The model in `Assets/_Project/Models/`, a Watch AI button on the title screen; any button returns to the title. | v1.2.0 |
| 8. Release | README, wiki and roadmap updated, and the v1.2.0 tag. | v1.2.0 |

## Agent design

| | |
|---|---|
| **Observations** | A 2D ray perception sensor: 17 rays all around the player (8 per side plus straight ahead), 20 units long, sphere-cast with radius 0.3, detecting the Enemy, EnemyProjectile, Wall and Pickup tags. Plus 8 numbers: position in the arena, velocity, health fraction, aim direction and weapon cooldown, all about −1..1 |
| **Actions** | Continuous ×4: move x/y and aim x/y. Discrete ×1: fire or hold. A decision every 5 physics steps (`DecisionRequester`), repeated in between |
| **Rewards** | +0.5 per kill, −0.1 per hit taken, −1 on death, +0.001 per step alive. Kills, hits and death come from the arena's own event channel |
| **Episode end** | Death, or 3,000 steps (60 s of game time) in training. No limit in the game |

### How it plugs in

- **`ArenaAgent`** lives on its own object next to the player, not on the player, because the player is switched off when it dies. It follows the player each physics step so the rays start there. Each episode calls `Arena.ResetArena()` and reports survival time, kills and whether it died to ML-Agents' stats channel, which TensorBoard and `evaluate.py` read.
- **`AgentInput`** is an `IPlayerInput` component on the player. An aim shorter than a small threshold keeps the previous aim, so the barrel doesn't spin around a zero vector.
- **`WatchMode`** listens for `GameStateChanged` on the global bus. On entering `Watching` it points `PlayerController` and `PlayerAim` at `AgentInput` and switches the agent object on; on leaving it, it hands them back to `HumanPlayerInput` and switches the agent off. The agent object is saved inactive, so ML-Agents doesn't start at all unless someone presses Watch AI.
- **`GameManager.WatchAI()`** resets the arena and enters `Watching`. While watching, kills still score, and a death just starts again: no game over and no high score. `InputReader.AnyButtonPressed` returns to the title, ignoring presses in the first half second so the click on Watch AI doesn't end it at once.

In the game, the agent runs the shipped model in `InferenceOnly` mode with deterministic actions, on Inference Engine. No Python is needed.

### Changes from the plan

- **No `ArenaEpisode`.** Episode handling (reset, stats) folded into `ArenaAgent`, which already listened to the arena's events.
- **A Pickup tag** next to Enemy, EnemyProjectile and Wall, so the rays can see pickups.
- **Position** joined the vector observations, so the agent knows where the walls and corners are without ray-tracing for them.
- **`AS.Agents` references `AS.Combat`** as well as AS.Core and AS.Player, for `Health` and `Weapon`.
- **`WatchMode`** keeps ML-Agents out of the game: the game only knows a `Watching` state, and the glue lives in `AS.Agents`.
- **The model is stored with Git LFS** (`*.onnx` in `.gitattributes`), like the other binaries.

## Training scene

The `Training` scene holds one `Arena` with `forwardToGlobal` off, so nothing on the global bus (HUD, score, sounds, screen shake) hears it. It has no `GameManager`, UI, music, screen shake or hit-stop: `HitStop` and `GameManager` both set `Time.timeScale`, which training runs at 20. Episodes call `Arena.ResetArena()` themselves.

The 2D ray sensor detects objects by tag, while the game sorts objects by layer, so the enemy, projectile and pickup prefabs and the arena walls carry tags too. The rays only cast against the Enemy, EnemyShot, Wall and Pickup layers, which keeps the camera-bounds trigger and the player's own collider out of them.

Both scenes are generated by `SceneBuilder`; `SceneBuilder.Training.cs` builds the agent for both.

## Layout

```
arena-shooter/
├─ Assets/_Project/
│  ├─ Scripts/Agents/        AS.Agents.asmdef, ArenaAgent, AgentInput, WatchMode
│  ├─ Scenes/Training.unity
│  └─ Models/ArenaAgent.onnx the shipped model (run m1_001), in Git LFS
└─ ml/
   ├─ config/arena_ppo.yaml
   ├─ requirements.txt       pinned mlagents and torch (CUDA build)
   ├─ train.ps1              mlagents-learn with our defaults
   ├─ evaluate.py            trained vs random vs idle agents
   └─ README.md              versions and setup
```

`ml/.venv/`, `ml/results/` and `Builds/Training/` are git-ignored.

## Training

| Unity package | Python package | Python | PyTorch |
|---|---|---|---|
| `com.unity.ml-agents` 4.1.0 | `mlagents` 1.1.0 | 3.10.11 | 2.5.1 (CUDA 12.1) |

Setup is in [`ml/README.md`](https://github.com/crismand/arena-shooter/blob/dev/ml/README.md). Then:

1. **Build** the training player: **AS → Build → Training** writes `Builds/Training/ArenaTraining.exe`.
2. **Train:** `ml/train.ps1 -RunId m1_001` runs four copies headless at a time scale of 20. Add `-Editor` to train against the Editor instead (open the Training scene and press Play when asked): slow, but the place to debug rewards. `-InitializeFrom <run>` fine-tunes from an earlier run, `-Resume` continues one.
3. **Watch:** `ml/.venv/Scripts/tensorboard --logdir ml/results`. Cumulative reward, episode length, policy entropy, and the `Arena/` survival, kills and died stats.
4. **Evaluate:** `ml/.venv/Scripts/python ml/evaluate.py --model ml/results/<run>/ArenaAgent.onnx --episodes 50` plays each policy and prints the table above; `--json` saves it.
5. **Ship:** copy the `.onnx` over `Assets/_Project/Models/ArenaAgent.onnx`.

The config is PPO with `batch_size: 1024`, `buffer_size: 10240`, `learning_rate: 3e-4` (linear), two hidden layers of 256, `time_horizon: 128` and `max_steps: 2e6`. Steps count decisions, so 2M of them is about 55 hours of game time.

Training never runs in CI. The GameCI test jobs only need the ML-Agents package to resolve.

> [!NOTE]
> In the Editor, ML-Agents tries to reach a trainer on port 5004 when the agent starts, so Watch AI may log a "couldn't connect to trainer" warning and pause briefly before the agent moves. A player build only connects when started with `--mlagents-port`, so the shipped game never tries.

## What's next

Watching `m1_001` play shows three gaps, all from what it observes and how it's rewarded:

- **It only sees a few units out.** The 17 rays are about 4 units apart at a distance of 10, so a single enemy usually slips between them, and rays stop at walls. Give it a list of every enemy and pickup with an ML-Agents `BufferSensor` (relative position, velocity, type, not blocked by walls), plus the number of enemies left. Keep the rays for walls and bullets.
- **It doesn't hunt down enemies stuck on obstacles.** It can't see them, and the per-step survival reward means a stuck enemy is free points while killing it brings the next wave. Reward clearing a wave (`WaveCleared`), and replace the survival reward with a small cost per step while enemies remain.
- **It ignores pickups.** Nothing rewards collecting one, and the rays rarely hit them. Add a small reward on `PickupCollected`.

New observations change the model's inputs, so this is a fresh run (`m2`), not a continuation of `m1_001`. Watch AI takes whatever model is in `Models/`.

## Later milestones

- **Playtester:** agents at several skill levels run each wave, arena or boss many times and log deaths, clear times and damage taken, for tuning difficulty.
- **Self-play duels:** a 1v1 mode trained with ML-Agents self-play and ELO, giving a ladder of AI opponents.
- **Imitation:** record human play and train with behavioral cloning or GAIL, alone or mixed with RL.
- **Curriculum:** train across several arenas once they exist, which the per-arena events from step 2 make possible.
