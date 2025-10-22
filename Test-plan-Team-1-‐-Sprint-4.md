# Overview
This plan outlines how we’re testing the game code in the final sprint. The focus is tightening correctness on existing systems we created, using LibGDX headless testing where possible, with targeted mocks for graphics and services, and unit tests.

---

## ItemPickUpComponentTest
### What it tests:
This test focuses on verifying the event-driven pickup system. It checks that when collisions start or end, the correct target items are set or cleared, and that the “pick up” request correctly adds items to the player’s inventory. It also tests focus and drop behaviour — making sure that when an item is focused it updates the correct slot, and when dropped, it’s removed from the inventory and respawned in the world if possible. Edge cases are included, such as dropping items without textures, invalid focus indexes, full inventories, and when there’s no active GameArea to ensure everything still behaves safely.

### How it tests:
The tests use a real InventoryComponent and a mocked ItemPickUpComponent, with events triggered through the entity’s event bus to replicate in-game logic. Collisions are simulated using BodyUserData to reference mock item entities. For pickup and drop logic, texture loading is stubbed to known factories or dummy entities to avoid Box2D dependencies. Finally, the tests confirm that the inventory size, slot contents, and focus or target states update exactly as expected after each interaction.

---

## LeaderboardScreenTest
### What it tests:
This test verifies that the createUIScreen(Stage) method correctly creates and wires the leaderboard screen’s UI components. It ensures that the returned entity includes both the LeaderboardScreenDisplay for the visual logic and an InputDecorator attached to the provided stage with the correct priority. It also checks that each call to createUIScreen produces a separate, valid entity without reusing previous components.

### How it tests:
To achieve this, the test uses static mocks of RenderFactory.createRenderer() to return a mocked renderer with a non-null camera component so that the base screen can initialise safely without graphics. The test runs in a headless environment with a mocked Stage and Batch, then uses reflection to confirm that the InputDecorator is properly linked to the given stage and that the priority value is set as expected.

---

## KeyboardPlayerInputComponentTest
### What it tests:
These tests cover and ensure that the events corresponding to a keyboard input will work correctly. Along with testing that the equipItem tests update the focused item, and the equipped flags to see if they have been set correctly.

### How it tests:
This testing works by initially setting up and mocking different services that are used by 

This works by initially setting up and mocking the classes necessary for the PlyerActions file to function, while additionally spy-ing said class and making sure that anything that tries to return something is handled.

Then each test works by asserting that the keyPressed/KeyReleased method returns what is intended before finally verifying that the correct function is called when the event is triggered for that respective button press.

---

## PlayerEquipComponentTest -- tested in sprint 3
### What it tests:
The methods go through, ensure that the component initialises correctly, while also ensuring that it's update method correctly updates the position of the item on the player. It also checks to make sure that the setItem() method works as intended, disposing the old one if replacing it, or setting it correctly.

### How it tests:
To ensure all use cases of the testing is done, we test to ensure the the item within the component gets set correctly, when exchanging items and even by setting it to null. Additionally it is checked that the item is disposed of appropriately by asserting the set dispose() method returns true. Additionally it is tested that the item's location is updated every frame so that it follows the player position. 


