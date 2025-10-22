# GameArea System Architecture

---

## Overview

The GameArea system provides the architecture for all rooms and levels in the game. Built using the Template Method and Factory patterns, it defines a consistent interface that all room subclasses inherit while allowing customization for specific room behaviors.

## UML Class Diagram

GameArea UML Diagram

The diagram shows GameArea as an abstract parent class with 11 room subclasses, each inheriting core functionality while implementing room-specific navigation and spawning logic. In this UML Diagram, blue arrows represent inheritance and green arrows represent association

<img width="1494" height="2713" alt="image" src="https://github.com/user-attachments/assets/82ac417e-1233-4875-b8ff-3cb7b3900778" />


---

### Room creation sequence diagram

<img width="1108" height="978" alt="Interaction Sequence diagram" src="https://github.com/user-attachments/assets/87f288e9-6446-4fdb-8a2e-1576fb77c584" />

## GameArea Abstract Class

### Core Architecture

```java
public abstract class GameArea implements Disposable {
  protected TerrainComponent terrain;
  protected List<Entity> areaEntities;
  protected TerrainFactory terrainFactory;
  protected CameraComponent cameraComponent;
  protected static boolean isTransitioning = false;
  protected EnemyWaves wavesManager;
}
```

### Abstract Methods (Must Be Implemented by Rooms)

#### **`create() : void`**
- **Purpose**: Initialize and set up the room's entities, terrain, and layout
- **Implementation**: Each room subclass must override this method to define its unique setup
- **Usage**: Called when transitioning into a new room

---

## Core Inherited Methods

### **Entity Management**

#### **`spawnBordersAndDoors() : void`**
- **Purpose**: Create room boundaries and door entities for navigation
- **Implementation**: Rooms override this to define their specific door placements and wall configurations
- **Utility Methods Used**: 
  - `addSolidWallLeft()`, `addSolidWallRight()`, `addSolidWallTop()`, `addSolidWallBottom()`
  - `addVerticalDoorLeft()`, `addVerticalDoorRight()`

#### **`spawnPlayer() : Entity`**
- **Purpose**: Create and position the player entity in the room
- **Implementation**: Rooms can override to customize player spawn location
- **Returns**: The spawned player entity

#### **`spawnPlatforms() : void`**
- **Purpose**: Generate platforms and terrain features specific to each room
- **Implementation**: Each room defines its unique platform layout
- **Utility**: Uses `spawnEntityAt()` for precise positioning

#### **`spawnSpawnPads() : void`**
- **Purpose**: Create spawn points for entities or checkpoints
- **Implementation**: Rooms customize spawn pad locations based on level design

### **Enemy System**

#### **`spawnEnemies() : void`**
- **Purpose**: Populate the room with enemies based on difficulty and room type
- **Implementation**: Base class provides room-number-based spawning logic
- **Special Cases**: 
  - `ServerGameArea`: Uses `spawnGPTs()` instead
  - `TunnelGameArea`: Uses `spawnGrokDroids()` instead

**Enemy Types and Spawn Logic:**
```java
public void spawnEnemies(int roomNumber, int total, float scaleFactor, Entity player) {
    HashMap<String, ArrayList<Vector2>> positions = getEnemySpawnPosition(roomNumber);
    switch (roomNumber) {
        case 1: spawnDeepspin(total, scaleFactor, player, positions); break;
        case 2: spawnDeepspin(...); spawnVroomba(...); break;
        case 3: spawnVroomba(...); spawnGhostGPT(...); break;
        // ... more cases
    }
}
```

**Individual Enemy Spawn Methods:**
- **`spawnGhostGPT()`**: AI-based enemies with advanced pathfinding
- **`spawnDeepspin()`**: Spinning obstacle enemies
- **`spawnGrokDroid()`**: Advanced robotic enemies (Tunnel room special)
- **`spawnVroomba()`**: Moving vacuum-cleaner-style enemies

#### **`spawnObjectDoors() : void`**
- **Purpose**: Create decorative, non-functional door objects
- **Implementation**: Places visual door elements at specified grid positions
```java
protected void spawnObjectDoors(GridPoint2 leftDoorPos, GridPoint2 rightDoorPos) {
    if (rightDoorPos != null) {
        Entity rightDoor = ObstacleFactory.createDoor();
        spawnEntityAt(rightDoor, rightDoorPos, false, false);
    }
    // Similar for leftDoorPos
}
```

---

## Room Navigation System

### Room Sequence Flow

**Casino** ⇄ **Forest** ⇄ **Reception** ⇄ **MainHall** ⇄ **Security** ⇄ **MovingBoss** ⇄ **Office** ⇄ **Elevator** ⇄ **Research** ⇄ **Shipping** ⇄ **FlyingBoss** ⇄ **Storage** ⇄ **StaticBoss** ⇄ **Secret** ⇄ **Server** ⇄ **Tunnel**

