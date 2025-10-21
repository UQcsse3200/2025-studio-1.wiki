# Overview 
It includes all test plan that include in sprint 4 for team 6.

# Test list
* BlackholeAttackComponentTest 

* FireballMovementComponentTest

* Boss2HealthPhaseSwitcherTest

* BossDeathComponentTest 

* IndividualCocoonComponentTest

* CocoonSpawnerComponentTest

* BossAttack2Tests 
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
## **IndividualCocoonComponentTest**
* testInit — Verifies that the component initializes correctly with isDestroyed() returning false.
* testDeathEvent — Verifies that the death event triggers cocoon destruction and sets isDestroyed to true.
* testZeroHealth — Verifies that the cocoon is destroyed when health drops to zero during update().
* testPositiveHealth — Verifies that the cocoon is not destroyed when health remains positive.
* testIsDestroyed — Verifies that isDestroyed() correctly returns the component's destruction state before and after death.
* testHitEvent — Verifies that the hit event is handled correctly without causing crashes and does not trigger destruction.
* testMultipleDeath — Verifies that the death handler prevents duplicate disposal when the death event is triggered multiple times.

## **CocoonSpawnerComponentTest**
* testInit — Verifies that the component initializes with correct default values: no cocoons spawned and zero count.
* testInitialState — Verifies that areCocoonsSpawned() returns false, getRemainingCocoonsCount() returns 0, and getActiveCocoons() returns an empty list initially.
* testCreate — Verifies that the create() method executes without errors and the spawning flag remains false until health threshold is reached.
* testDifferentThresholds — Verifies that the component can be constructed with different health thresholds (0.3f, 0.5f) without errors.
* testMultiplePositions — Verifies that the component handles arrays with multiple spawn positions correctly.
* testEmptyPositions — Verifies that the component handles empty position arrays without crashes.
* testGetActiveCocoons — Verifies that getActiveCocoons() returns a defensive copy of the list, not the internal reference.
* testForceCleanup — Verifies that forceCleanupCocoons() executes without errors and clears the cocoon count to zero.
* testDispose — Verifies that dispose() safely cleans up resources and cocoons without throwing exceptions.
* testWithoutCombatStats — Verifies that the component handles missing CombatStatsComponent gracefully during create().
* testUpdateBeforeSpawn — Verifies that calling update() before any spawn flag is set does not cause errors or spawn cocoons prematurely.
## **BossAttack2Tests**
* defaults_whenNoWeaponsStats_orNoDiff_orNoArea: Verifies that when no WeaponsStatsComponent, no difficulty manager, or no GameArea exists,
the method falls back safely to default damage scaling without throwing exceptions.
* successSpawn_registersCountProjectiles_andDefaultDamage: Ensures that EnemyMudRingSprayComponent.spawnRing() successfully creates the expected number of projectiles,
registers each entity through ServiceLocator.getEntityService(), and assigns correct default damage.
* cooldownBlocksSecondSpawn: Tests that once a ring of projectiles has spawned, the component respects the cooldown timer
and prevents immediate second spawns until the cooldown period expires.
* angleOffsetAdvancesBy7DegreesAfterSpawn: Checks that each projectile ring rotation increases by 7 degrees after each activation,
producing the intended spiral-like firing pattern.

## BossAttack1Tests (EnemyMudBallAttack)
Purpose: Targeting, atlas loading, projectile wiring, cooldowns.
* bossattack1tests_noTarget_noSpawn — no target → no spawn.
* bossattack1tests_outOfRange_noSpawn — outside range → no spawn.
* bossattack1tests_missingAtlas_noSpawn_butAttemptsLazyLoad — lazy load attempted; no spawn if still missing.
* bossattack1tests_missingRegions_noSpawn — no frames → no spawn.
* bossattack1tests_successfulSpawn_registersProjectile — registers exactly once; no redundant loads.
* bossattack1tests_cooldownBlocksSecondSpawn — cooldown enforced.
* bossattack1tests_lazyLoadSuccess_thenSpawn — first load missing, then success → spawn.
* bossattack1tests_backoffWhenAtlasMissing_preventsRapidRetries — backoff throttles repeated loads.
* bossattack1tests_projectileWiring_basicComponentsPresent — movement, hitbox/collider, combat stats, weapon stats present; spawns near owner center.

## BossFactoryTest
Purpose: Factory methods attach correct components, layers, and assets.
* createBaseBoss2_hasAnimationAndPhysics — physics + ARC with idle/phase2/angry; touch attack.
* createBoss3_hasTexturesAttacksAndPhases — boss3 phases, combat/weapon stats, reward, protections, mud attacks.
* createFireball_setsProjectileScaleAndLayer — ENEMY_PROJECTILE layer & components present.
* createMissle_setsProjectileScaleAndLayer — as above for missile.
* createWarning_assignsTextureAndPosition — warning marker texture and position.
* createBlackhole_assignsTextureAndPosition — blackhole texture and position.
* createBaseNPC_hasAIAndTouch — base NPC with AI + touch attack.
* getDefaultCocoonPositions_returnsThreePositions — returns 3 defaults.

## Boss3HealthPhaseSwitcherTest
Purpose: Boss3 texture/phase switching responsiveness and safety.
* create_triggersCorrectPhaseWhenSpawningBelow50 — triggers crack50 once at 45%.
* createAndUpdate_doNothingWhenNoCombatStats — no ARC changes without stats.
* update_triggersPhasesAsHealthDropsAcrossThresholds — sequential triggers crack50 → crack40 → crack25 once each.
* update_doesNotRetriggerSamePhaseWhenStayingWithinThreshold — no retriggering within same band.
* doesNotStartAnimationIfAnimNotFound — safe no-op if region missing.
* doesNothingWhenNoPhasesAdded — safe no-op.
* defaultsToOneWhenInvalidMaxHealth — avoids divide-by-zero; no anim start.

## FriendlyNPCFactoryTest
Purpose: NPC factories attach expected behaviours and scales.
* createGuidanceNpc_attachesExpectedComponents — Hover, two-option menu, lead, proximity gate, debug, dialogue, tips, interaction.
* createAssisterNpc_hasDialogueHelpers_andScale — texture, dialogue, assistor task, tips, interaction; scale 1.1.
* createNurseNpc_hasHealingAndTips — healing, tips, interaction.
* createPartner_hasCompanionBehaviours_andScale — follow/shoot/remote open; scale 0.7.
* Extras: sprite scaled checks, partner teleport/move/stop behaviors, nurse attack boost present, etc.

## HoverBobComponentTest
Purpose: Deterministic bobbing anchors and constructor defaults.
* defaultCtor_hasDocumentedDefaults — amplitude 0.1f, speed 2.2f, t=0.
* customCtor_setsAmplitudeAndSpeed — custom values set.
* create_anchorsToInitialY_andDoesNotMoveEntity — create() anchors Y; no immediate movement.
* create_isIdempotent_repeatedCallsDontMoveOrDriftAnchor — idempotent.
* create_afterPositionChange_anchorsToNewY — anchor follows latest Y before create().
* twoEntities_haveIndependentAnchors — no cross-talk.
* xCoordinateNeverTouchedByCreate — X unaffected by create().