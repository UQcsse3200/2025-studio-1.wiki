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

# Boss 3 Test plan
## Scope & Objectives
Validate that Boss3HealthPhaseSwitcher:
* Computes health ratio correctly and switches phases when thresholds are crossed.
* Swaps rendering from TextureRenderComponent (TRC) to AnimationRenderComponent (ARC) on the first transition, preserving entity scale.
* Starts only the correct animation once per phase and never re-triggers the same phase.
* Behaves safely under edge conditions (missing stats, zero max HP, missing animations/atlas).

## Test Environment
* JUnit 5 + Mockito (static mocking for ServiceLocator).
* No LibGDX runtime required; use mocks for ResourceService, TextureAtlas, AnimationRenderComponent, TextureRenderComponent.
* Deterministic unit tests; no timing dependencies.

## Fixtures & Common Setup
* Mock ServiceLocator.getResourceService() → mock ResourceService.
* ResourceService.getAsset(<atlasPath>, TextureAtlas.class) returns a dummy TextureAtlas.
* Fresh Entity with a known setScale(2f,2f) for tests that verify scale preservation.
* Helper to build switcher with phases: 0.50 → crack50, 0.40 → crack40, 0.25 → crack25.

## Test Cases (Core)
Already covered by your tests:
1. Spawn below 50% triggers correct phase
  * create_triggersCorrectPhaseWhenSpawningBelow50 — expects crack50 only.
2. No CombatStats → no animation
  * createAndUpdate_doNothingWhenNoCombatStats — ratio defaults to 1.0; no start.
3. Sequential threshold drops trigger in order
  * update_triggersPhasesAsHealthDropsAcrossThresholds — 50 → 40 → 25 once each.
4. No re-trigger within same band
  * update_doesNotRetriggerSamePhaseWhenStayingWithinThreshold.

## Pass/Fail Criteria
* Pass: Expected animation(s) started exactly once, correct components toggled, no unexpected starts, and no crashes under edge mocks.
* Fail: Any missing/extra startAnimation, ARC/TRC not toggled as specified, scale not preserved, or unhandled exception from atlas/animation lookup.

## Out of Scope (Unit level)
* Visual correctness of atlas frames.
* Integration with other components (e.g., attack frequency changes).
* Asset loading timing in real LibGDX runtime (covered by integration tests).

# Summary
Boss3’s stage increase system adds tension, clarity, and pacing to the fight.
* It’s implemented using the Boss3HealthPhaseSwitcher component.
* Animations are triggered at health thresholds (50%, 40%, 25%).
* The system swaps the rendering component seamlessly from static textures to animated cracking states.