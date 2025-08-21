# Player ‐ Core Functionality

This page documents the design and implementation of the **core player system** that underpins side-view gameplay, including movement, gravity, collision handling, and a framework for weapons.

---

## Features
- **Movement**
  - Left/right bi-directional movement.
  - Jumping and falling influenced by gravity.
  - Smooth acceleration and deceleration for realistic feel.
  - Horizontal movement extras: dashs
  - double jump
  - crouch
  - crouch + dash = slide 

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
