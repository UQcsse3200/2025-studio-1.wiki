## Overview
Ground chase tasks control the movement and obstacle navigation for ground-based enemies (e.g., GhostGPT) in the game. These tasks use physics impulses to move enemies horizontally and trigger jumps over obstacles, making enemy pursuit more dynamic and challenging.

## Task Types
- **GPTGroundSlowChaseTask:** Slow-moving ground enemy AI. Jumps less frequently and with lower impulse.
- **GPTGroundFastChaseTask:** Fast-moving ground enemy AI. Jumps more often, with higher impulse, and may fire projectiles.

## Key Parameters
| Parameter         | Slow Chase Default | Fast Chase Default | Description                       |
|------------------|-------------------|-------------------|-----------------------------------|
| speedX           | (configurable)    | (configurable)    | Horizontal chase speed            |
| jumpImpulse      | 5.0               | 5.5               | Upward impulse for jump (× mass)  |
| jumpCooldown     | 1.2s              | 0.9s              | Minimum time between jumps        |
| obstacleCheckDist| 0.6               | 0.7               | Raycast distance to detect obstacle|

## Tuning
- **Jump Height:** Increase `jumpImpulse` for higher jumps. Lower for shorter jumps.
- **Jump Frequency:** Lower `jumpCooldown` for more frequent jumps.
- **Obstacle Detection:** Adjust `obstacleCheckDist` to change how far ahead the enemy looks for obstacles.
- **Speed:** Set `speedX` for desired chase speed.

## Example Usage
```java
new GPTGroundSlowChaseTask(player, 5, 2.0f); // Slow chase, speed 2.0
new GPTGroundFastChaseTask(player, 10, 3.5f); // Fast chase, speed 3.5
```

## Extension Notes
- For more robust grounded detection, consider adding a foot sensor or contact listener.
- To prevent ceiling collisions, add a vertical clearance raycast before jumping.
- Animation hooks (e.g., enemyJumpStarted) can be added for visual feedback.

## Related Files
- GPTGroundSlowChaseTask.java
- GPTGroundFastChaseTask.java
- PhysicsLayer.java
- ServiceLocator.java

---

