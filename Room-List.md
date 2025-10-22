# Rooms List along with the abstraction from ObstacleFactory and TerrainFactory

There are currently 15 rooms implemented in the game, organized linearly from left to right. The player progresses sequentially through these rooms, experiencing incremental gameplay challenges and story progression.

**Rooms in order:**  
- ForestGameArea (Have Keycard Functionality)
- Reception  
- Main Hall  
- Security  
- MovingBoss (First Boss Encounter)
- Office  
- Elevator (Have Keycard Functionality) 
- Research  
- FlyingBoss (Second Boss Encounter)
- Shipping  
- Storage  
- Server  
- Tunnel
- StaticBoss (Final Boss Encounter)

**Special Areas:**
- Casino (Minigame Hub)
- SecretRoom (Hidden area)
- GoodWinAnimation (Victory cutscene)
- BadWinAnimation (Defeat cutscene)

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

### MovingBoss Room  
- **Functions used:**  
  - `spawnMovingBoss()` — creates the first major boss with movement mechanics.  
  - `spawnBossArena()` — sets up open combat arena for boss battle.  
  - `spawnBossMechanics()` — implements boss-specific movement patterns and attacks.  
  - `spawnArenaBoundaries()` — creates arena boundaries to contain the fight.  
- **Gameplay purpose:** First major boss encounter testing combat skills and movement mastery.  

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

### FlyingBoss Room  
- **Functions used:**  
  - `spawnFlyingBoss()` — creates the second major boss with aerial mechanics.  
  - `spawnFlyingArena()` — sets up vertical combat space with aerial elements.  
  - `spawnFlyingBossMechanics()` — implements flying attack patterns and positioning.  
  - `spawnAerialObstacles()` — places obstacles optimized for aerial combat.  
- **Gameplay purpose:** Second major boss encounter testing aerial combat and vertical movement skills.  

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

### StaticBoss Room  
- **Functions used:**  
  - `spawnStaticBoss()` — creates the final and most challenging boss with projectile attacks.  
  - `spawnFinalBossArena()` — sets up open combat space optimized for projectile combat.  
  - `spawnStaticBossMechanics()` — implements static positioning with radial projectile patterns.  
  - `spawnBossProjectiles()` — creates advanced projectile system with targeting mechanics.  
- **Gameplay purpose:** Ultimate boss encounter testing all combat skills and providing game completion milestone.  

### SecretRoom Game Area  
- **Functions used:**  
  - `spawnSecretEnvironment()` — creates minimal hidden area setup.  
  - `spawnHiddenContent()` — places special secret content and rewards.  
  - `spawnSecretBoundaries()` — creates invisible boundaries to contain the secret area.  
- **Gameplay purpose:** Hidden area for special content discovery and easter egg rewards.  

### Casino Game Area  
- **Functions used:**  
  - `spawnBlackjack()` — creates blackjack card game interface.  
  - `spawnSlotsGame()` — places slots machine game.  
  - `spawnWhackAMoleGame()` — generates whack-a-mole minigame.  
  - `spawnRobotFightingGame()` — creates robot fighting minigame.  
  - `spawnPoolGame()` — places pool/billiards game table.  
- **Gameplay purpose:** Minigame collection hub for entertainment and optional gameplay.  

# Room Progression Flow Diagram

```mermaid
flowchart TD
    START([Game Start]) --> FOREST[Forest Game Area<br/>Tutorial + Keycard 1]
    FOREST --> RECEPTION[Reception]
    RECEPTION --> MAINHALL[Main Hall]
    MAINHALL --> SECURITY[Security Room]
    SECURITY --> MOVINGBOSS[MovingBoss Room<br/>First Boss Encounter]
    MOVINGBOSS --> OFFICE[Office Room]
    OFFICE --> ELEVATOR[Elevator Room]
    ELEVATOR --> RESEARCH[Research Room]
    RESEARCH --> FLYINGBOSS[FlyingBoss Room<br/>Second Boss Encounter]
    FLYINGBOSS --> SHIPPING[Shipping Room]
    SHIPPING --> STORAGE[Storage Room]
    STORAGE --> SERVER[Server Room]
    SERVER --> TUNNEL[Tunnel Room<br/>Final Corridor]
    TUNNEL --> STATICBOSS[StaticBoss Room<br/>Final Boss Encounter]
    
    STATICBOSS --> WIN{Player Victory?}
    WIN -->|Yes| GOODWIN[GoodWinAnimation<br/>Victory Cutscene]
    WIN -->|No| BADWIN[BadWinAnimation<br/>Defeat Cutscene]
    
    GOODWIN --> END1([Game Complete])
    BADWIN --> END2([Game Over])
    
    %% Casino Access (Special Area)
    FOREST -.->|Optional Access| CASINO[Casino Game Area<br/>Minigames Hub]
    CASINO -.-> FOREST
    
    %% Secret Room Access
    OFFICE -.->|Hidden Access| SECRET[SecretRoom<br/>Hidden Content]
    SECRET -.-> OFFICE
    
    %% Styling for better visibility
    classDef default fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000000
    classDef startEnd fill:#f3e5f5,stroke:#4a148c,stroke-width:3px,color:#000000
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000000
    classDef secret fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px,color:#000000
    
    class START,END1,END2 startEnd
    class WIN decision
    class CASINO,SECRET secret
```



---

