# Overview
`ProjectileLauncherComponent` is a game component responsible for giving the entity the ability to fire projectiles of all sorts, including those that damage both enemies and players. Projectiles' starting launch can be customized, including their direction of travel, offsetting their launching position, modifying the scale/size of them. 

It is IMPORTANT to note that the projectiles are not made by the projectile launcher component, but rather by the `GameArea` and the `ProjectileFactory`, and these "pre-built" projectiles are utilised/passed through to the projectile launcher to use. This component provides the ability to launch projectiles, not create them from the ground up. 

# Usage
Attach this component to any enemy entity that should be launching projectiles. 

# Constructor
```java
ProjectileLauncherComponent(GameArea area, Entity target, Projectiles projType)
``` 
* `GameArea` The area in which the projectiles will be spawned in.
* `Entity` The target. In other words, where the projectiles are going to be headed. 
* 'Projectiles` The specific projectile to spawn.

# Methods
* `FireProjectile(Vector2 directionToFire, Vector2 offset, Vector2 scale)` fires a single projectile. 
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture

* `FireProjectileMultishot(int amount, float angleDifferences, Vector2 directionToFire, Vector2 offset, Vector2 scale)` fires multiple projectiles in one scattershot.
    - `amount`, the number of projectiles to fire in one go
    - `angleDifferences`, the angle differences, in degrees, between lasers. For example, passing in 10 means 10 degree difference in the rotation of each laser projectile.
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture

* `FireProjectileBurstFire(int burstAmount, float timeBetweenShots,
Vector2 directionToFire, Vector2 offset, Vector2 scale)` a quick burst of repeated projectile firings. Note that all projectiles will head in the same direction, even if the player has moved during the burst duration. 
    - `burstAmount`, the amount of projectiles to fire in a burst.
    - `timeBetweenShots`, the time, in seconds, between each laser fired within one burst sequence.
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture

* With all these various projectile firing methods, note that the projectiles they fire is based off of the "projType" you passed in through the constructor. 

# Example
```java
ForestGameArea area = new ForestGameArea(terrainFactory);
Entity target = new Entity();
Entity enemy = new Entity().addComponent(new ProjectileLauncherComponent(area, target, Projectiles.GHOSTGPT_LASER)); // Fire the projectile associated with GHOSTGPT_LASER

Vector2 dirToFire = new Vector2(1, 0);
Vector2 offset = new Vector2(0, 0);
Vector2 scale = new Vector2(0.5f, 0.8f);
enemy.GetComponent(ProjectileLauncherComponent.class).FireProjectile(dirToFire, offset, scale);
```
When this enemy is created, it fires a GhostGPT laser projectile to the right (with no offset), and scaled 0.5 in the width and 0.8 in the height. Note that the damage and speed of the projectile is configured within the projectile.