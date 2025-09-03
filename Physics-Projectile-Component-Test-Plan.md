## Physics Projectile Component Test Plan

The ```PhysicsProjectileComponent``` is responsible for controlling the movement and lifecycle of projectile entities in the physics system. 
The key functionality includes configuring physics properties on creation, firing in a given direction with a given speed, and expiring after a set lifetime.
To fully validate the component, the following methods and behaviors need to be tested.

## ```create```
This method has been tested. Verified that the physics body is correctly configured with bullet mode, no gravity, fixed rotation, and no damping. Game continues to run correctly with projectiles behaving as expected after creation.

## ```update```
This method has been tested. Verified through unit tests that each call to update() correctly increments the lived value by the mocked delta time. Also confirmed that once lived reaches the lifetime, the projectile is marked for removal via setToRemove().

## ```fire```
This method has been tested. Checked that velocity is applied in the correct direction and with the correct magnitude, and that repeated calls overwrite the previous velocity. Verified through unit tests that projectiles travel as expected in-game.
The game continues to run correctly after projectiles are fired.

## ```setLived```
This method has been indirectly tested through expiry-related unit tests, where it is used to manually adjust the projectile’s lifetime. These tests confirm that setting lived close to the lifetime causes the next update() call to trigger projectile expiry. The method is not used in normal gameplay, only in tests. It has not been directly tested in isolation, and an additional test could be added to verify that setLived() correctly updates the lived field.
