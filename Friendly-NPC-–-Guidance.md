# Overview
A floating “Guidance NPC” that gives story hints and micro-objectives. It hovers with a flame loop (robot_fire), opens a simple two-option menu near the player, and can lead the player along predefined waypoints.

## Core loop
* Player approaches → proximity gate unlocks interaction.
* Press Y → menu opens (“Instructions / Lead me there”).
* Press 6 → quick “Instructions” shortcut.
* Choose Lead → NPC moves through waypoints, emitting short lines when starting/finishing.

# Components
* AnimationRenderComponent – plays robot_fire from images/guidance_npc.atlas.
* HoverBobComponent(amplitude=0.08f, speed=2.0f) – subtle vertical bobbing.
* NpcTwoOptionMenuComponent – shows a 2-choice menu; can display instructions or trigger leading.
* NpcLeadComponent(waypoints, speed=2.2f, arriveRadius=0.6f) – moves NPC along a path after begin().
* NpcProximityGateComponent(player, 3f) – returns isPlayerInRange().
* NpcDebugKeyInteractionComponent – debug input: Y to open, 6 to show instructions (when gated).
* NpcDialogueDataComponent – seed lines for the DialogueDisplay.
* DialogueDisplay – UI surface used by the menu (must be on the same entity).
* TipComponent(npc, player, 3f) – light-weight contextual tip helper.
* NpcInterationComponent(player, 3f) – proximity interaction glue (current class name as in code).

## Assets
* images/guidance_npc.atlas containing animation robot_fire.

# Code Samples

# Test

# Known Limitations
* UI dependency: NpcTwoOptionMenuComponent.open()/chooseInstructions() expect DialogueDisplay on the same entity; without it they safely no-op (console log).
* Debug input: NpcDebugKeyInteractionComponent polls Gdx.input; in production, consider routing through your global input system (rebindable actions).
* Movement model: NpcLeadComponent moves via entity.setPosition(...) (no physics body). If your map uses physics collisions, add/drive a physics component instead.
* Time source: HoverBobComponent and NpcLeadComponent rely on ServiceLocator.getTimeSource().getDeltaTime(); ensure a TimeSource is registered in-game.
* Asset contract: Requires images/guidance_npc.atlas with an animation named robot_fire. Make sure it’s pre-loaded via ResourceService before the factory call.
* Naming: NpcInterationComponent class name is as currently in code; if renamed later, update the factory and tests accordingly.