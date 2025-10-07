# Overview 
Validate core correctness and stability of Friendly NPC components created by FriendlyNPCFactory (dialogue flow, event emission, healing, tips, simple AI/follow).

# Test list
* Dialogue data ( NpcDialogueDataComponent )

* Dialogue UI end contract ( DialogueDisplay )

* Interaction gate ( NpcInterationComponent ) 

* Healing trigger on end ( NpcHealingComponent )

* Tip proximity UI ( TipComponent )

* AssistorTaskComponentTest

* AutoCompanionShootComponentTest

* CompanionControlPanelTest

* CompanionFollowShootComponentTest

* PartnerFollowComponentTest

* RemoteOpenComponentTest

# Testing framework
JUnit 5, Mockito, headless LibGDX (if Scene2D is touched), ServiceLocator stubs (render/resource/time).

# Test environment
Branch: npc-improved

# Test details
## **DialogueDisplayTest**

* Lifecycle is safe (create/show/hide/dispose) and tolerant of missing/null services/data.

* Advancing dialogue reaches the end and emits npcDialogueEnd once.

* Click-to-advance wiring happens once (no duplicate listeners).

* Internal state (speaker/lines) caches correctly; resources are disposed safely.
## **NpcHealingComponentTest**

* On npcDialogueEnd, the player is healed by the configured amount.

* Optional cooldown prevents rapid repeat heals.

* Safe no-op when player is null, lacks CombatStatsComponent, or is dead.

* Multiple ends → multiple heals (unless cooldown blocks).
## **AssistorTaskComponentTest**
* Registers listener on npcDialogueEnd

* Confirms correct event and listener

* Creates partner entity on dialogue end

* Moves partner to NPC position

* Registers partner into EntityService

* Ensures idempotent event behavior

* Uses mock objects for independence

## **AutoCompanionShootComponentTest**
* create() binds player from ServiceLocator and update() reads time source

* Chooses the nearest alive enemy as target

* Spawns bullet via ProjectileFactory using player’s current weapon stats

* Positions bullet at entity center minus half size

* Uses gameArea.spawnEntity when present; falls back to EntityService.register when GameArea is null

* Fires projectile with correct direction and speed = 5f

* Triggers self event "fired" after firing

* Cooldown prevents immediate consecutive shots

* Does nothing when attack is disabled (setAttack(false))

* Does nothing when no valid target (e.g., enemy dead)
## **CompanionControlPanelTest**

* attach() returns null when Stage is null

* ServiceLocator is never accessed when Stage is null

* attach() returns null when Entity is null

* ServiceLocator is never accessed when Entity is null

* Tests only early-return branches to stay headless and avoid UI/texture dependencies

## **CompanionFollowShootComponentTest**
* On create(), binds "player_shoot_order" listener to current player
* Rebinds to new current player after player change during update()
* With GameArea, bullet is spawned via gameArea.spawnEntity
* Uses world - selfCenter as fire direction when non-zero
* Fire speed is fixed at 5f
* Triggers host event "fired" after firing
* Cooldown prevents immediate refire; update() time accumulation re-enables firing
* Without GameArea, registers bullet via EntityService.register
* When world == selfCenter, falls back to playerDir for direction
* Early return with attack=false; no bullet creation/firing
* Early return when weapon stats are null; no bullet creation/firing
* Accessors: isAttack defaults to false, setAttack works; cooldown(x) is fluent and returns this

## **PartnerFollowComponentTest**
* Early return with player == null; no movement
* Movement disabled via setMove(false) results in no movement
* Teleports to player when distance > 5 (offset +0.8, 0)
* Stops when distance ≤ 1
* Moves toward player when distance ∈ (1, 5]
* Uses ServiceLocator time delta (dt) for movement
* Falls back to default dt = 0.016 on exception
* Movement speed is 8 (displacement = 8 × dt)
* Accessors: isMove() defaults to true; setMove() toggles movement
## **RemoteOpenComponentTest**
* No key press → does nothing; no calls to ServiceLocator/CompanionControlPanel
* First key press with valid Stage creates and stores panel
* Panel creation delegates to CompanionControlPanel.attach(stage, owner)
* If panel already on a Stage, key press removes it from stage
* On removal path, attach() is not called again
* When Stage is null, key press does not create a panel
* dispose() removes existing panel and clears internal reference
* Panel reference is set on create and cleared on remove/dispose
* Accesses RenderService.getStage() only when toggling is attempted
* Toggle behavior is driven by Gdx.input.isKeyJustPressed(...)

# Pass / Fail criteria
## Pass criteria:
* No test throws; expected event (npcDialogueEnd) is emitted exactly once at the end；

* Internal state caching (speaker/lines, index) behaves as specified; 
* Listener wiring is not duplicated; 
* Resources are disposed.
## Fail criteria:
Any unexpected exception, missing end event after final advance, duplicated listener wiring, or leaked/disposed resources mismatch.
## Summary


