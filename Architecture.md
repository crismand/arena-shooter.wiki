# 🧩 Architecture

How the code is organised and how the pieces talk to each other. For a class-by-class walkthrough, the code itself is commented throughout.

## Assemblies

All game code is in `Assets/_Project/Scripts`. Each folder is its own assembly (`.asmdef`), so the compiler enforces which systems may use which.

```mermaid
flowchart TD
    Player[AS.Player<br/>movement, aim] --> Combat
    Player --> Core
    Pickups[AS.Pickups<br/>power-ups, drops] --> Combat
    Pickups --> Core
    Waves[AS.Waves<br/>wave timing] --> Enemies
    Waves --> Core
    Feedback[AS.Feedback<br/>shake, FX, audio] --> Core
    UI[AS.UI<br/>HUD, menus] --> Core
    Enemies[AS.Enemies<br/>enemy AI, spawning] --> Combat
    Enemies --> Core
    Combat[AS.Combat<br/>weapons, damage] --> Core
    Core[AS.Core<br/>input, events, arenas, state, pooling, high score]
    Agents[AS.Agents<br/>ML agent, Watch AI] -.-> Player
    Agents -.-> Combat
    Agents -.-> Core
```

Arrows point toward more general code. **AS.Core** knows nothing about the game's content. Systems side by side (Player and UI, Feedback and Enemies) never reference each other; they communicate through events. The Editor tools and the two test assemblies reference everything and never ship in a build.

**AS.Agents** (dotted) is the only assembly that references ML-Agents and Inference Engine, and no game assembly references it; an EditMode test enforces both. It plugs into the game from outside: `ArenaAgent` drives the player through `AgentInput`, and `WatchMode` swaps the player's input source when the game enters `Watching`. See [ML Agent](ML-Agent).

## Events

An `AS.Core.EventChannel` is a type-keyed publish/subscribe hub. A system publishes a small readonly struct; every subscriber to that type is called immediately. Listeners subscribe in `OnEnable` and unsubscribe in `OnDisable`, except for `ArenaReset`: the dead player, the stopped wave director and pooled objects can be inactive when it arrives, so its listeners subscribe in `Awake` and unsubscribe in `OnDestroy`.

There are two levels of channel:

- **Arena channels.** An `Arena` component sits on the root of each playable arena and owns a channel. The player, spawner, wave director and pickup dropper live under it, and so do the enemies, bullets and pickups they pool. Each finds its channel in `Awake` with `Arena.EventsFor(this)`, which walks up the hierarchy and falls back to the global channel outside any arena.
- **The global channel**, `EventBus.Global` (the static `EventBus` methods use it). The game manager and state machine publish here, and the HUD, menus, effects, music and game manager listen here.

An arena with **Forward To Global** on (the default) republishes every event on the global channel after its own listeners run, so the HUD and effects hear the arena on screen. Turning it off gives an arena nobody watches, such as an extra training arena: its events never reach the score, sounds or HUD, and two arenas never hear each other.

```mermaid
flowchart LR
    subgraph Arena
        Player & Enemies & Bullets & Pickups & Waves[WaveDirector] --> AC((Arena channel))
        AC --> Dropper[PickupDropper] & WaveStop[WaveDirector<br/>stops on PlayerDied]
    end
    AC -- forward --> G((Global channel))
    GM[GameManager<br/>GameStateMachine] --> G
    G --> UI[HUD, menus] & FX[Shake, hit-stop,<br/>particles, sound, music] & GM
```

The tables below list every event. Arena events are heard on the global channel too when the arena forwards.

| Event | Carries | Published by | Heard by |
|---|---|---|---|
| `GameStateChanged` | Previous, Current | GameStateMachine (global) | TitleScreen, PauseMenu, SettingsMenu, GameOverScreen, WatchOverlay, WatchMode, HitStop, MusicPlayer |
| `PlayerHealthChanged` | Current, Max | PlayerController | HUD |
| `PlayerDamaged` | Position | PlayerController | ScreenShake, HitStop, ParticleEffects, SoundEffects |
| `PlayerDied` | Position | PlayerController | WaveDirector (arena), GameManager, ScreenShake, HitStop, ParticleEffects, SoundEffects |
| `EnemyDamaged` | Position | EnemyBase | SoundEffects |
| `EnemyKilled` | ScoreValue, Position, DropChance, Color | EnemyBase | PickupDropper (arena), GameManager, ScreenShake, HitStop, ParticleEffects, SoundEffects |
| `ShotFired` | Position, ByPlayer | PlayerController, Shooter | SoundEffects |
| `ProjectileImpact` | Position | Projectile | ParticleEffects |
| `PickupCollected` | Position, Color | Pickup | ParticleEffects, SoundEffects |
| `PowerUpActivated` | Label, Duration | PowerUpReceiver | HUD |
| `ScoreChanged` | Score | GameManager (global) | HUD, GameOverScreen |
| `HighScoreChanged` | HighScore, IsNewRecord | GameManager (global) | HUD, TitleScreen, GameOverScreen |
| `WaveStarted` | Number, EnemyCount | WaveDirector | HUD, GameOverScreen, SoundEffects |
| `WaveCleared` | Number | WaveDirector | HUD, SoundEffects |
| `ArenaReset` | Nothing | Arena (`ResetArena`, called by `GameManager.Restart`) | PlayerController, PowerUpReceiver, Weapon, EnemySpawner, PickupDropper, WaveDirector (all arena), HUD, GameOverScreen, CameraSnap |

