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

# Area Integration Details
### This section covers how doors, borders, UI, and transitions are wired inside the different game areas.

## Door Triggers and Transitions

### Doors are created as physics sensors and trigger scene changes via a DoorComponent callback.
`java
Entity door = ObstacleFactory.createDoorTrigger(width, height);
door.setPosition(x, y);
door.addComponent(new com.csse3200.game.components.DoorComponent(() -> loadNextLevel()));
spawnEntity(door);`
### when: Player collides with the sensor line.
### then: DoorComponent executes a room/level loader (e.g., loadNextLevel()).
## Factory Support (Sensors)
### Door triggers are built by the obstacle factory as non-blocking sensor lines.
`java
public static Entity createDoorTrigger(float width, float height) {
  Entity trigger = new Entity()
      .addComponent(new PhysicsComponent().setBodyType(BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.DEFAULT))
      .addComponent(new SolidColorRenderComponent(Color.BLACK));
  trigger.getComponent(ColliderComponent.class).setSensor(true);
  trigger.setScale(width, height);
  return trigger;
}`
## Borders, Gaps, and Door Placement
### Areas compute camera-aligned borders and split a side into two walls with a gap for the door. Example (right door in Floor 2):
```// Right border split with a vertical door -> Room 5```
```float rightDoorHeight = Math.max(1f, viewHeight * 0.2f);```
```float rightDoorY = camPos.y - rightDoorHeight / 2f;```
```float rightTopSegHeight = Math.max(0f, (topY) - (rightDoorY + rightDoorHeight));```
```if (rightTopSegHeight > 0f) {```
  ```Entity rightTop = ObstacleFactory.createWall(WALL_WIDTH, rightTopSegHeight);```
  ```rightTop.setPosition(rightX - WALL_WIDTH, rightDoorY + rightDoorHeight);```
  ```spawnEntity(rightTop);```
```}```
```float rightBottomSegHeight = Math.max(0f, (rightDoorY - bottomY));```
```if (rightBottomSegHeight > 0f) {```
  ```Entity rightBottom = ObstacleFactory.createWall(WALL_WIDTH, rightBottomSegHeight);```
  ```rightBottom.setPosition(rightX - WALL_WIDTH, bottomY);```
  ```spawnEntity(rightBottom);```
```}```
```Entity rightDoor = ObstacleFactory.createDoorTrigger(WALL_WIDTH, rightDoorHeight);```
```rightDoor.setPosition(rightX - WALL_WIDTH - 0.001f, rightDoorY);```
```rightDoor.addComponent(new com.csse3200.game.components.DoorComponent(this::loadRoom5));```
```spawnEntity(rightDoor);```
### pattern: compute leftX/rightX/topY/bottomY from camera; split one edge; place a sensor in the gap.
## Area-by-Area Notes
### ForestGameArea
### Spawns camera-aligned borders and a bottom-center door to Floor 2.
Transition via loadNextLevel() which disposes entities and creates Floor2GameArea.
Also sets up trees, ghosts, player, music, and a simple UI label.
### Floor2GameArea
Multiple doors:
Top door → Room 3
Bottom door → back to Floor 1
Left door → Room 4
Right door → Room 5
Uses a dedicated spawnWallsAndDoor() method to split edges and place sensors.
### Floor4/6/7GameArea
Each area splits an edge (usually left or right) to create a vertical door sensor and returns to a prior floor/room via DoorComponent callbacks (e.g., loadBackToFloor3, loadBackToFloor4).

## Transition Methods
### Each area’s transition method disposes the current entities, clears the area, and instantiates the target area.
`private void loadNextLevel() {`
  `for (Entity entity : areaEntities) entity.dispose();`
  `areaEntities.clear();`
  `Floor2GameArea next = new Floor2GameArea(terrainFactory, cameraComponent);`
  `next.create();`
`}`
`safety: fully clears before constructing the next area.`
`DoorComponent`
`The DoorComponent is a simple but crucial sensor trigger that handles player-door interactions.`
`public class DoorComponent extends Component {`
  `private final Runnable onEntered;`
  `private boolean triggered = false;`

  `public DoorComponent(Runnable onEntered) {`
    `this.onEntered = onEntered;`
  `}`

  `@Override`
  `public void create() {`
    `entity.getEvents().addListener("collisionStart", this::onCollisionStart);`
  `}`

  `private void onCollisionStart(Fixture ownFixture, Fixture otherFixture) {`
    `if (triggered) return;`
    
    `short otherLayer = otherFixture.getFilterData().categoryBits;`
    `if (PhysicsLayer.contains(otherLayer, PhysicsLayer.PLAYER)) {`
      `triggered = true;`
      `if (onEntered != null) {`
        `// Defer to next frame to avoid disposing bodies/entities during a physics callback`
        `Gdx.app.postRunnable(onEntered);`
      `}`
    `}`
  `}`
`}`
## Key Features:
### One-time trigger: triggered flag prevents multiple activations
### Player-only detection: Checks if colliding entity is on PhysicsLayer.PLAYER
### Safe execution: Uses Gdx.app.postRunnable() to defer callback execution, preventing physics engine crashes when disposing entities mid-frame
### Event-driven: Listens for collisionStart events from the physics system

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