# Overview
The Friendly Companion System introduces autonomous and semi‑autonomous partner entities that support the player in combat and exploration. 
It provides follow, assist, and remote‑control functionalities, enabling companions to track player movement, fire projectiles, and toggle between manual or automatic behaviors. 
The system is implemented using modular ECS components for flexibility and ease of integration across different maps or missions.

# UML 
<img width="1350" height="1562" alt="image" src="https://github.com/user-attachments/assets/9e96e191-7dbf-4d8b-8b2d-2bb3c1b14f67" />

The UML diagram shows how each component interacts within the system:

- `PartnerFollowComponent` — Movement synchronization and teleport logic.
- `AutoCompanionShootComponent` — Automatic target scanning and projectile firing.
- `CompanionFollowShootComponent` — Responds to player-issued shooting commands.
- `CompanionControlPanel` — UI overlay for toggling companion behaviors.
- `RemoteOpenComponent` — Keyboard-based control to show/hide the panel.
- `AssistorTaskComponent` — Creates a partner NPC upon dialogue completion.

**Relationships**
- Blue arrows represent composition (attached to the same entity).
- Green arrows represent service or event dependencies (`ServiceLocator`, `EntityService`, `PlayerEvents`).

# Core Architecture
### Architecture Summary
Each companion-related behavior is encapsulated in an independent ECS component. 
The system integrates tightly with existing gameplay services such as the `EntityService`, `RenderService`, and `PlayerEvents`. 
UI operations are decoupled from game logic using event-based triggers.

### Core Services
- `ServiceLocator` — Provides global access to shared systems such as player, rendering, and entity management.
- `EntityService` — Registers or unregisters in-game entities such as projectiles, partners, and UI elements.
- `RenderService` — Handles stage and UI layering for the control panel.

# Component Responsibilities

### PartnerFollowComponent
#### Purpose
Keeps a companion positioned near the player, automatically teleporting when far away and walking closer when within a moderate range.

#### Key Fields
- `Entity player` — The player reference to follow.
- `boolean move` — Whether movement is active.

#### Key Methods
- `update()` — Continuously adjusts the companion’s position relative to the player.
- `setMove(boolean)` — Enables or disables following.
- `isMove()` — Returns the current follow state.

### AutoCompanionShootComponent
#### Purpose
Enables autonomous ranged attacks on nearby enemies. Scans for valid targets periodically and fires projectiles when within range.

#### Key Fields
- `float cooldown` — Minimum time between shots.
- `float range` — Maximum detection distance.
- `boolean attack` — Whether auto‑attack mode is enabled.

#### Key Methods
- `update()` — Manages cooldowns and target scanning cycles.
- `findTarget(Vector2, float)` — Locates the nearest valid enemy entity.
- `tryAutoShoot()` — Spawns and fires a projectile toward a detected target.
- `setAttack(boolean)` — Toggles automatic attack behavior.

### CompanionFollowShootComponent
#### Purpose
Enables semi‑manual attacks, allowing the companion to shoot when the player issues a “shoot order.”

#### Key Fields
- `boolean attack` — Indicates if the companion should respond to player orders.
- `float cooldown` — Cooldown time between shots.

#### Key Methods
- `onShootOrder(Vector2 world, Vector2 dir)` — Fires toward the direction issued by the player.
- `setAttack(boolean)` — Enables or disables command‑based attacks.
- `cooldown(float seconds)` — Adjusts cooldown time dynamically.

### CompanionControlPanel
#### Purpose
Provides an in‑game remote interface to toggle follow and attack modes. Implemented as a lightweight Scene2D UI overlay.

#### Key Fields
- `CheckBox follow` — Enables/disables movement tracking.
- `CheckBox attack` — Switches between auto and manual attack modes.

#### Key Methods
- `attach(Stage, Entity)` — Attaches the panel to the UI stage for a given companion.
- `updateToggleStates()` — Synchronizes UI state with component values.
- Internal listeners invoke `PartnerFollowComponent.setMove()` and `AutoCompanionShootComponent.setAttack()` on toggle.

### RemoteOpenComponent
#### Purpose
Manages keyboard input (default key: C) to open or close the companion control panel.

#### Key Fields
- `Actor panel` — Reference to the active UI panel.
- `int key` — Keyboard key binding.

#### Key Methods
- `update()` — Detects key press and toggles the panel.
- `dispose()` — Ensures proper cleanup of UI components when entity is removed.

### AssistorTaskComponent
#### Purpose
Listens for dialogue completion events and spawns a friendly partner entity afterward.

#### Key Fields
- `Entity player` — Player to associate the partner with.

#### Key Methods
- `onDialogueEnd()` — Called when “npcDialogueEnd” event is received; spawns a partner entity via `FriendlyNPCFactory.createPartner()`.

# Special Implementations
### Event‑Driven Partner Creation
`AssistorTaskComponent` listens to `npcDialogueEnd` to trigger companion spawning, enabling dynamic recruitment after story interactions.

### Dual Attack Modes
`CompanionControlPanel` synchronizes two shooting systems — automatic (`AutoCompanionShootComponent`) and command‑based (`CompanionFollowShootComponent`).  
This design allows seamless switching between hands‑off support and tactical control.

### Failsafe Behavior
`PartnerFollowComponent` uses teleportation when distance > 5 m to prevent desynchronization, ensuring companions never get stuck off‑screen.

### UI Integration
The `RemoteOpenComponent` ensures the control panel can be toggled on demand without interfering with gameplay, providing quick adjustments during combat or exploration.
