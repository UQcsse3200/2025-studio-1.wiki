## Overview
Ground enemies are a class of hostile entities that interact with the game world using physics-based movement. Unlike flying or floating enemies, ground enemies are subject to gravity and must navigate terrain obstacles to pursue the player. This design adds strategic depth, requiring players to use terrain for defense and positioning.

## Gameplay Role
- Ground enemies chase the player along accessible floor paths.
- They are blocked by obstacles but can jump over low barriers using their AI.
- Players can use crates, walls, and other terrain features to slow or redirect ground enemies.
- Ground enemies are affected by gravity and collisions, making their movement more predictable and realistic.

## Features
- **Physics-Based Movement:** Uses Box2D for gravity and collision.
- **Obstacle Navigation:** Detects obstacles ahead and jumps over them.
- **Difficulty Scaling:** Health and attack scale with level progression.
- **Chase AI:** Implements slow and fast chase behaviors for varied challenge.

## Example
A GhostGPT ground enemy pursues the player, jumping over crates and barriers to reach them. Fast variants may also fire projectiles while chasing.

## Related Files
- GPTGroundSlowChaseTask.java
- GPTGroundFastChaseTask.java
- NPCFactory.java
- GameArea.java

---
For technical details and configuration, see [Ground-Chase-Task](Ground-Chase-Task).

