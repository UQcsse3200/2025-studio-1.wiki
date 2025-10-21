# Room State Testing

This wiki page describes the unit tests that relate to the Room State functionality. Here is an overview of the five unit tests used:

- testLockDoors
- testNoEnemiesClearsRoom
- testClearAndUnclear
- testEnemyCreationOnUnclear
- testBossRooms

Overall, the following is covered:
- GameArea's door locking
- Testing that killing all enemies in a room 'clears' the room
- Tests the static setting functions for concrete classes
- Tests whether enemies are created depending if the room is cleared
- testing that bosses spawn on 

## Outline of Unit Tests

- ```testLockDoors```: this tests the abstract class ```GameArea```'s function ```registerDoors```. Every concrete class calls this function to lock its doors if the room has not been cleared. It tests that the doors registered are properly locked.
- ```testNoEnemiesClearRoom```: this unit tests creates an abstract GameArea (mocked from ServerGameArea but uses abstract class exclusive methods). It registers 5 enemies to that room, and then kills 2, and checks that the 'room cleared' event has NOT been triggered. It then kills the other 3 entities and check that the event 'room cleared' IS triggered. This unit tests checks the room clearing and registering functionality.
- ```testClearAndUnclear```: this spot checks the static setting methods for 4 rooms: Server, Tunnel, a boss room (moving boss room), and research. (The static setting methods for each function are identical).
- ```testEnemyCreationOnUnclear```: this unit test confirms that enemies are spawn if and only if the room has NOT been cleared. It does this for: Research, Security and MainHall (this functionality is identical across rooms). It unclears a room, calls the spawnEnemiesAndWeapons function and check that enemies are actually spawned (this function is ran in create, could not call create in the unit test because it requires graphical overhead that Mockito couldn't set up with spy, but throws a ton of NPE if mocked). It then clears the room, runs the function again and check that enemies are NOT spawned
- ```testBossRooms```: Similar to above, except it checks the boss room exclusive method spawnBoss, with the boss room ```MovingBossRoom```.

## What's not covered and why:

For some of the testing that requires checking static methods, each concrete class had its own static methods. The test cases only spot checked these (took a reasonable sample ~ 1/4 of the total room size) as these static methods are identical (including the spawning function). Not all the rooms were checked, because testing a room requires adding public methods to allow Mockito to test these in places where a private method is more appropriate. So, to more appease design principles, I only selected a reasonable sample.