## Physics Projectile Component Test Plan

The ```PhysicsProjectileComponent``` is responsible for controlling the movement and lifecycle of projectile entities in the physics system. 
The key functionality includes configuring physics properties on creation, firing in a given direction with a given speed, and expiring after a set lifetime.
To fully validate the component, the following methods and behaviors need to be tested.

## ```create```
This is tested by creating an entity with a PhysicsProjectileComponent and verifying that the physics body is correctly configured with bullet mode, no gravity, fixed rotation, and no damping. It is also tested by confirming that the body has no velocity initially unless one is explicitly set.

## ```update```
This is tested by mocking the ```GameTime``` service to control the delta time. The ```update()``` method is called repeatedly, and the lived value is confirmed to increment correctly. It is then tested by setting the lived value equal to the lifetime and calling ```update()```, which results in the projectile being marked for removal and its velocity reset to zero. A separate test confirms that when lived is below the lifetime, the projectile is not expired and its velocity remains unchanged.

## ```fire```
This is tested by calling ```fire()``` with a direction vector and speed, and then verifying that the body’s velocity is set to the correct scaled value. It is also tested by calling ```fire()``` with a non-normalised direction to confirm that the direction is normalised before applying speed. Finally, it is tested by firing multiple times and checking that the most recent call overwrites the previous velocity.

## ```setLived```
This is tested indirectly by manually setting the lived value close to lifetime and then calling ```update()```, causing the projectile to expire and reset its velocity. While this validates the effect of using ```setLived()```, it has not been tested in isolation, and an additional test could be added to directly confirm that the method updates the lived field correctly.