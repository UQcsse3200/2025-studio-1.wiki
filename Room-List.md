# Rooms List along with the abstraction from ObstacleFactory and TerrainFactory

There are currently 10 rooms implemented in the game, organized linearly from left to right. The player progresses sequentially through these rooms, experiencing incremental gameplay challenges and story progression.

**Rooms in order:**  
- ForestGameArea.java(Have Keycard Functionality)
- Reception  
- Main Hall  
- Security  
- Office  
- Elevator(Have Keycard Functionality) 
- Research  
- Shipping  
- Storage  
- Server  
- Tunnel

UML Overview:  
![UML Overview](https://github.com/user-attachments/assets/6a5b2e20-2cfb-4453-b5b9-b950d30cbea0)

---

## Room Details and Core Functions  

### Forest Game Area  
- **Functions used:**  
  - `spawnPlayer()` — places the player at the left-most position.  
  - `spawnPlatform(x, y)` — creates four marble platforms in fixed positions.  
  - `spawnKeycard(number=1)` — generates the first keycard.  
  - `spawnDoor(keycardNumber=1)` — creates the locked door linked to Keycard 1.  
- **Gameplay purpose:** Tutorial introduction to player controls and keycard collection.  

### Reception  
- **Functions used:**  
  - `spawnParkourSection()` — generates a sequence of platforms for player movement practice.  
  - `disableEnemies()` — disables enemy spawning for focus on platforming.  
- **Gameplay purpose:** Player movement training through a simple parkour section.  

### Main Hall  
- **Functions used:**  
  - `spawnDecorObjects()` — places various environmental sprites for immersion.  
- **Gameplay purpose:** World-building and visual storytelling without platforming challenge.  

### Security Room  
- **Functions used:**  
  - `spawnCameraSprites()` — places security camera objects for surveillance effect.  
  - `spawnParkourSection()` — another parkour challenge section setup.  
  - `spawnDoor(position="top-right")` — door to next area placed top-right.  
- **Gameplay purpose:** Introduces security-themed elements and light platforming.  

### Office Room  
- **Functions used:**  
  - `spawnOfficeSprites()` — places office-themed objects and background details.  
  - `spawnPlatforms()` — creates four office platforms in fixed positions.
  - `spawnOfficeProps()` — places office furniture and decorative elements.
- **Gameplay purpose:** Thematic room decoration enhancing the corporate setting.  

### Elevator Room  
- **Functions used:**  
  - `spawnKeycard(number=2)` — prepares second keycard for upcoming progression.  
  - `spawnLockedDoor(keycardNumber=2)` — locked door requiring Keycard 2.  
  - `spawnBackground("elevator")` — places elevator background sprite.  
- **Gameplay purpose:** Progression gating with locked door/keycard mechanic.  

### Research Room  
- **Functions used:**  
  - `spawnResearchObjects()` — scientific equipment and related sprites.  
- **Gameplay purpose:** Adds a layer of technological atmosphere and exploration.  

### Shipping Room  
- **Functions used:**  
  - `spawnCollidableBoxes()` — places boxes integrated with background and collision.  
  - `spawnCrane()` — places a crane object with collision.  
  - `spawnConveyor()` — places conveyor belt hazard with collision.  
  - `createParkourPath(to="top-right")` — parkour platforms leading to the next room.  
- **Gameplay purpose:** Combines platforming with environmental hazards and navigation.  

### Storage Room  
- **Functions used:**  
  - `spawnPlayer(at="on conveyor")` — spawns player at conveyor start point.  
  - `spawnWeaponPickup("rifle")` — weapon placed below conveyor.  
  - `spawnEnemies(at="bottom-right")` — enemy group spawned to challenge player.  
- **Gameplay purpose:** Introduces combat mechanics alongside exploration.  

### Server Room  
- **Functions used:**  
  - `spawnPlatforms(positions=["top", "middle", "bottom"])` — three right-side platforms.  
  - `spawnEnemies("GhostGPTs", position="top platform")` — enemy spawning on top platform.  
  - `spawnWeaponPickup("rifle", position="middle platform")` — weapon placed defensively.  
  - `spawnBackgroundSprites("server racks, crates, railings")` — visual ambience objects.  
- **Gameplay purpose:** Advanced combat zone with strategic enemy and weapon placement. 

### Tunnel Room  
- **Functions used:**  
  - `spawnTunnelSegments()` — spawns sequential tunnel mesh segments forming a continuous pathway.  
  - `spawnAmbientLighting()` — places lights creating tunnel atmosphere and guiding the player.  
  - `spawnObstacleHurdles()` — places obstacles/hazards within the tunnel requiring navigation.  
  - `spawnEnemyPatrols()` — deploys enemies that patrol or chase the player in the tunnel corridor.  
- **Gameplay purpose:** Creates a linear, atmospheric corridor with obstacles and enemy encounters, emphasizing navigation and tension.   

---
