# Friendly NPC (Basic Work)

## Overview
The Friendly NPC subsystem provides the foundation for all non-hostile character interactions in the game.
It introduces core components for player–NPC interaction, dialogue display, and proximity-based tips.
Built using the Entity Component System (ECS) architecture, it ensures modularity, scalability, and clear separation between logic, data, and UI.

## UML Class Diagram

### TipComponent — Handles proximity hints for interaction.
### NpcInterationComponent — Detects player proximity and manages input to trigger dialogues.
### NpcDialogueDataComponent — Stores dialogue content (speaker name, portrait path, and text lines).
### DialogueDisplay — Displays dialogue UI and manages user input (click to continue).

Blue arrows represent composition (attached to same Entity).
Green arrows represent runtime dependencies (e.g., player reference, services, factories).

## Interaction Flow

### 1. Tip Display Flow
1. TipComponent measures the distance between the player and the NPC.
2. When the player is within the triggerDist, it spawns a tip entity using FriendlyNPCFactory.createTip().
3. When the player leaves the range, the tip is unregistered and disposed.

### 2. Dialogue Interaction Flow
1. NpcInterationComponent checks distance and input every frame.
2. If [F] is pressed within range:
   - The dialogue UI binds data from NpcDialogueDataComponent.
   - The dialogue box is displayed with the first line.
   - Event "npcDialogueStart" is triggered.
3. Clicking the dialogue box advances lines; when finished, it hides and triggers "npcDialogueEnd".
4. Pressing [ESC] at any time closes the dialogue.

## Core Components

### TipComponent
Handles showing and hiding a visual tip when the player is near an NPC.

#### Key Methods
- update() — Checks distance, spawns or removes tip entity.
- Uses FriendlyNPCFactory.createTip() to create tip entity.

#### Behavior Summary
- Shows a tip when distance <= triggerDist.
- Removes the tip when distance > triggerDist.

### NpcInterationComponent
Detects interaction keys and distance to manage NPC dialogues.

#### Key Fields
- Entity player
- float triggerDist
- int interactKey (default = Input.Keys.F)

#### Behavior
- If out of range → hides dialogue.
- If [F] pressed → binds data and starts dialogue.
- If [ESC] pressed → hides dialogue and ends session.

#### Events Triggered
- "npcDialogueStart"
- "npcDialogueEnd"

### NpcDialogueDataComponent
Stores dialogue content for display.

#### Fields
- String name — NPC’s name.
- String portraitPath — Image path for portrait (optional).
- String[] lines — Dialogue text lines.

#### Methods
- getName(), getPortraitPath(), getLines() — Return immutable copies.
- isEmpty() — Checks if dialogue is empty.

#### Purpose
Separates data from logic, ensuring dialogue content is reusable and testable.

### DialogueDisplay
Responsible for creating and rendering the dialogue box UI.

#### Behavior
- Builds dialogue box on create().
- Displays dialogue text and advances with clicks.
- Handles [ESC] for closing.
- Automatically logs and prevents crashes on missing assets or nulls.

#### Main Methods
- bindData(NpcDialogueDataComponent data) — Loads NPC dialogue lines.
- showFirst() — Displays the first dialogue line.
- nextOrHide() — Advances to the next line or closes the box.
- hide() / show() — Manage visibility.
- enableClickToNext() — Registers click listener for advancing text.

## Design Patterns Used
1. **Component Pattern (ECS)**  
   Each behavior (dialogue, tip, interaction) is implemented as an independent component attached to the NPC entity.
2. **Factory Pattern**  
   FriendlyNPCFactory.createTip() centralizes creation of the tip entity, ensuring consistency and reusability.
3. **Observer Pattern**  
   Events ("npcDialogueStart", "npcDialogueEnd") allow other systems (e.g., quests, sounds) to react dynamically.
4. **Defensive UI Design**  
   DialogueDisplay includes internal error handling and ensures safe operation even when assets or stages are missing.

## Usage Example
```java
Entity npc = new Entity()
  .addComponent(new NpcDialogueDataComponent(
      "Ava",
      "images/portraits/ava.png",
      new String[]{
        "Welcome to the Lab!",
        "Press F to chat, click to continue.",
        "Stay safe out there!"
      }))
  .addComponent(new DialogueDisplay())
  .addComponent(new TipComponent(npc, player, 2.5f))
  .addComponent(new NpcInterationComponent(player, 2.5f, Input.Keys.F));

npc.setPosition(10f, 5f);
ServiceLocator.getEntityService().register(npc);
```

## Assets and Integration

### Required Assets
- images/NpcDialogue.png — Dialogue box background.
- images/portraits/*.png — NPC portraits (optional).
- images/tip/*.png — Tip icons (optional).

### Dependencies
- RenderService.getStage() must be initialized before DialogueDisplay.create().
- ResourceService preloads dialogue and tip textures.

### Performance
- Components are lightweight.
- Fonts are instantiated once per UI creation.
- Tips and dialogues only spawn/unspawn when necessary.

## Testing Strategy

### Unit Tests
#### TipComponent
- Spawns tip when player enters range.
- Removes and disposes tip when player leaves range.

#### NpcInterationComponent
- [F] shows dialogue and triggers "npcDialogueStart".
- [ESC] hides dialogue and triggers "npcDialogueEnd".

#### NpcDialogueDataComponent
- Verifies null safety and defensive copying.

#### DialogueDisplay
- showFirst() displays first line correctly.
- nextOrHide() cycles through all lines and hides properly.

### Integration Tests
- Combined behavior: tip appears → [F] starts dialogue → clicking advances → [ESC] closes.
- Verifies correct event flow (npcDialogueStart → npcDialogueEnd).

## Known Limitations
- Portrait rendering is stored but not yet drawn in dialogue UI.
- No localization system (currently hardcoded English strings).
- Accessibility (font size, color contrast) improvements planned.
- Input system only supports keyboard (Input.Keys.F).

## Future Extensions
- Add branching dialogues and quest integration.
- Display portrait images inside dialogue box.
- Add voice or sound feedback for interactions.
- Enable controller or mouse interaction.
- Expand companion behavior system using similar structure.

## Conclusion
The Friendly NPC subsystem establishes the foundation for all interactive non-hostile characters.
It cleanly separates data, logic, and UI, providing flexibility for future expansion such as quests, shops, or companions while maintaining a lightweight and reliable structure.

