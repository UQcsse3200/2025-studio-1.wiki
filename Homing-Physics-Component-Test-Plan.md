## Homing Physics Component Test Plan

The ```HomingPhysicsComponent``` is responsible for controlling the movement and lifecycle of homing projectiles, which lock onto a target upon spawning and accelerate towards it over time.
To fully validate the component, the following methods and behaviors need to be tested.

## ```create```
This is tested by creating an entity with a Entity with a combat stats component, then an entity with a homing component. The test ensures that the entity with the homing physics has chosen the one with the combat stats as its target.

## ```Update```
The update method recalculates the projectiles position relative to that of the target and readjusts its linear velocity accordingly. This is tested by creating a projectile and target entity, then ensuring that the linear velocity is changed during the update cycle while maintaining its initial magnitude (speed). Furthermore, the update method also checks to see if the projectile has expired. This is tested by manually seting the lifetime and checking if it has stopped moving after an update cycle.

