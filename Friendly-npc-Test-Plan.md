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

## **AutoCompanionShootComponentTest**

## **CompanionControlPanelTest**

## **CompanionFollowShootComponentTest**

## **PartnerFollowComponentTest**

## **RemoteOpenComponentTest**

# Pass / Fail criteria
## Pass criteria:
* No test throws; expected event (npcDialogueEnd) is emitted exactly once at the end；

* Internal state caching (speaker/lines, index) behaves as specified; 
* Listener wiring is not duplicated; 
* Resources are disposed.
## Fail criteria:
Any unexpected exception, missing end event after final advance, duplicated listener wiring, or leaked/disposed resources mismatch.
## Summary


