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

## SessionManagerTest
### What it tests :
This suite verifies the full session lifecycle management in the game. It ensures that SessionManager correctly creates, tracks, and ends game sessions while maintaining clean internal state and leaderboard resets.

Key behaviours covered:

* Creation of new sessions and correct assignment as the active session.
* Replacement of existing sessions without data leakage.
* Proper incrementing of internal session IDs.
* Safe and repeatable termination through endSession().
* Automatic leaderboard reset after each session.
* Reflection-based checks confirming internal field updates.
* Stable behaviour under repeated or null operations.

These tests confirm that session handling is consistent, isolated, and error-free throughout gameplay.

### How it tests :
The tests use real SessionManager and GameSession instances with reflection to inspect private fields.
They verify correct session transitions, ID increments, and leaderboard resets through assertions like assertSame, assertNotSame, and assertDoesNotThrow.
Robustness is validated by simulating repeated session starts, multiple resets, and null references — ensuring SessionManager remains stable and maintains valid state under all conditions.

---

## GameSessionTest
### What it tests :
This suite verifies that each GameSession correctly initializes with the proper session ID and an independent LeaderBoardManager. It ensures that session data is isolated and uniquely managed for every instance.

Key behaviours covered:

* Correct retrieval of the session ID provided at construction.
* Proper initialization of a non-null LeaderBoardManager.
* Guarantee that each session has its own unique leaderboard instance, preventing data sharing across sessions.
* These tests confirm that every GameSession is correctly identified and self-contained.

### How it tests :
Two GameSession instances are created with distinct IDs before each test.
Assertions validate:

* The session ID matches the constructor input (assertEquals).
* The LeaderBoardManager is initialized (assertNotNull).
* No two sessions share the same leaderboard (assertNotSame).

Together, these checks ensure that session creation is reliable, unique, and properly encapsulated.

---

## RounDataTest
### What it tests :
This suite verifies the correctness and stability of the RoundData class, which stores results for a single game round. It checks that all fields initialize correctly, scores are computed accurately, and outputs remain consistent under normal and edge conditions.

Key behaviours covered:

* Proper field initialisation via the constructor.
* Accurate score calculation using truncated (not rounded) time values.
* Correct functioning of getter methods and toString().
* Independent state between multiple RoundData instances.
* Stable handling of edge cases — negatives, fractions, and large integers.

These tests confirm that RoundData behaves predictably and computes reliable results for leaderboard use.

### How it tests :
Tests create real RoundData objects with varied inputs to verify arithmetic accuracy, field integrity, and string formatting.
JUnit assertions (assertEquals, assertTrue, assertAll) confirm correct score computation, format consistency, and deterministic behaviour across repeated calls.
By checking both typical and extreme values, the suite ensures RoundData remains mathematically correct, consistent, and side-effect-free.

---

## LeaderboardManagerTest
### What it tests :
This suite validates the LeaderBoardManager class, ensuring it correctly manages, sorts, and resets leaderboard entries. It confirms that game round data is stored and ordered reliably across normal, boundary, and edge conditions.

Key behaviours covered:

* Proper initialisation of an empty leaderboard.
* Adding and scoring rounds accurately.
* Automatic sorting in descending score order.
* Stable handling of identical scores (preserving insertion order).
* Safe replacement via setLeaderboard() for null, empty, or unsorted inputs.
* Reliable reset behaviour and live reference consistency.
* Correct handling of edge cases like zero, negative, or repeated operations.

These tests ensure leaderboard integrity, stability, and predictable updates across all scenarios.

### How it tests :
Using real LeaderBoardManager and RoundData instances, tests validate functionality and state correctness through list comparisons, order checks, and value assertions.
@BeforeEach ensures clean setup before every run.
Edge and stress cases—such as null lists, multiple resets, and mixed inputs—verify resilience.
Overall, the suite confirms that the leaderboard remains correctly sorted, exception-safe, and state-consistent throughout gameplay operations.