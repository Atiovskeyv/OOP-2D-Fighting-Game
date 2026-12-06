# 2.5D OOP Fighting Game (Unity / URP)

A local two-player **2.5D Fighting Game** built in **Unity 6 (`6000.4.3f1`, URP)** and **C#**, engineered with SOLID principles, decoupled interface contracts, and data-driven combat systems.

## Overview & Role

* **Project:** 2.5D fighting game featuring 3D rigged fighters, dynamic FOV camera framing, combo buffering, juggle physics, projectile combat, and 2 playable arenas (`Mezarlık`, `MoodyNight`).
* **Tech Stack:** Unity 6 (URP `17.4.0`), C#, Unity New Input System (`1.19.0`), UGUI & TextMeshPro.
* **Team Lead (4-Person Team):** Architected the core `FightingGame.*` namespaces, interface contracts (`ICharacter`, `IDamageable`, `IKeyboardBinding`), bitmask FSM, combat/juggle pipeline, and Git feature-branch integration workflow.

## Architecture & Engineering Highlights

* **SOLID & Dependency Inversion:** `MatchManager` acts as the composition root—spawning selected fighters, configuring collision layers, and injecting `IKeyboardBinding` + `ICharacter` into `Player` so controllers never reference concrete fighters or input schemes.
* **Interface Segregation:** Combat hitboxes, `Projectile`, `GrenadeProjectile`, `TargetDummy`, and `HealthBarUI` depend strictly on `IDamageable`, isolating damage handling from character movement and AI/player control.
* **Bitmask Finite State Machine:** `AbstractCharacter` uses a `[Flags]` `CharacterState` enum (`Idle`, `Move`, `Crouch`, `Jump`, `Attack`, `Block`, `Dash`, `Hit`, `Dead`) supporting concurrent overlays (e.g., `Crouch | Block`, `Jump | Attack`) and a 3-bar Special Meter with a 2-bar `Hit`-state Combo Breaker.
* **Strategy Input & Combo Buffer:** Non-`MonoBehaviour` `IKeyboardBinding` strategies (`KeyboardBindingWasd`, `KeyboardBindingArrows`) wrap Unity's New Input System with single-frame press latches and simultaneous Ultimate chord detection (`Q+E` / `Numpad 5+6`), feeding a `0.5s` longest-suffix combo matcher (`PPP`, `PPK`, `PPS`, `PP`).
* **Physics, Projectiles & Camera Math:** `CharacterController` ground/crouch-height/dash movement with reduced-gravity (`0.3x`) airborne juggles and knockdown recovery; ballistic `GrenadeProjectile` launch vectors with `Physics.OverlapSphere` distance-falloff AoE; FOV-driven midpoint camera zoom and bounds clamping in `CameraFollow`.
* **Animation Sync & Data-Driven Design:** Pre-hashed, introspected `Animator` parameters drive signed locomotion Blend Trees and `"Right Side Layer"` stance mirroring, while `CharacterAnimationRelay` (Adapter Pattern) forwards hit/end frames with a `1.0s` fail-safe; fighter stats live in `CharacterData` `ScriptableObject` assets alongside custom Editor HUD generators (`Assets/Editor/`).

## Core Architecture Diagram

```mermaid
classDiagram
    direction LR

    class IKeyboardBinding {
        <<interface>>
    }
    class ICharacter {
        <<interface>>
    }
    class IDamageable {
        <<interface>>
    }
    class CharacterData {
        <<ScriptableObject>>
    }
    class AbstractCharacter {
        <<abstract>>
    }

    KeyboardBindingWasd ..|> IKeyboardBinding
    KeyboardBindingArrows ..|> IKeyboardBinding
    AbstractCharacter ..|> ICharacter
    AbstractCharacter ..|> IDamageable
    TargetDummy ..|> IDamageable

    SoldierBoy --|> AbstractCharacter
    Guts --|> AbstractCharacter
    Omniman --|> AbstractCharacter
    Wesker --|> AbstractCharacter
    LaraCroft --|> AbstractCharacter
    GrenadeProjectile --|> Projectile

    MatchManager --> GameManager : reads selection
    MatchManager --> Player : injects bindings
    MatchManager --> HealthBarUI : binds target
    Player --> IKeyboardBinding : polls input
    Player --> ICharacter : triggers actions
    AbstractCharacter --> CharacterData : reads stats
    AbstractCharacter --> IDamageable : melee hits
    AbstractCharacter --> Projectile : spawns ranged
    CharacterAnimationRelay --> AbstractCharacter : relays events
    Projectile --> IDamageable : impact damage
    HealthBarUI --> IDamageable : tracks HP
```

## Key Scripts

| Script | Exact Path | Responsibility |
| :--- | :--- | :--- |
| `AbstractCharacter.cs` | `Assets/_Project/Scripts/Character/AbstractCharacter.cs` | `[Flags]` FSM, combo input buffer, juggle/knockdown physics, 3-bar Special Meter, hitboxes, and Animator sync. |
| `ICharacter.cs` | `Assets/_Project/Scripts/Core/ICharacter.cs` | Fighter action and combat-state contract consumed by `Player` and HUD. |
| `IDamageable.cs` | `Assets/_Project/Scripts/Core/IDamageable.cs` | Segregated damage contract decoupling hitboxes, projectiles, `TargetDummy`, and `HealthBarUI`. |
| `Player.cs` | `Assets/_Project/Scripts/Player/Player.cs` | Thin DIP controller bridging injected `IKeyboardBinding` inputs to `ICharacter` actions. |
| `MatchManager.cs` | `Assets/_Project/Scripts/Match/MatchManager.cs` | Composition root handling prefab spawning, layer setup, dependency injection, camera bounds, and match timer/KO flow. |
| `CameraFollow.cs` | `Assets/_Project/Scripts/Core/CameraFollow.cs` | Dynamic 2.5D two-fighter midpoint camera with FOV depth framing, close-combat floor, and stage clamping. |

## Quick Start

* Open `Assets/Scenes/MainMenu.unity` and enter Play Mode so `GameManager` persists map and fighter selections into the arena.
* **P1 Controls (`WASD`):** Move `A/D`, Jump `W`, Crouch `S`, Punch `J`, Kick `K`, Shoot `U`, Block `L`, Dash `L-Shift`, Skills `Q` / `E` / `Q+E`.
* **P2 Controls (`Arrows`):** Move `←/→`, Jump `↑`, Crouch `↓`, Punch `Num1`, Kick `Num2`, Shoot `Num3`, Block `Num4`, Dash `Num0`, Skills `Num5` / `Num6` / `Num5+6`.
