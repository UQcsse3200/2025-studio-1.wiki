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
## Spawning of npc
```java
private void spawnGuidanceNpc() {
        var waypoints = List.of(new Vector2(12f, 7f), new Vector2(18f, 7f), new Vector2(25f, 12f));
        Entity guide = FriendlyNPCFactory.createGuidanceNpc(player, waypoints);

        spawnEntityAt(guide, new GridPoint2((int) player.getPosition().x + 2, (int) player.getPosition().y), true, true);

        AnimationRenderComponent arc = guide.getComponent(AnimationRenderComponent.class);
        arc.startAnimation("robot_fire");   // start anim
        guide.setScale(1.2f, 1.2f);       // pick a size you like
    }
```
## What the factory attaches
```java
TextureAtlas atlas = ServiceLocator.getResourceService()
                .getAsset("images/guidance_npc.atlas", TextureAtlas.class);

AnimationRenderComponent arc = new AnimationRenderComponent(atlas);
arc.addAnimation("robot_fire", 0.12f, Animation.PlayMode.LOOP);

Entity npc = new Entity()
        .addComponent(arc)
        .addComponent(new HoverBobComponent(0.08f, 2.0f))
        .addComponent(new NpcTwoOptionMenuComponent())
        .addComponent(new NpcLeadComponent(List.of(
               new Vector2(12f, 7f),
               new Vector2(18f, 7f),
               new Vector2(25f, 12f)
        ), 2.2f, 0.6f))
        .addComponent(new NpcProximityGateComponent(player, 3f))
        .addComponent(new NpcDebugKeyInteractionComponent())
        .addComponent(new NpcDialogueDataComponent(
                 "Guide!", "", new String[]{
                 "Welcome, pilot.",
                 "Follow the beacons to reach the safe zone.",
                 "Ping me if you need directions again."
        }))
        .addComponent(new DialogueDisplay());
```

## Tuning knobs
* Hover: HoverBobComponent(amplitude, speed) – increase amplitude for a more obvious float.
* Interaction: NpcProximityGateComponent(..., radius) – change 3f if you want tighter/looser gating.
* Leading: NpcLeadComponent(waypoints, speed, arriveRadius) – raise speed for a snappier escort; adjust arriveRadius for waypoint tolerance.

# Test
## Minimal, headless-safe tests live under:
```java
source/core/src/test/com/csse3200/game/entities/factories/characters/FriendlyNPCFactoryTest.java
source/core/src/test/com/csse3200/game/components/friendlynpc/*.java
```

## What they cover
* Factory attaches expected components and scales.
* Proximity logic math (NpcProximityGateComponent).
* Menu actions safe without UI; chooseLead() calls NpcLeadComponent.begin().
* Debug keys call menu actions when gated (Gdx input mocked).
* Hover/Lead sanity without real time or rendering (no engine boot needed).

## Run
```java
./gradlew clean build run
```

# Known Limitations
* UI dependency: NpcTwoOptionMenuComponent.open()/chooseInstructions() expect DialogueDisplay on the same entity; without it they safely no-op (console log).
* Debug input: NpcDebugKeyInteractionComponent polls Gdx.input; in production, consider routing through your global input system (rebindable actions).
* Movement model: NpcLeadComponent moves via entity.setPosition(...) (no physics body). If your map uses physics collisions, add/drive a physics component instead.
* Time source: HoverBobComponent and NpcLeadComponent rely on ServiceLocator.getTimeSource().getDeltaTime(); ensure a TimeSource is registered in-game.
* Asset contract: Requires images/guidance_npc.atlas with an animation named robot_fire. Make sure it’s pre-loaded via ResourceService before the factory call.
* Naming: NpcInterationComponent class name is as currently in code; if renamed later, update the factory and tests accordingly.