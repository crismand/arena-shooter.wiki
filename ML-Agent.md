# 🤖 ML Agent

A reinforcement-learning agent, trained with [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents) (PPO), that plays the arena. It shipped in **v1.2.0** as the **Watch AI** button on the title screen, and **v1.3.0** replaced its model with `m3`, which sees every enemy, pickup and nearby bullet. This page covers how it's built, how it was trained, how it did, and what's next. The short version is on the [Roadmap](Roadmap).

## Results

### v1.3.0: `m3_001`

The goal for v1.3.0: over 50 evaluation episodes in the v1.3.0 arena (Dashers, Splitters, the new pickups and a boss on wave 5), beat `m1` on mean survival time and mean kills, reach the first boss wave in most episodes, and keep beating the random and idle agents.

Every policy evaluated over 50 episodes from wave 1 with `ml/evaluate.py` (deterministic actions for trained models):

| Policy | Survival (s) | Kills | Wave reached | Died | Reached the boss |
|---|---|---|---|---|---|
| Idle | 9.0 ± 1.4 | 0 | 1.0 | 100% | 0% |
| Random | 11.4 ± 4.4 | 2.3 ± 1.4 | 1.0 | 100% | 0% |
| `m1_001` (v1.2.0) | **151.6 ± 127.8** | 12.9 ± 7.0 | 2.0 | 58% | 0% |
| **`m3_001`** (shipped) | 82.8 ± 82.9 | **21.1 ± 7.8** | **3.0** | 88% | 0% |

`m3` met part of the goal. It beats `m1` on kills and waves reached, and both baselines on everything. It doesn't beat `m1` on survival, because `m1` lasts by keeping out of the way rather than clearing waves, and it never reaches the boss. It shipped anyway, as the better player to watch; the boss stays the target for the next agent.

### v1.2.0: `m1_001`

The goal of milestone 1: a PPO agent, trained only from rewards, that beats both a random agent and an idle one on mean survival time and on mean kills, and plays the real arena in the game.

Run `m1_001`, 2M steps, evaluated over 50 episodes per policy in the v1.2.0 arena:

| Policy | Survival (s) | Kills | Died |
|---|---|---|---|
| Idle | 9.3 ± 1.6 | 0 | 100% |
| Random | 13.7 ± 9.2 | 2.6 ± 1.7 | 100% |
| **Trained** | **48.6 ± 14.3** | **11.5 ± 7.0** | **48%** |

Training episodes stopped after 60 s of game time then, so the 52% that didn't die lasted the whole episode. Watching it play showed three gaps, which `m2` and `m3` set out to fix (see [v1.3.0 runs](#v130-runs-m2-and-m3)).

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

## v1.3.0 runs: `m2` and `m3`

Watching `m1_001` showed three gaps: it only saw a few units out (its 17 rays spread apart with distance and stop at walls), it didn't hunt down stuck enemies (the survival reward made waiting pay), and it ignored pickups. v1.3.0 also added two enemies, three pickups and a boss for it to learn. New observations change the model's inputs, so each run trained fresh.

| Run | What changed | Steps | Survival | Kills | Wave reached |
|---|---|---|---|---|---|
| `m2_001` | A buffer sensor listing every enemy and pickup, enemies left and the wave; wave, pickup and per-step rewards replacing the survival reward | 5M | 45.5 s | 15.2 | 2.4 |
| `m2_002` | Bigger hit, death and wave rewards | 5M | 49.3 s | 15.0 | 2.3 |
| `m2_003` | Episodes start at a random wave from 1 to 5, to practise later waves and the boss | 5M | 52.9 s | 8.0 | 1.8 |
| **`m3_001`** | Back to wave 1 starts; a second buffer sensor with the 24 nearest enemy bullets, since the rays missed most of a spread | 10M | 82.8 s | 21.1 | 3.0 |

All four were evaluated over 50 episodes from wave 1, and none reached the boss. The `m2` runs stalled around wave 2, and random start waves made `m2_003` worse at the early waves without getting it any further. Seeing bullets got `m3` a wave further. It trained for about 21.5 hours and was still improving slowly at the end.

## Agent design

As of `m3`:

| | |
|---|---|
| **Vector observations** | 10 numbers, about −1..1: position in the arena, velocity, health fraction, aim direction, weapon cooldown, enemies left and the wave number |
| **Entities** | A `BufferSensor` of up to 32 enemies and pickups, 19 numbers each: a one-hot over the 7 enemy kinds and 6 pickup kinds, offset from the player, velocity, health fraction and whether a Dasher is charging. Not blocked by walls |
| **Bullets** | A second `BufferSensor` of the 24 nearest enemy bullets: offset and velocity. Its own sensor, so a boss's ring can't push enemies out of the entity list |
| **Rays** | A 2D ray perception sensor: 17 rays all around the player (8 per side plus straight ahead), 20 units long, sphere-cast with radius 0.3, detecting walls and enemy bullets |
| **Actions** | Continuous ×4: move x/y and aim x/y. Discrete ×1: fire or hold. A decision every 5 physics steps (`DecisionRequester`), repeated in between |
| **Rewards** | +0.3 per kill, +3 per wave cleared (+6 for a boss wave), +0.1 per pickup, −0.5 per hit taken, −5 on death, −0.0002 per step while enemies remain. All from the arena's own event channel |
| **Episode end** | Death, or 15,000 steps (300 s of game time) in training. No limit in the game |

`m1` had only the rays (which then also saw enemies and pickups) and 8 vector numbers, with +0.5 per kill, −0.1 per hit, −1 on death and +0.001 per step alive.

