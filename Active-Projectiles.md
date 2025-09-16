# Overview
`ActiveProjectile` is an extension of `Entity`, responsible for providing additional behaviour and adaptability of projectiles throughout their lifetime on the game. Essentially, their behaviour updates throughout the game, such as changing directions.

# Usage
To create a new projectile with this type of behaviour, create a new static method inside of `ProjectileFactory` (and use this in the required `GameArea` by making a function there), and call one of the provided "behaviours" within the factory. So far, these are `createArcProjectile()` and `createFollowingProjectile()`, making sure to pass in the required arguments. 

`createArcProjectile()` creates a projectile that is affected by gravity, and falls to the ground eventually.

`createFollowingProjectile()` creates a projectile that will follow the target passed in.


# ActiveProjectileTypes
This was an enum creating alongside `ActiveProjectile`, which needs a value from that enum in order to provide the correct behaviour within its `update()` loop. So far, there's two options: `ARC` and `FOLLOW_TARGET`. 

# Projectile Launcher Component
To use this newly created projectile in say, the projectile launcher component, you need to create a new enum value in `Projectiles` to essentially "map" that projectile 'instance' to an enum that the component can interpret, and then add to the `ProjectileLauncherComponent`'s switch statement. 

<img width="893" height="146" alt="image" src="https://github.com/user-attachments/assets/ac19d69c-c1ca-4861-af4e-cd338dda5c57" />