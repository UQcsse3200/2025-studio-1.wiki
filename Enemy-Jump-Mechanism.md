## Overview
The enemy jump feature allows ground-based enemies to dynamically jump over obstacles while chasing the player. This makes enemy movement more realistic and challenging, preventing them from getting stuck behind crates, barriers, or other low terrain features. The jump logic is integrated into the AI chase tasks for ground enemies, such as GhostGPT.

## How It Works
- **Obstacle Detection:** The enemy uses a forward raycast to detect obstacles directly ahead on the ground.
- **Jump Trigger:** If an obstacle is detected, the enemy checks if it is grounded (not already jumping or falling) and if a cooldown period has passed since the last jump.
- **Jump Execution:** When conditions are met, the enemy applies a vertical physics impulse to its body, causing it to jump over the obstacle.
- **Parameters:** Jump height, cooldown, and detection distance are configurable for different enemy types and difficulty levels.

## Gameplay Impact
- Enemies can pursue the player across more complex terrain, making kiting and blocking less effective.
- Players must use taller or multiple obstacles to reliably block ground enemies.
- Jumping enemies add variety and unpredictability to encounters.

## Configuration
- **jumpImpulse:** Controls how high the enemy jumps (higher value = higher jump).
- **jumpCooldown:** Minimum time between jumps to prevent spamming.
- **obstacleCheckDistance:** How far ahead the enemy looks for obstacles.
- These parameters can be tuned in the chase task classes (e.g., GPTGroundSlowChaseTask, GPTGroundFastChaseTask).

## Example
A GhostGPT enemy is chasing the player. When it encounters a crate, it waits for the cooldown, checks if it is grounded, and then jumps over the crate to continue the chase.

## Related Files
- GPTGroundSlowChaseTask.java
- GPTGroundFastChaseTask.java
- PhysicsLayer.java
- ServiceLocator.java

## Future Improvements
- Add animation and sound effects for enemy jumps.
- Use more advanced grounded detection (e.g., foot sensors).
- Allow enemies to jump over multi-tile obstacles or avoid jumping if blocked above.

---
For more details on ground enemy types and chase tasks, see:
- [Ground-Enemy-Type](Ground-Enemy-Type)
- [Ground-Chase-Task](Ground-Chase-Task)