### How it plugs in

- **`ArenaAgent`** lives on its own object next to the player, not on the player, because the player is switched off when it dies. It follows the player each physics step so the rays start there. Each episode calls `Arena.ResetArena()` (at a random start wave when the trainer sets `max_start_wave`) and reports survival time, kills, whether it died and the wave reached to ML-Agents' stats channel, which TensorBoard and `evaluate.py` read.
- **`Projectile`** keeps a list of each arena's bullets in flight, which the bullet sensor reads.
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

The 2D ray sensor detects objects by tag, while the game sorts objects by layer, so the enemy, projectile and pickup prefabs and the arena walls carry tags too. Since `m2`, enemies and pickups come through the buffer sensor and the rays only look for walls and enemy bullets. The rays only cast against the Enemy, EnemyShot, Wall and Pickup layers, which keeps the camera-bounds trigger and the player's own collider out of them.

Both scenes are generated by `SceneBuilder`; `SceneBuilder.Training.cs` builds the agent for both.

## Layout

```
arena-shooter/
├─ Assets/_Project/
│  ├─ Scripts/Agents/        AS.Agents.asmdef, ArenaAgent, AgentInput, WatchMode
│  ├─ Scenes/Training.unity
│  └─ Models/ArenaAgent.onnx the shipped model (run m3_001), in Git LFS
└─ ml/
   ├─ config/arena_ppo.yaml
   ├─ requirements.txt       pinned mlagents and torch (CUDA build)
   ├─ train.ps1              mlagents-learn with our defaults
   ├─ evaluate.py            trained vs random vs idle agents, and vs a saved run
   └─ README.md              versions and setup
```

`ml/.venv/`, `ml/results/` and `Builds/Training/` are git-ignored.

## Training

| Unity package | Python package | Python | PyTorch |
|---|---|---|---|
| `com.unity.ml-agents` 4.1.0 | `mlagents` 1.1.0 | 3.10.11 | 2.5.1 (CUDA 12.1) |

Setup is in [`ml/README.md`](https://github.com/crismand/arena-shooter/blob/dev/ml/README.md). Then:

1. **Build** the training player: **AS → Build → Training** writes `Builds/Training/ArenaTraining.exe`.
2. **Train:** `ml/train.ps1 -RunId m3_001` runs four copies headless at a time scale of 20. Add `-Editor` to train against the Editor instead (open the Training scene and press Play when asked): slow, but the place to debug rewards. `-InitializeFrom <run>` fine-tunes from an earlier run, `-Resume` continues one.
3. **Watch:** `ml/.venv/Scripts/tensorboard --logdir ml/results`. Cumulative reward, episode length, policy entropy, and the `Arena/` survival, kills, died and wave reached stats.
4. **Evaluate:** `ml/.venv/Scripts/python ml/evaluate.py --model ml/results/<run>/ArenaAgent.onnx --episodes 50` plays each policy and prints survival, kills, deaths, wave reached and boss rate; `--json` saves it, and `--against <saved .json>` adds that run's trained row for comparison, since models with different inputs can't play in the same build.
5. **Ship:** copy the `.onnx` over `Assets/_Project/Models/ArenaAgent.onnx`. The EditMode test `TheTrainedModel_MatchesTheAgentsObservations` fails if its inputs don't match the agent's sensors, which would otherwise crash Watch AI.

The config is PPO with `batch_size: 1024`, `buffer_size: 10240`, `learning_rate: 3e-4` (linear), two hidden layers of 256, `time_horizon: 128` and `max_steps: 1e7` (`m1` used 2M and `m2` 5M). Steps count decisions, so 10M of them is about 280 hours of game time, which took about 21.5 hours with four copies on one PC. `environment_parameters: max_start_wave` sets the random start wave; it's 1 for `m3`.

Training never runs in CI. The GameCI test jobs only need the ML-Agents package to resolve.

> [!NOTE]
> In the Editor, ML-Agents tries to reach a trainer on port 5004 when the agent starts, so Watch AI may log a "couldn't connect to trainer" warning and pause briefly before the agent moves. A player build only connects when started with `--mlagents-port`, so the shipped game never tries.

## What's next

`m3` gets to wave 3 on average and never reaches the boss on wave 5. Candidates for the next agent:

- **Aim and fire with purpose (planned for `m4`).** Watching `m3`: it aims well once it has fixed on a target, but between targets its aim swings around and it fires nonstop, much like the random agent. Firing is free and only kills pay, so `m4` adds a small reward per hit and a small cost per shot, and maybe a cost on large aim changes. Rewards only, so it can continue from `m3`. Steps and pass mark on the [Roadmap](Roadmap#-next-agent-m4-aiming-and-the-boss).
- **Train longer.** `m3` was still improving slowly at 10M steps; continuing it with `-InitializeFrom m3_001` needs no code changes.
- **Survive, not just kill.** It dies in 88% of episodes, more than `m1`. Hits and death may need to cost more against the wave reward.
- **Reach the boss.** Random start waves hurt `m2_003`, but a curriculum that only raises the start wave once waves 1–4 are reliable might not.

## Later milestones

- **Playtester:** agents at several skill levels run each wave, arena or boss many times and log deaths, clear times and damage taken, for tuning difficulty.
- **Self-play duels:** a 1v1 mode trained with ML-Agents self-play and ELO, giving a ladder of AI opponents.
- **Imitation:** record human play and train with behavioral cloning or GAIL, alone or mixed with RL.
- **Curriculum:** train across several arenas once they exist, which the per-arena events from step 2 make possible.
