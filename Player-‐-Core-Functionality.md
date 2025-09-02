# Player ‐ Core Functionality

---
## Overview
The **core player system** is a vital part of the ECS architecture and underpins our side-view gameplay. It encapsulates the player movement and abilities of walking/sprinting, dashing, crouching, along with stamina, basic combat (attack), gravity and collision handling. 

Input is mapped to events by **KeyboardPlayerInputComponent**, while **PlayerActions** utilises Box2D impulses for abilities, enforcing cooldowns/stamina costs and emitting animation/UI events (jump, fall, walkAnimate, etc). **PlayerAnimationController** listens to those events and swaps sprite animations via AnimationRenderComponent.

## Component and functionality breakdown

### PlayerActions
- **Core Movement of the Player**
 - Impulse-based walk/sprint with left/right bi-directional movement.
 - Jump + double-jump (ground jump cooldown; air jump costs stamina).
 - Dash (short duration + cooldown; costs stamina).
 - Crouch/slide (crouch must be grounded; crouch + dash → slide).
 - Stamina: drains while sprinting; regen after delay; emits UI updates.
 - Combat: attack() melee in range; shoot() fires projectiles.

### KeyboardPlayerInputComponent
Maps keys to events with no gameplay logic. Input --> Events.
- **Keybinds**
 - A/D --> walk(dir).
 - Space --> jumpAttempt.
 - Shift --> sprintStart/Stop.
 - S --> crouchAttempt/Stop.
 - Double-press A or D --> dashAttempt.
 - Left click --> attack.

### [Animation](https://github.com/UQcsse3200/2025-studio-1/wiki/Player-Animation)
Animation listens to player events and drives `AnimationRenderComponent`.

- **Weapons Framework**
  - Abstract weapon class for handling different weapon types.
  - Placeholder shooting mechanic (basic projectile firing).
- **Collision System Extensions**
  - Player–platform collision.
  - Player–weapon/projectile collision hooks.
- **Integration**
  - Works alongside HUD/UI (#2) for displaying player status.
  - Extensible to map/platform elements (#15).
- **Platforms**
  - Support for one-way platforms (can jump through from below).
  - Collision handling to prevent clipping or falling through unintended areas.

---

## Design Decisions
---

## Future Improvements