### Navigation Methods (Room-Specific)

Each room implements its own navigation methods:

| Room                | Forward Navigation      | Backward Navigation      |
|---------------------|------------------------|-------------------------|
| CasinoGameArea      | `loadForest()`         | `loadCasino()`          |
| ForestGameArea      | `loadReception()`      | `loadCasino()`          |
| ReceptionGameArea   | `loadMainHall()`       | `loadForest()`          |
| MainHallGameArea    | `loadSecurity()`       | `loadReception()`       |
| SecurityGameArea    | `loadMovingBoss()`     | `loadMainHall()`        |
| MovingBossGameArea  | `loadOffice()`         | `loadSecurity()`        |
| OfficeGameArea      | `loadElevator()`       | `loadMovingBoss()`      |
| ElevatorGameArea    | `loadResearch()`       | `loadOffice()`          |
| ResearchGameArea    | `loadShipping()`       | `loadElevator()`        |
| ShippingGameArea    | `loadFlyingBoss()`     | `loadResearch()`        |
| FlyingBossGameArea  | `loadStorage()`        | `loadShipping()`        |
| StorageGameArea     | `loadStaticBoss()`     | `loadFlyingBoss()`      |
| StaticBossGameArea  | `loadSecretRoom()`     | `loadStorage()`         |
| SecretGameArea      | `loadServer()`         | `loadStaticBoss()`      |
| ServerGameArea      | `loadTunnel()`         | `loadSecretRoom()`      |
| TunnelGameArea      | `loadServer()`         | `loadTunnel()`          |

---

## Utility Methods (Inherited by All Rooms)

### **Entity Spawning**
```java
public void spawnEntity(Entity entity)              // Add entity to current room
protected void spawnEntityAt(Entity, GridPoint2, boolean, boolean)  // Spawn at specific position
public void spawnItem(Entity item, GridPoint2 position)  // Spawn items at grid position
```

### **Room Transition Management**
```java
protected boolean beginTransition()     // Start safe room transition
protected void endTransition()          // Complete room transition  
protected void clearAndLoad(Supplier<GameArea>)  // Clear current room and load next
```

### **Enemy Wave System**
```java
public void startWaves(Entity player)   // Initialize enemy wave spawning
public int getRoomNumber()              // Get current room number for difficulty scaling
public float getBaseDifficultyScale()   // Calculate difficulty multiplier
```

### **Physics and Projectiles**
```java
public Entity spawnEnemyProjectile(Vector2 direction, WeaponsStatsComponent source)
```

### **Asset Management**
```java
protected void ensureTextures(String[] texturePaths)    // Load required textures
protected void ensurePlayerAtlas()                      // Load player sprite atlas
protected void unloadAssets(String[] assetPaths)        // Cleanup unused assets
```

### **Terrain and Environment**
```java
protected void setupTerrainWithOverlay(TerrainFactory, TerrainType, Color)
protected void spawnFloor()             // Generate floor platforms
```

### **Camera and Boundaries**
```java
protected Bounds getCameraBounds(CameraComponent)       // Calculate camera view bounds
protected void addSolidWall[Left|Right|Top|Bottom]()    // Create boundary walls
protected void addVerticalDoor[Left|Right]()            // Create navigable doors
```

---

## Room-Specific Implementations

### **Standard Rooms (Most rooms)**
- Implement all core methods with standard enemy spawning
- Use `spawnEnemies()` with room-number-based logic
- Define unique platform layouts and door positions

## Special Room Implementations

### **Rooms with Custom Enemy Spawning**

Six rooms override the default enemy spawning behavior with their own specialized implementations:

#### **SecurityGameArea**
- **Special Method**: Custom `spawnEnemies()` override
- **Enemy Types**: Vroomba (scale 1.2f) + Deepspin (scale 1.2f)
- **Spawn Positions**: 
  - Vroomba at GridPoint2(4, 6)
  - Deepspin at GridPoint2(22, 12)
- **Navigation**: `loadOffice()` forward, `loadMainHall()` backward

```java
private void spawnEnemies() {
  if (player == null) return;
  Entity vroomba = NPCFactory.createVroomba(player, 1.2f);
  spawnEntityAt(vroomba, new GridPoint2(4, 6), true, false);
  Entity deepspin = NPCFactory.createDeepspin(player, this, 1.2f);
  spawnEntityAt(deepspin, new GridPoint2(22, 12), true, false);
}
```

#### **ResearchGameArea**
- **Special Method**: Custom `spawnEnemies()` override
- **Enemy Types**: Vroomba (scale 1.4f) + Deepspin (scale 1.3f)
- **Spawn Positions**: 
  - Vroomba at GridPoint2(6, 6) - near bottom platforms
  - Deepspin at GridPoint2(24, 15) - near top right area
