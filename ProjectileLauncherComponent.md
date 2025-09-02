# Overview
`ProjectileLauncherComponent` is a game component responsible for giving the entity the ability to fire projectiles that can damage the player (could reconfigure to have different projectile types other than just enemy ones). Projectiles can be customized, including which textures to use, offsetting their launching position, modifying the scale/size of them, and how much damage they do and speed they move at using 'BaseProjectileConfig' instances. 

# Usage
Attach this component to any enemy entity that should be launching projectiles at the player (and deal damage to it)

# Constructor
```java
ProjectileLauncherComponent(ForestGameArea area, Entity target)
``` 
* `ForestGameArea` The area in which the projectiles will be spawned in.
* `Entity` The target. In other words, where the projectiles are going to be headed. 

# Methods
* `FireProjectile(String texturePath, Vector2 directionToFire, Vector2 offset, Vector2 scale, BaseProjectileConfig config)` fires a single projectile. 
    - `texturePath`, the path to the texture that the projectile will use
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture
    - `config`, The configuration class containing the projectile's actual speed, damage, etc.

* `FireProjectileMultishot(String texturePath, int amount, float angleDifferences,
Vector2 directionToFire, Vector2 offset, Vector2 scale, BaseProjectileConfig config)` fires multiple projectiles, classified as enemy projectiles, at once
    - `texturePath`, the path to the texture that the projectile will use
    - `amount`, the number of projectiles to fire in one go
    - `angleDifferences`, the angle differences, in degrees, between lasers. For example, passing in 10 means 10 degree difference in the rotation of each laser projectile.
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture
    - `config`, The configuration class containing the projectile's actual speed, damage, etc.

* `FireProjectileBurstFire(String texturePath, int burstAmount, float timeBetweenShots,
Vector2 directionToFire, Vector2 offset, Vector2 scale, BaseProjectileConfig config)` a quick burst of repeated projectile firings. Note that all projectiles will head in the same direction, even if the player has moved during the burst duration. 
    - `texturePath`, the path to the texture that the projectile will use
    - `burstAmount`, the amount of projectiles to fire in a burst.
    - `timeBetweenShots`, the time, in seconds, between each laser fired within one burst sequence.
    - `directionToFire`, the direction towards which the projectile will be heading
    - `offset`, an offset of where the projectile will get launch. Offset from the centre of the enemy
    - `scale`, the size of the projectile's texture
    - `config`, The configuration class containing the projectile's actual speed, damage, etc.

# Example
```java
ForestGameArea area = new ForestGameArea(terrainFactory);
Entity target = new Entity();
Entity enemy = new Entity().addComponent(new ProjectileLauncherComponent(area, target));

Vector2 dirToFire = new Vector2(1, 0);
Vector2 offset = new Vector2(0, 0);
Vector2 scale = new Vector2(0.5f, 0.8f);
enemy.GetComponent(ProjectileLauncherComponent.class).FireProjectile("images/laser.png", dirToFire, offset, scale, ProjectileConfig.laser);
```
When this enemy is created, it fires a projectile to the right (with no offset), and scaled 0.5 in the width and 0.8 in the height, with the damage and speed matching that of the laser projectile configuration.