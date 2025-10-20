# Overview 
It includes all test plan that include in sprint 4 for team 6.

# Test list
* BlackholeAttackComponentTest 

* FireballMovementComponentTest

* Boss2HealthPhaseSwitcherTest

* BossDeathComponentTest 


# Testing framework
JUnit 5, Mockito, headless LibGDX (if Scene2D is touched), ServiceLocator stubs (render/resource/time).

# Test environment
Branch: Boss-NPC_improvement

# Test details
## **BlackholeAttackComponentTest**

* update_returnsEarly_whenEntityIsNull: Verifies that update() exits immediately when the component is not attached to any entity.

* update_returnsEarly_whenTargetIsNull: Verifies that update() exits immediately when there is no target entity.

* update_appliesPull_whenWithinRadius: Verifies that the player is pulled toward the blackhole when inside its radius.

* update_doesNotPull_whenOutsideRadius: Verifies that no pull effect occurs when the player is outside the blackhole’s radius.

* update_disposesOnLifetimeExpiry_onlyOnce: Verifies that the blackhole entity is disposed exactly once after exceeding its lifetime, with no repeated disposals afterward.
## **FireballMovementComponentTest**

* movesByVelocityTimesDt_once — Verifies that the fireball moves by velocity * deltaTime during a single update frame.

* noMove_whenDtIsZero — Verifies that the fireball does not move when the delta time is zero.

* accumulatesOverMultipleUpdates — Verifies that movement accumulates correctly across multiple update calls with different delta times.

* constructorCopiesVelocity_inputMutationDoesNotAffect — Verifies that the component copies the input velocity vector so later external mutations do not affect its internal movement.
## **Boss2HealthPhaseSwitcherTest**

* create_playsAngry_whenHpBelowAngry_andTriggersEventOnce — Verifies that when HP ratio is below the angry threshold, the angry animation plays and the event triggers exactly once.

* create_fallsBackToPhase2_ifAngryMissing_butRatioIsAngry — Verifies that if the angry animation is missing, the component safely falls back to the phase2 animation and triggers the corresponding event.

* idle_selected_whenAbovePhase2_or_whenOnlyIdleExists — Verifies that when HP ratio is above the phase2 threshold (or only idle exists), no phase2 or angry animation/event is triggered.

* transitions_phase2_then_angry_and_eventsAreOneShot — Verifies correct stage transitions from idle → phase2 → angry, with each phase event triggered only once.

* update_lazyFetchesComponents_whenInitiallyNull — Verifies that the component safely re-fetches CombatStatsComponent and AnimationRenderComponent if they were initially null during update.
## **BossDeathComponentTest**

* skipWhenAtlasMissing_safeNoCrash — Verifies that when the texture atlas is missing, spawnExplosion() safely skips execution without errors or side effects.

* oneShotDispose_disposeExactlyOnce_whenAnimationFinished — Verifies that the internal OneShotDisposeComponent disposes its entity exactly once when the animation finishes and never again afterward.