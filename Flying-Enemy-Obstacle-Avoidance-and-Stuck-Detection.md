# Overview
The new feature that helps flying enemies (e.g., Deepspin) with obstacle detection and avoidance is in the `GPTFastChaseTask component`. Whenever the player is visible to the enemy but part of the hitbox of the enemy is stuck in an obstacle, this feature allows the enemy to make decisions based on which directions are blocked. It utilizes raycast detection to identify obstacles and automatically adjusts the enemy’s path to avoid being stuck.

# Usage
`GPTFastChaseTask` is added as a component to the flying enemies. This will be handled automatically by the component when attached. No additional setup is required for the feature to work.

Note: No constructor changes are needed for this feature since the component was created before; the obstacle detection logic was added to the existing update flow.

# Methods
## Public
```java
public boolean checkIfStuck()
```
This function in `MovementTask` component was modified to return `true` or `false` and assists `GPTFastChaseTask` component with identifying if the flying enemies are stuck at one spot for too long.

## Private Helpers
```java
private boolean hasObstacleLeft(Vector2 currentPos)
```
Detects obstacles to the left of the current position using raycasts.

```java
private boolean hasObstacleRight(Vector2 currentPos)
```
Detects obstacles to the right of the current position using raycasts.

```java
private boolean hasObstacleUp(Vector2 currentPos)
```
Detects obstacles above the current position using raycasts.

```java
private boolean hasObstacleDown(Vector2 currentPos)
```
Detects obstacles below the current position using raycasts.

```java
private boolean avoidedObstacles()
```
Checks whether the enemy has successfully avoided the obstacle by reaching the offset position.

```java
private Vector2 getOffsetPosition(Vector2 currentPos, Vector2 targetPos,
                                      boolean up, boolean down, boolean left, boolean right)
```
Computes an offset position when stuck, to steer the enemy around obstacles while still moving roughly toward the player.
Parameters:
- currentPos: Enemy's current position
- targetPos: Player's position
- up: True if obstacle detected above
- down: True if obstacle detected below
- left: True if obstacle detected left
- right: True if obstacle detected right

## Update Loop
The `update()` method ensures the ...:
```java
@Override
public void update()
```
This overriding update function will automatically runs every tick. It checks the condition of the flying enemies in the following order:
- If the enemy was previously stuck and is still in the process of moving away from obstacles, continue moving toward the offset position.
- If the enemy just got stuck, compute a new offset position based on nearby obstacles.
- Otherwise, if the enemy is not stuck, move directly toward the player.

# Design Notes
- This feature is only applied to flying enemies in `GPTFastChaseTask` (e.g., Deepspin).
- Obstacle detection uses raycasts in four directions (up, down, left, right) relative to the enemy’s current position.

# Example
Before feature: Flying enemies sometimes got stuck on obstacles while chasing the player, creating unfair scenarios or completely freezing enemy behavior.
After feature: Enemies detect nearby obstacles and automatically offset their path to continue chasing the player without getting stuck.

## Scenario 1
### Before: Stuck

https://github.com/user-attachments/assets/29db34b1-102b-4a5f-84a3-54c422e5fe58

### After

https://github.com/user-attachments/assets/21ea7728-6fad-4a97-871a-607e1b6d9297

## Scenario 2
### Before: Stuck

https://github.com/user-attachments/assets/cfde44b1-4c21-4806-8814-7cbb0c216ebe

### After

https://github.com/user-attachments/assets/5fa8bef6-9bec-41ba-b121-77643c7c5856

