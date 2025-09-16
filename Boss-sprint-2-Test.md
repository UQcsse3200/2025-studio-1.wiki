# Overview
## objective: 
Verify the correctness and stability of boss-related core components and AI behaviors in this iteration.
## Test list:
* Damage Reduction (DamageReductionComponent)

* Defense Threshold Trigger (BossDefenseComponent + DamageReductionComponent)

* Intrusive Integration with the Combat System (CombatStatsComponent)

* Chase AI (BossChaseTask)

* Fury Enhancement (BossFuryTask)

## Testing framework: 
JUnit, Mockito, built-in GameExtension, ServiceLocator, physics/rendering/time service stubs.

# Test environment
branch: boss-fix

# Test detail
## DamageReductionComponentTest
* **inactive_keepsIncoming:** When inactive: Damage remains unchanged

* **fullImmunity_returnsZero:** Full damage reduction: Returns to 0

* **partialReduction_rounds:** Partial damage reduction: Rounds correctly

* **expiresImmediately_whenDurationZero:** Zero duration: Transitions to the next frame

## BossDefenseComponentTest
* **triggersAtThreshold_andExpiresNextUpdate:** Damage immunity is triggered when health ≤ threshold. If the duration is 0, it expires immediately.

## CombatStatsComponentTest
* **reduceIncomingDamage:** Verify that the combat system can correctly avoid damage when called

## BossChaseTaskTest
* **shouldNotStartWhenTargetIsAbove:** Target above → Do not pursue

* **shouldStopWhenTargetBecomesAboveWhileActive:** Target moves above during pursuit → Stop

* **shouldMoveTowardsTargetWhenBelowAndInView:** Target below within visual range → Approach

## BossFuryTaskTest
* **triggersOnce_IncreasesAttack_AndScalesUp:** When HP ≤ threshold, a rage is triggered (increased attack power + enlarged scale)

* **doesNotTrigger_WhenAboveThreshold:** Not triggered when above the threshold

