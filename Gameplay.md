# 🎮 Gameplay

Everything about how the game plays, with the actual numbers from the project. Most values live in ScriptableObject assets under `Assets/_Project/Data`, so you can tune them in the Inspector without touching code.

> [!TIP]
> Data assets survive a rebuild of the scene, so tune them freely. Values that sit on scene objects or prefabs (the Feedback object, the player, the wave director) are overwritten every time `SceneBuilder` runs; to keep a change there, put it in `Assets/_Project/Editor/SceneBuilder.cs`. See [Development › SceneBuilder](Development#scenebuilder).

## Controls

| | Keyboard and mouse | Gamepad |
|---|---|---|
| Move | WASD or arrow keys | Left stick |
| Aim | Mouse | Right stick |
| Fire | Hold left mouse button (or Enter) | Push the right stick (fires automatically) |
| Pause | Esc | Start |
| Menus | Arrow keys + Enter, or click | D-pad / left stick + South button |

## Menus

| Screen | Buttons | Notes |
|---|---|---|
| Title | Play, Settings, Quit | Opens the game, with your best score. The arena waits frozen behind it. Turn off **Show Title** on the `GameManager` to start a run straight away. |
| Pause | Resume, Restart, Settings, Quit | Esc or Start toggles it. Restart resets the run in place. |
| Settings | Music and Effects sliders, Fullscreen, Back | Volume goes through the mixer's Music and SFX groups (exposed as `MusicVolume` and `SfxVolume`; full is 0 dB, half about -6 dB). Settings are saved in PlayerPrefs on Back and applied at startup. Fullscreen has no effect in the Editor's Game view. Back returns to the menu that opened it; unpausing closes it. |
| Game over | Restart, Quit | Score, wave reached and best score. |

## The player

| | Value | Where |
|---|---|---|
| Health | 5 | `Health` on the Player (set by SceneBuilder) |
| Invulnerability after a hit | 1 s | same |
| Move speed | 7 units/s | `PlayerController` |
| Acceleration | 70 units/s² | same |

## Enemies

| | Chaser | Shooter | Tank |
|---|:---:|:---:|:---:|
| Behaviour | Runs straight at you | Keeps about 7 units away, circles, shoots | A slow, heavy Chaser |
| Health | 3 | 2 | 12 |
| Speed | 3.5 | 3 | 1.6 |
| Contact damage | 1 | 1 | 2 |
| Score | 10 | 25 | 50 |
| Power-up drop chance | 8% | 15% | 50% |
| Data asset | `Enemy_Chaser` | `Enemy_Shooter` | `Enemy_Tank` |

The Tank uses the same code as the Chaser with its own data and a bigger body. The Shooter waits 1 s after spawning before its first shot and fires at 0.8 shots/s within 11 units.

## Waves

| Wave | Enemies | Spawn interval |
|:---:|---|:---:|
| 1 | 6 Chasers | 1.0 s |
| 2 | 8 Chasers, 2 Shooters | 0.85 s |
| 3 | 10 Chasers, 3 Shooters, 1 Tank | 0.7 s |
| 4 | 12 Chasers, 4 Shooters, 2 Tanks | 0.6 s |
| 5+ | Wave 4, scaled up | Shorter each wave |

Waves after the last authored one repeat it with **25% more enemies per extra wave** (rounded up) and a spawn interval **10% shorter per extra wave**, never below 0.25 s. Wave 5 has 15 Chasers, 5 Shooters and 3 Tanks spawning every 0.54 s.

The first wave starts after 1 s, there's a 2.5 s break between waves, and spawning pauses while 20 enemies are alive. Enemies only spawn at points at least 6 units from you. Wave assets are `Wave_01`–`Wave_04`; the scaling settings are on the `WaveDirector` in the scene.

## Power-ups

Killed enemies sometimes drop a pickup (see drop chances above). It spins, starts blinking 3 s before it disappears, and lasts 10 s in total.

| Power-up | Effect | Duration |
|---|---|:---:|
| 🟠 **Spread** | Five bullets fanned across 40°, 5 shots/s | 8 s |
| 🟢 **Rapid** | 16 shots/s with faster bullets | 8 s |
| 🔵 **Shield** | Ignore all damage; a bubble shows around you | 6 s |

Collecting the same power-up again restarts its timer; a new weapon power-up replaces the current one. Active power-ups count down under the health bar.

## Weapons

| Asset | Used by | Fire rate | Bullets | Notes |
|---|---|:---:|:---:|---|
| `Weapon_Blaster` | Player | 8/s | 1 | Base weapon; speed 18, lifetime 1.5 s |
| `Weapon_Spread` | Spread power-up | 5/s | 5 across 40° | Speed 16, lifetime 1.2 s |
| `Weapon_Rapid` | Rapid power-up | 16/s | 1 | Speed 20, lifetime 1.2 s |
| `Weapon_EnemyBlaster` | Shooter | 0.8/s | 1 | Slow (9 units/s) pink bullets, lifetime 3 s |

## Game feel

All of these are on the **Feedback** object in the scene.

| Effect | When | Setting |
|---|---|---|
| Screen shake | Player hit / death / kill | Force 0.35 / 0.9 / 0.1 (kills scale with the enemy's score: a Tank shakes 2.2× a Chaser) |
| Hit-stop (time freeze) | Player hit / death / kill | 0.08 s / 0.3 s / 0.02 s of real time |
| Particle bursts | Enemy death (in its colour), bullet impact, player hit, player death, pickup | Prefabs in `Prefabs/Effects` |
| Sound effects | Shots, hits, deaths, pickups, wave start and clear | Per-cue volume, pitch jitter and minimum gap on `SoundEffects` |
| Music | Always | 0.45 volume, ducks to 0.15 when paused, fades out on game over |

## Score and high score

Each kill adds the enemy's score value. The HUD shows your score and **BEST**, which climbs live once you pass your record. On game over the best score is saved (in PlayerPrefs) and the game over screen says **NEW BEST!** or shows the old best.
