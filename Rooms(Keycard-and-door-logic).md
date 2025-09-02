# Overview
## This system introduces a modular access mechanic where players must collect keycards to unlock specific doors and progress through the game. It includes:

* Four distinct keycard sprites (levels 1–4)

* A door sprite with locked/unlocked states

* Custom components for pickup, inventory tracking, gate logic, and transitions

* Integration into ForestGameArea with physics, rendering, and gameplay hooks

# Sprite Assets
![keycard_lvl1](https://github.com/UQcsse3200/2025-studio-1/blob/Team-3-Map/source/core/assets/images/keycard_lvl1.png)
![keycard_lvl2](https://github.com/UQcsse3200/2025-studio-1/blob/Team-3-Map/source/core/assets/images/keycard_lvl2.png)
![keycard_lvl3](https://github.com/UQcsse3200/2025-studio-1/blob/Team-3-Map/source/core/assets/images/keycard_lvl3.png)
![keycard_lvl4](https://github.com/UQcsse3200/2025-studio-1/blob/Team-3-Map/source/core/assets/images/keycard_lvl4.png)
![Door](https://github.com/UQcsse3200/2025-studio-1/blob/Team-3-Map/source/core/assets/images/door.png)

# Component Breakdown
## 1. InventoryComponent
Purpose: Tracks the player’s keycard level and inventory items.

Key Methods:

`java
public void setKeycardLevel(int level);
public int getKeycardLevel();
Usage: Called by KeycardPickupComponent to update keycard level, and by KeycardGateComponent to verify access.`

This component acts like the player’s backpack. When they pick up a keycard, it stores the level (e.g., level 1). Other systems like doors check this to decide whether the player can pass through.

## 2. KeycardPickupComponent
Purpose: Detects collision between player and keycard entity, updates inventory.

Key Logic:

`java
@Override
public void update() {
  if (playerCollidesWithKeycard) {
    inventory.setKeycardLevel(level);
    entity.dispose();
  }
}`
This component is attached to each keycard. When the player walks into it, the keycard disappears and the player’s inventory is updated to show they now have that keycard level.

## 3. KeycardGateComponent
Purpose: Blocks door access unless player has required keycard level.

`java
public KeycardGateComponent(int requiredLevel, Runnable onUnlock)`

Key Logic:

`java
if (inventory.getKeycardLevel() >= requiredLevel) {
  collider.setSensor(true);
  onUnlock.run();
}`

This component is attached to doors. It checks if the player has the right keycard. If they do, it unlocks the door and runs any extra logic (like loading the next level). It uses a trick (Gdx.app.postRunnable) to avoid crashing the game when changing physics mid-frame.

## 4. DoorComponent
Purpose: Handles scene transitions when player enters an unlocked door.

`java
public DoorComponent(Runnable onEntered)`

Key Logic:

`java
if (playerCollidesWithDoor) {
  onEntered.run();
}`

This component is the final trigger. Once the door is unlocked and the player walks into it, it runs a function like loadNextLevel() to move the player to the next area.

# Integration: ForestGameArea

## Keycard Spawning

`java
Entity keycard = KeycardFactory.createKeycard(level);
keycard.setPosition(new Vector2(x, y));
spawnEntity(keycard);`

### Keycard 1 placed on a platform in Room 1 for challenge
### Keycards 2–4 pre-spawned for future integration

## Door Setup
`java
Entity door = ObstacleFactory.createDoorTrigger(width, height);
door.setPosition(x, y);
door.addComponent(new KeycardGateComponent(1, () -> loadNextLevel()));
spawnEntity(door);`

### Door is locked until player picks up keycard level 1
### Transition triggered via loadNextLevel() callback

#Area Integration Details-This section covers how doors, borders, UI, and transitions are wired inside the different game areas.

##Door Triggers and Transitions

###Doors are created as physics sensors and trigger scene changes via a DoorComponent callback.
`java
Entity door = ObstacleFactory.createDoorTrigger(width, height);
door.setPosition(x, y);
door.addComponent(new com.csse3200.game.components.DoorComponent(() -> loadNextLevel()));
spawnEntity(door);`
###when: Player collides with the sensor line.
###then: DoorComponent executes a room/level loader (e.g., loadNextLevel()).
##Factory Support (Sensors)
###Door triggers are built by the obstacle factory as non-blocking sensor lines.

# Testing & Validation

* Verified keycard pickup updates inventory correctly

* Confirmed door remains locked until keycard is collected

* Ensured level transition triggers only when access is granted

* Resolved runtime crash due to physics collision by refactoring component logic

# Git Workflow
*  Developed feature in isolated branch keycard-fix
* Merged into Team-3-Map with full conflict resolution across:
* * ForestGameArea.java
* * PlayerFactory.java
* * InventoryComponent.java
* Later merged main into Team-3-Map to sync upstream changes
* Final push completed after local testing

## The keycard and door access system implemented in Sprint 1 lays the foundation for scalable, gated progression mechanics within the game. By designing modular components, integrating them with existing systems, and resolving complex merge conflicts, this feature was delivered with both technical precision and gameplay impact.