# Magazine component test plan
The Magazine component is responsible for handling reloading and bullet storage logic for a given weapon. The magazine interact's with the player's combat stats component, which has their ammo reserves to execute a reload, replenishing the weapon's magazine as much as possible.

## ```Update```
The update method is simulated by mocking the timesource within the game engine. The test has been written such that whenever "getDeltaTime()" is called, it returns 1f, incramenting time by one second. Thus, everytime update is called, 1 second of simulated time is experienced by the weapon.

## ```Faulty Reloads```
Sometimes when reload is called, it will be unsuccessful and not execute a reload. Such circumstances that will be tested is when the magazine is full and when the player has no reserve ammo.

## ```Partial Reload```
At times, the player will have ammo reserved less than the required ammo to refill the magazine. This will be tested by ensuring that the player's ammo reserve is depleted and that its previous value has been added to the magazine.

## ```Full Reload```
When the player has ample ammo to fully replenish the magazine, it is asserted in the tests that ammo in the magazine is fully replenished, and that the added bullets are subtracted from the player's ammo reserves.

## ```Currently Reloading```
When the player is undergoing a reload, the magazine class returns true for the method "reloading()", blocking other weapon related actions as the reloading is underway. This is tested by setting the time since the last reload to 0 for the weapon, asserting that it is currently undergoing a reload. Then, two seconds of time is added via the mocked update method, which exceeds the reload duration of 1.5 seconds. It is then asserted that the weapon is no longer experiencing a reload.