- **Navigation**: `loadShipping()` forward, `loadElevator()` backward

```java
private void spawnEnemies() {
  if (player == null) return;
  Entity vroomba = NPCFactory.createVroomba(player, 1.4f);
  spawnEntityAt(vroomba, new GridPoint2(6, 6), true, false);
  Entity deepspin = NPCFactory.createDeepspin(player, this, 1.3f);
  spawnEntityAt(deepspin, new GridPoint2(24, 15), true, false);
}
```

#### **ShippingGameArea**
- **Special Methods**: `spawnGrokDroids()` + `spawnVroombaAndDeepspin()`
- **Enemy Types**: 2x GrokDroids (scale 3f) + Vroomba (scale 1.5f) + Deepspin (scale 1.5f)
- **Spawn Positions**: 
  - Both GrokDroids at GridPoint2(25, 7)
  - Vroomba at GridPoint2(6, 7) - left side floor
  - Deepspin at GridPoint2(22, 8) - right side near crates
- **Navigation**: `loadStorage()` forward, `loadResearch()` backward

```java
private void spawnGrokDroids() {
  Entity grok1 = NPCFactory.createGrokDroid(player, this, 3f);
  spawnEntityAt(grok1, new GridPoint2(25, 7), true, false);
  Entity grok2 = NPCFactory.createGrokDroid(player, this, 3f);
  spawnEntityAt(grok2, new GridPoint2(25, 7), true, false);
}

private void spawnVroombaAndDeepspin() {
  Entity vroomba = NPCFactory.createVroomba(player, 1.5f);
  spawnEntityAt(vroomba, new GridPoint2(6, 7), true, false);
  Entity deepspin = NPCFactory.createDeepspin(player, this, 1.5f);
  spawnEntityAt(deepspin, new GridPoint2(22, 8), true, false);
}
```

#### **StorageGameArea**
- **Special Method**: `spawnGrokDroids()`
- **Enemy Types**: 2x GrokDroids (scale 3f)
- **Spawn Positions**: Both at GridPoint2(25, 7)
- **Navigation**: `loadServer()` forward, `loadShipping()` backward

```java
private void spawnGrokDroids() {
  Entity grok1 = NPCFactory.createGrokDroid(player, this, 3f);
  spawnEntityAt(grok1, new GridPoint2(25, 7), true, false);
  Entity grok2 = NPCFactory.createGrokDroid(player, this, 3f);
  spawnEntityAt(grok2, new GridPoint2(25, 7), true, false);
}
```

#### **ServerGameArea**
- **Special Method**: `spawnGPTs()` instead of `spawnEnemies()`
- **Navigation**: Can load both `loadTunnel()` and `loadStorage()`
- **Enemy Type**: AI-focused GPT entities

#### **TunnelGameArea**  
- **Special Method**: `spawnGrokDroids()` instead of `spawnEnemies()`
- **Navigation**: Only backward to `loadServer()`
- **Enemy Type**: Advanced robotic entities

### **Standard Rooms**

The remaining rooms (Forest, Reception, MainHall, Office, Elevator) does not currently use the default `spawnEnemies()` method from the base GameArea class, because for this sprint it was decided to make some rooms for just traversing and to get familiar with the rooms and map layout.

## Design Patterns Used

### **Template Method Pattern**
- `GameArea` defines the algorithm structure
- Subclasses implement specific steps (`create()`, `spawnEnemies()`, etc.)

### **Factory Pattern**
- `ObstacleFactory`, `NPCFactory`, `ProjectileFactory` create entities
- Consistent entity creation across all rooms

### **Observer Pattern**
- Room transitions use event-driven architecture
- Safe state management during transitions

---

## Implementation Example

```java
public class ForestGameArea extends GameArea {
    @Override
    public void create() {
        // 1. Set up terrain
        setupTerrainWithOverlay(terrainFactory, FOREST, null);
        
        // 2. Spawn core entities
        spawnBordersAndDoors();
        spawnPlayer();
        spawnPlatforms();
        spawnSpawnPads();
        spawnEnemies();
        spawnObjectDoors();
    }
    
    public void loadReception() {
        loadArea(ReceptionGameArea.class);
    }
}
```

---

## Testing Strategy

### **Unit Testing Coverage**
- Room transition logic
- Entity spawning accuracy
- Enemy wave progression
- Asset loading/unloading
- Navigation method functionality

### **Integration Testing**
- Cross-room navigation flow
- Player persistence across rooms
- Camera transition smoothness
- Memory management during room switches

---

## Conclusion

GameArea is a reliable framework for room progression. It standardizes common behavior through inheritance, supports room-specific customization, and enables both forward and backward navigation. Difficulty scales with progress, and the system’s careful cleanup keeps performance steady.




