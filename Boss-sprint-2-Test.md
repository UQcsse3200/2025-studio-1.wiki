# Overview
## objective: 
In the boss fix bug, some bug fix is using some Components which has been tested before like the TouchAttackComnponent，so at this time, we do the visble test whether the code good. new component added will be use the Junit test.
In boss stage and the boss improvement, 
Verify the correctness and stability of boss-related core components and AI behaviors in this iteration.


## Test list:
* Damage Reduction (DamageReductionComponent)

* Defense Threshold Trigger (BossDefenseComponent + DamageReductionComponent)

* Intrusive Integration with the Combat System (CombatStatsComponent)

* Chase AI (BossChaseTask)

* Fury Enhancement (BossFuryTask)

* AttackDisabled and cancelprep (BossChargeSkillComponent)

* Robustness (Boss2HealthPhaseSwitcherComponent)

* Behavior correct (BossDeathComponent)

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

## BossChargeSkillComponent
* **update_doesNothing_whenAttackDisabled:** When attack == false, the boss will not charge

* **prep_isCancelled_whenCrashBecomesFalse:** Let the boss enter PREP first, then set crash to false and advance time to verify that it cancels the charge, returns to PATROL, and triggers the boss2:patrol event

## Boss2HealthPhaseSwitcherComponent
* **update_withNoArc_doesNotCrash:** When there is no animation component, update() will not report an error.

* **update_withStatsOnly_emitsNoPhaseEvents:** When there is only health and no animation, health reduction will not trigger phase events.

## BossDeathComponent
* **constructor_clampsInvalidParams_andStillSafeWithoutAtlas:** Correct defensive behavior of BossDeathComponent when no explosion texture/atlas is loaded.

## AttackProtectionComponent
* **triggersNoDamageAfterLimitHits_andBlocksDamage:** After three consecutive real health losses, AttackProtectionComponent triggers damage reduction, and DamageReductionComponent becomes active; call takeDamage(50) within the damage reduction window, and health no longer decreases.

* **healOrSameHealthDoesNotCountAsHit:** Added or unchanged blood volume does not count towards the combo; only a strict drop counts. When a second real blood loss occurs, the damage immunity is activated.

## BossStageComponent
* **stage2_enablesCharge_disablesBlackhole:** Reduce the boss's health from 100 to 50 (entering the second stage). Expected: turn off the black hole (blackhole.attack=false) and turn on the charge (charge.crash=true).

* **stage3_disablesFireball_enablesMissile_disablesCharge:** First reach 50 to enter the second stage, then drop to 30 (enter the third stage), expectation: turn off fireball, turn off black hole, turn on missile (missile.attack=true), turn off charge (charge.attack=false)

## MIssueComponent
* **disabled_timerNotAdvance_noSpawn:** When the Missile component is set to attack=false, the timer does not advance (timer==0) and no missiles are spawned (actives is empty) after calling update().