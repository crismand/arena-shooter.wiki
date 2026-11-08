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
| Title | Play, Watch AI, Guide, Settings, Quit | Opens the game, with your best score. Watch AI lets the [ML agent](ML-Agent) play until you press any button. Guide opens the field guide. The arena waits frozen behind it. Turn off **Show Title** on the `GameManager` to start a run straight away. |
| Pause | Resume, Restart, Settings, Quit | Esc or Start toggles it. Restart resets the run in place. |
| Settings | Music and Effects sliders, Fullscreen, Back | Volume goes through the mixer's Music and SFX groups (exposed as `MusicVolume` and `SfxVolume`; full is 0 dB, half about -6 dB). Settings are saved in PlayerPrefs on Back and applied at startup. Fullscreen has no effect in the Editor's Game view. Back returns to the menu that opened it; unpausing closes it. |
| Game over | Restart, Quit | Score, wave reached and best score. |
| Field guide | Any button for the next page | Two pages, enemies then pickups, each for 4 s. Shows before the first game of every launch, and from Guide on the title. |

## The player

| | Value | Where |
|---|---|---|
| Health | 5 | `Health` on the Player (set by SceneBuilder) |
| Invulnerability after a hit | 1 s | same |
| Move speed | 7 units/s | `PlayerController` |
| Acceleration | 70 units/s² | same |

## Enemies

| | Chaser | Shooter | Tank | Dasher | Splitter | Splitling |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Behaviour | Runs straight at you | Keeps about 7 units away, circles, shoots | A slow, heavy Chaser | Winds up, then charges in a straight line | A slow blob that splits in three when killed | Small, fast Chaser from a Splitter |
| Health | 3 | 2 | 12 | 3 | 6 | 1 |
| Speed | 3.5 | 3 | 1.6 | 2.5 (charge 12) | 1.8 | 4 |
| Contact damage | 1 | 1 | 2 | 1 | 1 | 1 |
| Score | 10 | 25 | 50 | 30 | 40 | 5 |
| Pickup drop chance | 8% | 15% | 50% | 12% | 20% | none |
| Data asset | `Enemy_Chaser` | `Enemy_Shooter` | `Enemy_Tank` | `Enemy_Dasher` | `Enemy_Splitter` | `Enemy_Splitling` |

The Tank uses the same code as the Chaser with its own data and a bigger body. The Shooter waits 1 s after spawning before its first shot and fires at 0.8 shots/s within 11 units.

The **Dasher** walks toward you until it's within 9 units, then stops and winds up for 0.6 s: it flashes, turns to face you and shows its path. Then it charges at 12 units/s for 0.5 s in a locked line, skids to a stop, and rests 0.8 s before the next charge. Walls end a charge early. It can't steer once it's charging, so sidestep.

The **Splitter** breaks into three **Splitlings** that scatter outward when it dies. They come from the same spawner, so the wave isn't cleared until they're dead too.

## Boss

Every fifth wave (5, 10, 15, …) is a boss wave: one boss and nothing else. A **WARNING: BOSS** banner shows when it arrives, and a boss health bar shows on the HUD while it lives.

| | Value |
|---|---|
| Health | 60, plus 50% of that for each earlier boss in the run (90 for the second, 120 for the third) |
| Speed | 1.4, keeping about 6 units from you and circling |
| Contact damage | 2 |
| Score | 500 |
| Pickup drop | Always |
| Data asset | `Enemy_Boss` |

- **Phase one:** after 1.5 s, a ring of 16 slow bullets (6 units/s, lasting 6 s) every 2.2 s, each ring turned 11.25° from the last so the gaps move.
- **Phase two (below half health):** its core turns red, rings come every 3 s instead, and it summons 2 Chasers every 6 s. From the second boss of a run on, it also fires an aimed three-way burst (30° spread, 10 units/s) every 1.6 s.

The boss settings are on the `Boss` prefab (built by SceneBuilder); how often bosses come and how they scale are on the `WaveDirector`.

## Waves

Boss waves slot in between the authored ones, so all six still play:

