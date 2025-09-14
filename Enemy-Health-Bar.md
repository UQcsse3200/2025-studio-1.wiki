# Overview
The `EnemyHealthDisplay` component renders a health bar above each enemy entity. It visually represents the enemy’s current health relative to its maximum health, updating dynamically as the enemy takes damage.
This feature helps players make more strategic decisions by showing how much health an enemy has left in real time.
The health bar is drawn on the game’s `Stage`, positioned above the enemy sprite, and automatically follows the enemy as it moves.

# Usage
Attach an `EnemyHealthDisplay` to an enemy Entity during its creation (e.g., inside `NPCFactory`).
You can specify a vertical offset to control how high above the enemy’s head the health bar is rendered.
If no offset is provided, the default is `0.6f`.

# Constructor
```java
EnemyHealthDisplay()
```
Creates a health display with the default vertical offset (`0.6f`).

```java
EnemyHealthDisplay(float offsetY)
```
Creates a health display with a custom vertical offset.
* offsetY: vertical distance (in world units) above the enemy sprite.

# Methods
## Public
```java
public void updateEnemyHealthUI(int health)
```
Updates the health bar’s value and refreshes the stored `currentHealth`.

```java
public void dispose()
```
Removes the health bar from the stage when the entity is destroyed (prevents lingering UI elements).

```java
public int getMaxHealth() { return maxHealth; }

public int getCurrentHealth() {
    return currentHealth;
}
```
Getter methods, primarily for testing.

## Private Helpers
```java
private Drawable makeColorDrawable(Color color)
```
Creates a drawable from a solid 1×1 pixel texture.

```java
private ProgressBar.ProgressBarStyle makeBarStyle(Color fill, float barHeight)
```
Builds a simple horizontal progress bar style with a colored fill and dark background.

## Update Loop
The `update()` method ensures the health bar stays positioned above the enemy’s head each frame:
```java
@Override
public void update() {
    if (healthBar == null || entity == null) {
        logger.debug("HealthBar or Enemy is null");
        return;
    }
    Vector2 pos = entity.getPosition();

    healthBar.setPosition(
        (pos.x + 0.2f) * 129.4814725781657f,
        (pos.y - 3f + offsetY) * 135.3720388672149f
    );
}
```

The scaling constants (`129.48f`, `135.37f`) were calculated manually and experimentally, based on min/max coordinates of the stage vs world space, to align positions correctly.

# Design Notes
* Health bar rendering is based on LibGDX’s `ProgressBar`.
* Colors and dimensions are defined via constants (`BAR_WIDTH`, `BAR_HEIGHT`, `COLOR_BG`, `COLOR_HEALTH`).
* The component extends Component, which allows it to:
    * Listen to events (`updateHealth`) for live UI updates.
    * Sync position with the enemy entity every frame.
* Implementation inspired by `PlayerStatsDisplay`.

# Example
Here’s how an enemy entity might look when created with a health bar:
```java
Entity enemy = new Entity();
enemy
      .addComponent(new CombatStatsComponent(100))
      .addComponent(new EnemyHealthDisplay(1f));
```