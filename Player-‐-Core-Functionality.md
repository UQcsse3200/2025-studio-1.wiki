# Player ‐ Core Functionality

---
## Overview
The **core player system** is a vital part of the ECS architecture and underpins our side-view gameplay. It encapsulates the player movement and abilities of walking/sprinting, dashing, crouching, along with stamina, basic combat (attack), gravity and collision handling. 

Input is mapped to events by **KeyboardPlayerInputComponent**, while **PlayerActions** utilises Box2D impulses for abilities, enforcing cooldowns/stamina costs and emitting animation/UI events (jump, fall, walkAnimate, etc). **PlayerAnimationController** listens to those events and swaps sprite animations via AnimationRenderComponent.

---

## Component and functionality breakdown

### PlayerActions
**Core Movement & Abilities**
- Impulse-based walk/sprint (bi-directional).
- Jump + double-jump (ground jump cooldown; air jump costs stamina).
- Dash (short duration + cooldown; costs stamina).
- Crouch/slide (crouch must be grounded; crouch + dash → slide).
- Combat: `attack()` melee in range; `shoot()` fires projectiles.

### KeyboardPlayerInputComponent
**Keybinds → Events**
- `A/D` → `walk(dir)`
- `S` → `crouchAttempt` / `crouchStop`
- `Space` → `jumpAttempt`
- `Shift` → `sprintStart` / `sprintStop`
- Double-press `A` or `D` → `dashAttempt`
- Left click → `attack`

### StaminaComponent
The **StaminaComponent** centralises player stamina on the entity. It utilises a timed tick to drain the stamina when sprinting, dashing or double jumping. Otherwise, slowly regenerating back to full stamina (100). PlayerActions gives it a live state each frame (setMoving/ setSprinting/ setDashing/ setGrounded) and uses trySpend(amount) for one-off costs like dash and air-jump. Furthermore, debug mode setInfiniteStamina(true) pins stamina at max for testing purposes.

### Animation
See **[Player Animation](https://github.com/UQcsse3200/2025-studio-1/wiki/Player-Animation)**

## Testing
See **[Testing](https://github.com/UQcsse3200/2025-studio-1/wiki/Team%E2%80%904-Testing-Plan)**

---

## Tuning Constants
- **PlayerActions:** max speed, jump impulse, dash speed/duration, cooldowns.
- **StaminaComponent:** max, drain/regen rates, tick interval.

## Player UML
Keyboard input sends events to PlayerActions. PlayerActions applies physics, checks/consumes stamina, and emits animation events to PlayerAnimationController. (Entity→Component composition omitted for clarity.) Dashed arrows = event dependency.

<img width="291" height="698" alt="player2" src="https://github.com/user-attachments/assets/b0dc4f8d-44c7-45be-bded-1e7a48d88b3c" />



