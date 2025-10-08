## Overview

This page documents two interactive environmental hazards implemented in the game: **Breakable Platforms** and **Spikes**. Both features add dynamic gameplay challenges in various rooms like Security, Research, and Tunnel.

- **Breakable Platforms** shake and collapse when the player stands on them, then respawn after 5 seconds.
- **Spikes** are static traps that damage the player upon contact.

---

## Breakable Platforms

### Feature Description

When a player stands on a breakable platform, it triggers a sequence where the platform shakes, fades, disappears allowing the player to fall through, and then respawns after 5 seconds.

### Interaction

- Automatically activated by player collision from above (no input required).
- Visual feedback includes shaking and fading effects prior to disappearance.

### Implementation Details

- Managed by `BreakablePlatformComponent` attached to platform entities.
- Lifecycle phases: shake → fade (disable physics) → disappear → respawn.
- Uses `TextureRenderComponent` for fade animation.
- Physics toggling enables/disables player collision.

### Code Snippet
```
private void onCollision(Fixture platformFixture, Fixture otherFixture) {
Object data = otherFixture.getBody().getUserData();
Entity other = (data instanceof BodyUserData userData) ? userData.entity : null;

if (!triggered && other != null && other.getComponent(InventoryComponent.class) != null) {
float playerY = other.getPosition().y;
float platformY = entity.getPosition().y;
if (playerY > platformY + 0.2f) {
triggered = true;
Timer.schedule(new Timer.Task() {
@Override
public void run() {
shake();
}
}, shakeDelay);
}
}
}
```

*Additional shake, fade, and respawn methods handle the rest of the platform lifecycle.*

### Testing

- `BreakablePlatformComponentTest` mocks timers to simulate the lifecycle.
- Confirms no retriggering during animations.
- Verifies physics activation state and visual alpha changes.

### Manual Testing

1. Step onto the breakable platform.
2. Observe shake and fade effect.
3. Confirm platform disappears and allows falling.
4. Wait 5 seconds; verify platform respawns.

---

## Spikes

### Feature Description

Spikes are static hazards that deal damage upon player contact and are found in Tunnel and Security rooms.

### Interaction

- Static obstacles, no player inputs needed.
- Deal damage automatically on touch.

### Implementation Details

Created with the following factory method:
```
public static Entity createSpikes2() {
return new Entity()
.addComponent(new TextureRenderComponent("foreg_sprites/extras/Spikes2.png"))
.addComponent(new PhysicsComponent())
.addComponent(new ColliderComponent())
.addComponent(new HitboxComponent().setLayer(PhysicsLayer.OBSTACLE))
.addComponent(new TouchAttackComponent(PhysicsLayer.PLAYER, 10f))
.addComponent(new WeaponsStatsComponent(30));
}
```

The spikes use the ```TouchAttackComponent(...)``` which attacks the player as well as applies knockback in the opposite direction upon which the player fell. This component also requires the ```WeaponStatsComponent(30)``` which registers the amount of damage the spikes do.

### Manual Testing

1. Move the player onto spikes.
2. Verify damage is applied.
3. Confirm spikes remain active across multiple contacts.

There is already extensive unit testing for the components added to the spike. For example, in:

```TouchAttackComponentTest.java```.

---

## Diagrams

### UML Diagram

<img width="534" height="661" alt="BreakablePlatformComponent UML diagram" src="https://github.com/user-attachments/assets/596add28-e5af-48a1-9614-8db6639738e0" />

### Sequence Diagram

This sequence diagram outlines what happens when a player steps on a breakable platform:

<img width="534" height="661" alt="BreakablePlatformComponent sequence diagram" src="https://github.com/user-attachments/assets/f3608376-05d8-4b10-9ff1-b060f981f59d" />
