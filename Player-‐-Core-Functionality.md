# Player ‐ Core Functionality

---
## Overview
The **core player system** is a core part of the ECS architecture and underpins our side-view gameplay. It encapsulates the player movement and abilities of walking/sprinting, dashing, crouching, along with stamina, basic combat (attack), gravity and collision handling. 

Input is mapped to events by **KeyboardPlayerInputComponent**, while **PlayerActions** utilises Box2D impulses for abilities, enforcing cooldowns/stamina costs and emitting animation/UI events (jump, fall, walkAnimate, etc.).**PlayerAnimationController** listens to those events and swaps sprite animations via AnimationRenderComponent.

---
## Keybinds
  - A and D to move left and right
  - Space to jump and double space for double jump
  - S to crouch or fall through platforms
  - E to pick up items
  - Left click to use items
  - Shift to sprint (uses stamina)
  - Double press horizontal directions to dash
--

## Features
- **Movement**
  - Left/right bi-directional movement.
  - Jumping and falling influenced by gravity.
  - Horizontal movement extras: dashs
  - Double jump
  - Crouch
  - Crouch + dash = slide 

## [Animation](https://github.com/UQcsse3200/2025-studio-1/wiki/Player-Animation)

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
