# Overview
This plan outlines how we’re testing the game code in the final sprint. The focus is tightening correctness on existing systems we created, using LibGDX headless testing where possible, with targeted mocks for graphics and services, and unit tests.

---

## ItemPickUpComponentTest
### What it tests:
This test focuses on verifying the event-driven pickup system. It checks that when collisions start or end, the correct target items are set or cleared, and that the “pick up” request correctly adds items to the player’s inventory. It also tests focus and drop behaviour — making sure that when an item is focused it updates the correct slot, and when dropped, it’s removed from the inventory and respawned in the world if possible. Edge cases are included, such as dropping items without textures, invalid focus indexes, full inventories, and when there’s no active GameArea to ensure everything still behaves safely.

### How it tests:
The tests use a real InventoryComponent and a mocked ItemPickUpComponent, with events triggered through the entity’s event bus to replicate in-game logic. Collisions are simulated using BodyUserData to reference mock item entities. For pickup and drop logic, texture loading is stubbed to known factories or dummy entities to avoid Box2D dependencies. Finally, the tests confirm that the inventory size, slot contents, and focus or target states update exactly as expected after each interaction.

---

## LeaderboardScreenDisplayTest
### What it tests:
This test verifies that the createUIScreen(Stage) method correctly creates and wires the leaderboard screen’s UI components. It ensures that the returned entity includes both the LeaderboardScreenDisplay for the visual logic and an InputDecorator attached to the provided stage with the correct priority. It also checks that each call to createUIScreen produces a separate, valid entity without reusing previous components.

### How it tests:
To achieve this, the test uses static mocks of RenderFactory.createRenderer() to return a mocked renderer with a non-null camera component so that the base screen can initialise safely without graphics. The test runs in a headless environment with a mocked Stage and Batch, then uses reflection to confirm that the InputDecorator is properly linked to the given stage and that the priority value is set as expected.

---

## PauseEscInputComponentTest

### What it tests:
This test checks that the pause input system correctly handles keyboard events — specifically the ESC key used to pause or resume the game. It ensures that pressing non‐ESC keys (like SPACE) does nothing and that the component only responds when the ESC key is pressed. It also confirms that releasing any key never triggers events or changes the pause state.

### How it tests:
The test checks that when a non-ESC key is pressed, no event is triggered, and when a key is released, the method always returns false.It uses mocked Entity and EventHandler objects to act like the game’s real system.So, the test can safely check how the pause input behaves without running the full game.

---

## PauseMenuDisplayTest
### What it tests:
This test checks that the pause menu works correctly and appears as intended during gameplay. It ensures the pause screen UI can be created and displayed properly.The test verifies that the screen’s z-index is correctly set so the pause menu always appears above the main game and HUD layers.It also tests that the menu buttons (Resume, Restart, Main Menu, and Save) are correctly created in the interface. When these buttons are used, the correct sounds and actions are triggered using the game’s ButtonSoundService. Also it tests if the ESC key handling is working correctly and it only resumes the game once per press.

---

## KeyboardPlayerInputComponentTest
### What it tests:

### How it tests:

---

## PlayerEquipComponentTest
### What it tests:

### How it tests:

--- 

##Saveload Service 
### What it Tests: Tests the actual service to ensure that saving can set a file and loading can successfully retrieve a files information, most of the testing is done by GameState Tests which compare against expected values.