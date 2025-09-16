# Test Plan for Map Layout

This wiki page outlines how we will test the map feature overall. This encompasses entity spawning, entity creation, room traversal, player spawning etc. This does NOT include interactions within the map, as these are done by the other teams.

## Test Items

The testing will cover:

- GameArea.java core logic (Mostly with entity spawning)
- Interaction with TerrainFactory and TerrainType
- Spawning Player (Done with individual room unit tests)
- Room Traversal (Done with individual room unit tests)

The reason spawning player and room traversal are done for every room file is because the traversals are different for every file, so they must be tested accordingly. This could possibly be abstracted but was chosen not to as to make sure it is correct for every room through possible changes etc.

## Map Testing
this is to be filled in

## Individual Rooms Testing

Split into two sections for each room: player spawning and room traversal

### Player Spawning
mockStatic is used to call the static PlayerFactory.class and also a mock player is created.
mockStatic is used to check that the PlayerFactory call is used correctly. The method 'spawnPlayer' is invoked and checked that a player is now spawned in the room

```java
var method = ResearchGameArea.class.getDeclaredMethod("spawnPlayer");
method.setAccessible(true);
method.invoke(researchGameArea);
```
'getDeclaredMethod' is used and assigned to var method, and then set accesssible as spawnPlayer is a private method.
Then it is invoked.

### Room Traversal

Example code from ResearchAreaTest.java:

```java

        var method = ResearchGameArea.class.getDeclaredMethod("loadElevator");
        method.setAccessible(true);
        method.invoke(researchGameArea);

        verify(researchGameArea).clearAndLoad(argThat(supplier -> {
            return supplier.get() instanceof ElevatorGameArea;
        }));
```

similarly to before, var method is used to get the method, and set accessible so can be invoked, and then invoked.
Then we verify that the clearAndLoad function returns ElevatorGameArea. The method name and returning class must be specified for each room file, as it is different for every one currently.