Within one GameObject, components use plain C# events instead (for example `Health.Damaged` and `Health.Died`), and the owning component turns them into bus events for the rest of the game.

### Example: getting hit

```mermaid
sequenceDiagram
    participant C as Chaser (EnemyBase)
    participant H as Player Health
    participant P as PlayerController
    participant B as Arena channel → global
    C->>H: TakeDamage (on contact)
    H->>P: Damaged
    P->>B: PlayerHealthChanged
    P->>B: PlayerDamaged
    B-->>HUD: update health bar
    B-->>ScreenShake: camera impulse
    B-->>HitStop: freeze 0.08 s
    B-->>ParticleEffects: red burst
    B-->>SoundEffects: hurt sound
```

## Patterns worth knowing

| Pattern | Where | Why |
|---|---|---|
| **ScriptableObjects as data** | `WeaponData`, `EnemyData`, `WaveDefinition`, `PowerUp`, `InputReader` | Tuning lives in assets, not code. A Tank is a Chaser with different data. |
| **Template Method** | `EnemyBase` → `Chaser`, `Shooter` | The base runs steering, contact damage and death; subclasses only answer "where do I want to go?" |
| **Polymorphic assets** | `PowerUp` → `WeaponPowerUp`, `ShieldPowerUp` | A pickup calls `Apply` without knowing which power-up it holds. |
| **Object pooling** | `PrefabPool<T>` for bullets, enemies, pickups, particle bursts | No `Instantiate`/`Destroy` churn during play. Items are moved before they're activated. |
| **Input wrapper** | `InputReader` | The only class that touches the Input System. Gameplay reads plain values. |
| **Input seam** | `IPlayerInput` → `HumanPlayerInput`, `AgentInput` | `PlayerController` and `PlayerAim` read move, aim direction and fire from whatever `IPlayerInput` is on the player, so the agent drives it the same way a person does. Mouse-to-world aiming and twin-stick auto-fire live in `HumanPlayerInput`. |
| **In-place reset** | `Arena.ResetArena()` → `ArenaReset` | Restart puts the run back without reloading the scene: each system resets its own part, pools return everything with `PrefabPool.ReleaseAll()`, and `CameraSnap` cuts the camera to the player instead of gliding. Without an arena set, `GameManager.Restart()` still reloads. |
| **State machine** | `GameStateMachine` (Boot, Title, Playing, Watching, Paused, GameOver) | Every change is broadcast, so menus and systems react without polling. |
| **Scaled vs unscaled time** | `HitStop`, `SoundEffects`, `MusicPlayer` | Pause and hit-stop set `Time.timeScale`; timers that must keep running use unscaled time. |

> [!IMPORTANT]
> Read input in `Update`, apply physics in `FixedUpdate`. `PlayerController` stores the move input in `Update` and uses it in `FixedUpdate`. Reading the Input System inside `FixedUpdate` returned zero on CI's Linux editor while the key was held.

## The scene is generated

`Assets/_Project/Editor/SceneBuilder.cs` builds `Arena.unity` from scratch: the arena, player, camera, spawner, wave director, pickup dropper, feedback systems and UI. It also creates the prefabs, placeholder sprites and sounds (`PlaceholderAudio.cs`), the audio mixer, physics layers and the collision matrix.

| Kind of thing | On rebuild |
|---|---|
| Data assets (weapons, enemies, waves, power-ups) | **Kept** if they exist; created with starting values if missing |
| Placeholder sprites and sounds | **Kept** if the file exists, so you can drop real art or audio in at the same path |
| Scene, prefabs, effect prefabs, values on scene objects | **Regenerated** every run |

### Physics layers

| Layer | Collides with |
|---|---|
| Player | Wall, Enemy, EnemyShot, Pickup |
| Enemy | Enemy, Wall, PlayerShot |
| PlayerShot / EnemyShot | Wall (and Enemy / Player respectively) |
| Pickup | Player |

Nothing else collides, so bullets never hit their owner and pickups ignore enemies, with no code checks.