| Wave | Enemies | Spawn interval |
|:---:|---|:---:|
| 1 | 6 Chasers | 1.0 s |
| 2 | 8 Chasers, 2 Shooters | 0.85 s |
| 3 | 10 Chasers, 3 Shooters, 1 Tank | 0.7 s |
| 4 | 12 Chasers, 4 Shooters, 2 Tanks | 0.6 s |
| 5 | Boss | |
| 6 | 8 Chasers, 3 Shooters, 1 Tank, 3 Dashers | 0.7 s |
| 7 | 8 Chasers, 3 Shooters, 1 Tank, 3 Dashers, 2 Splitters | 0.65 s |
| 8, 9 | Wave 7, scaled up | Shorter each wave |
| 10 | Boss | |
| 11+ | Wave 7, scaled up, with a boss every fifth wave | Shorter each wave |

Waves after the last authored one repeat it with **25% more enemies per extra wave** (rounded up) and a spawn interval **10% shorter per extra wave**, never below 0.25 s. Boss waves don't count as extra waves. Wave 8 has 10 Chasers, 4 Shooters, 2 Tanks, 4 Dashers and 3 Splitters spawning every 0.59 s.

The first wave starts after 1 s, there's a 2.5 s break between waves, and spawning pauses while 20 enemies are alive. Enemies only spawn at points at least 6 units from you. Wave assets are `Wave_01`–`Wave_06`; the scaling and boss settings are on the `WaveDirector` in the scene.

## Pickups

Killed enemies sometimes drop a pickup (see drop chances above). Which one is picked by its drop weight, so Health and Bomb stay rarer than the rest. A pickup spins, starts blinking 3 s before it disappears, and lasts 10 s in total. The HUD names each pickup as you collect it.

| Pickup | Effect | Duration | Drop weight |
|---|---|:---:|:---:|
| 🟠 **Spread** | Five bullets fanned across 40°, 5 shots/s | 8 s | 1 |
| 🟢 **Rapid** | 16 shots/s with faster bullets | 8 s | 1 |
| 🟣 **Homing** | 7 shots/s; bullets turn up to 300°/s toward the nearest enemy within 8 units | 8 s | 1 |
| 🔵 **Shield** | Ignore all damage; a bubble shows around you | 6 s | 1 |
| ❤️ **Health** | Restores 1 health, up to the maximum | At once | 0.5 |
| 🟡 **Bomb** | 6 damage to every enemy in the arena and clears all enemy bullets, with a big shake and a screen flash | At once | 0.3 |

Collecting the same timed pickup again restarts its timer; a new weapon pickup replaces the current one. Active ones count down under the health bar.

## Weapons

| Asset | Used by | Fire rate | Bullets | Notes |
|---|---|:---:|:---:|---|
| `Weapon_Blaster` | Player | 8/s | 1 | Base weapon; speed 18, lifetime 1.5 s |
| `Weapon_Spread` | Spread pickup | 5/s | 5 across 40° | Speed 16, lifetime 1.2 s |
| `Weapon_Rapid` | Rapid pickup | 16/s | 1 | Speed 20, lifetime 1.2 s |
| `Weapon_Homing` | Homing pickup | 7/s | 1 | Speed 13, lifetime 1.8 s, steers toward enemies |
| `Weapon_EnemyBlaster` | Shooter | 0.8/s | 1 | Slow (9 units/s) pink bullets, lifetime 3 s |
| `Weapon_BossRing` | Boss | Set by the boss | 16 in a ring | Speed 6, lifetime 6 s |
| `Weapon_BossBurst` | Boss, phase two | Set by the boss | 3 across 30° | Speed 10, lifetime 3 s |

## Game feel

All of these are on the **Feedback** object in the scene.

| Effect | When | Setting |
|---|---|---|
| Screen shake | Player hit / death / kill | Force 0.35 / 0.9 / 0.1 (kills scale with the enemy's score: a Tank shakes 2.2× a Chaser) |
| Hit-stop (time freeze) | Player hit / death / kill | 0.08 s / 0.3 s / 0.02 s of real time |
| Particle bursts | Enemy death (in its colour), bullet impact, player hit, player death, pickup, bomb | Prefabs in `Prefabs/Effects` |
| Sound effects | Shots, hits, deaths, pickups, wave start and clear | Per-cue volume, pitch jitter and minimum gap on `SoundEffects` |
| Music | Always | 0.45 volume, ducks to 0.15 when paused, fades out on game over |

## Score and high score

Each kill adds the enemy's score value. The HUD shows your score and **BEST**, which climbs live once you pass your record. On game over the best score is saved (in PlayerPrefs) and the game over screen says **NEW BEST!** or shows the old best.
