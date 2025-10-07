# Teleportation System

This document covers the in‑world teleporter entity, its UI, activation animation, and interaction rules.

## Goals
Provide an immersive, progression‑aware fast‑travel entry point that:
- Lists only previously discovered areas (rooms/floors).
- Uses a static idle sprite until activated (performance friendly / visual clarity).
- Plays a one‑shot activation animation prior to room transition.
- Cleanly coexists with the pause (ESC) menu without input conflicts.

## High‑Level Flow
1. Player approaches teleporter (within activation radius).
2. Player presses `E` → Teleporter menu opens (populated from `DiscoveryService`).
3. Player selects a destination → Menu closes; activation animation begins; short delay timer starts.
4. Delay expires → `GameArea.transitionToArea(destination)` is invoked.
5. Teleporter returns to idle state (static frame visible, animation stopped).

## Key Classes
| Class | Responsibility |
|-------|----------------|
| `TeleporterFactory` | Creates the teleporter entity, loads atlas, assembles components, sets scale. |
| `TeleporterComponent` | Core logic: proximity check, menu visibility, ESC handling, activation delay, transition. |
| `TeleporterMenuUI` | Scene2D UI listing discovered destinations, styled consistent with main/pause menu. |
| `TeleporterIdleRenderComponent` | Renders a static (single frame) teleporter image during idle. |
| `AnimationRenderComponent` | Holds activation animation frames (atlas); only runs during teleport activation. |

## Factory Usage
```java
Entity teleporter = TeleporterFactory.createTeleporter(new Vector2(15f, 4f));
spawnEntity(teleporter);
```
Atlas referenced: `foreg_sprites/teleporter1-Sheet.atlas` (animation key: `teleporter1`).

## TeleporterComponent Details
Constants:
- `ACTIVATION_RADIUS = 2.5f` – Squared distance used for proximity.
- `TELEPORT_DELAY = 0.65f` seconds – Duration activation animation plays before transition.

State Fields:
- `menuVisible` – Tracks if UI open.
- `teleporting` / `teleportTimer` – Activation timing.
- `pendingDestination` – Target area key.
- `baseScale` – Saved to restore original size (no scaling FX now, but future‑proofed).

Important Methods:
| Method | Purpose |
|--------|---------|
| `create()` | Ensures idle component visible; stops any leftover animation. |
| `update()` | Handles input: open/close menu, ESC consumption, activation timing. |
| `startTeleport(String dest)` | Begin activation (validate, set timer, start animation, hide menu). |
| `updateActivation()` | Count down teleport timer; triggers `performTeleport()` when complete. |
| `performTeleport()` | Stops animation, restores idle, calls `GameArea.transitionToArea()`. |
| `wasEscConsumedThisFrame()` | Static helper so main screen can suppress pause trigger. |

## UI (TeleporterMenuUI)
Construction:
- Full‑screen dimmer (semi‑transparent black) added behind central panel.
- Central panel with title `Teleporter`, scrollable list of buttons, close button with ESC indicator.
- Buttons created from discovered set each `refresh()` call (sorted lexicographically).

Behaviour:
- Hidden by default (`setVisible(false)`).
- `refresh()` invoked right before showing to ensure newly discovered areas appear.
- Button click calls `teleporter.startTeleport(areaName)`.
- ESC key while visible: closes menu and marks ESC consumed (prevents pause menu opening). 

Styling Alignment:
- Uses the same `LabelStyle` key `title` as other major menus.
- Shared neon/rounded button theme (via `NeonStyles`).

## Idle vs Animation Rendering
- Idle rendering uses `TeleporterIdleRenderComponent` with region `teleporter1` (first frame of atlas sequence or a named static region).
- Activation uses `AnimationRenderComponent` with animation key `teleporter1` (PlayMode.LOOP). It is started only in `startTeleport` and stopped in `performTeleport`.
- No continuous looping animation while idle to reduce distraction and draw calls.

## Area Transition Integration
`performTeleport()` calls:
```java
var area = ServiceLocator.getGameArea();
if (area != null) {
  area.transitionToArea(pendingDestination);
}
```
This relies on `GameArea.transitionToArea(String)` mapping destination keys to concrete area creation routines.

## Discovery Coupling
Teleporter menu content is derived entirely from `DiscoveryService.getDiscovered()`. If that set is empty, the UI prints a placeholder message. This ensures consistent gating with the `travel` terminal command.

## ESC Handling Mechanism
Static flag pattern:
- `TeleporterComponent.markEscConsumed()` called only when ESC actively closes the teleporter menu.
- Main game screen checks `TeleporterComponent.wasEscConsumedThisFrame()` to decide whether to ignore the same ESC press for pause menu purposes.
- `resetEscConsumed()` invoked at start of each frame (see main screen update) to clear flag.

## Scaling & Visual Adjustments
- Base width currently set to `1.1f` world units; aspect ratio preserved using the first atlas frame dimensions.
- To globally resize, adjust `BASE_WIDTH` in `TeleporterFactory` or add configuration via JSON asset if required later.

Example pseudo-test for activation timing:
```java
TeleporterComponent tp = new TeleporterComponent();
// attach to entity with GameTime stub returning fixed delta
// call startTeleport("Research"); loop update until > TELEPORT_DELAY
// assert transition invoked exactly once
```

## Troubleshooting
| Symptom | Cause | Resolution |
|---------|-------|-----------|
| Menu won't open | Not within radius OR missing `DiscoveryService` | Check distance; ensure service registered. |
| Button click logs missing component | `TeleporterMenuUI` not attached to same entity | Use factory or add both components to same entity in correct order. |
| Animation never plays | Wrong atlas key (`teleporter1` missing) | Verify atlas file; reload assets; ensure factory adds animation. |
| Pause menu opens after closing teleporter | ESC not consumed | Confirm ESC handling and main screen suppression logic. |

