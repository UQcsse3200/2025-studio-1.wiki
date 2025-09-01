# Particle Spawner Component
`DeathParticleSpawnerComponent` is a component designed to spawn a particle effect (such as an explosion) when an entity (typically an enemy) dies. It manages the creation, animation, and disposal of the particle effect entity, ensuring that the effect plays once and is then cleaned up automatically.

# Key Features
* Spawns Particle Effects on Death
  * When the parent entity dies, this component spawns a new entity with an animation (e.g., explosion) at the same location.
* One-Shot Animation and Disposal
  * The spawned particle entity uses an internal `OneShotDisposeComponent` to automatically dispose of itself after its animation finishes, preventing memory leaks and keeping the game world clean.
* Safe Disposal
  * Both the parent entity and the particle entity are disposed of using `Gdx.app.postRunnable` to avoid nested iteration issues during the game loop.
* Error Handling
  * If spawning the particle effect fails, the component logs an error for debugging.

# Usage
Attach this component to any entity that should spawn a death particle effect when it is destroyed.
## Example
```java
entity.addComponent(new DeathParticleSpawnerComponent("explosion_1", ...));
```

The string parameter (e.g., "explosion_1") specifies the animation or atlas to use for the particle effect.

# Internal Classes
`OneShotDisposeComponent` A private component that checks if the animation has finished and disposes of the entity after the animation completes.

# Typical Workflow
1. The parent entity dies (e.g., enemy is killed).
2. DeathParticleSpawnerComponent spawns a new entity with the specified animation at the parent's location.
3. The animation plays once.
4. OneShotDisposeComponent detects when the animation is finished and disposes of the particle entity.

# Related Files
* Animation assets (e.g., explosion_1.atlas, explosion_1.png)
* Entities that use this component (typically enemies or destructible objects)