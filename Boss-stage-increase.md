# Overview
## Boss-3(Static Ground Boss):
Boss3 is a powerful enemy that evolves its visual state as the fight progresses.
When the boss’s health drops below defined thresholds, it visually cracks and changes appearance, signaling increased aggression and difficulty.

This mechanic increases the tension of the battle and provides clear feedback to players about the boss’s remaining strength.

# Health Threshold Phases
Boss3 transitions through three main phases based on its current health ratio (currentHealth / maxHealth):
## Phase 1 (≤ 50%)
* Boss begins to visually crack.
* Animation: phase1
## Phase 2 (≤ 40%)
* Cracks deepen and more visual damage is shown.
* Animation: phase2
## Phase 3 (≤ 25%)
* Boss is heavily cracked and unstable.
* Animation: phase3

Each phase corresponds to a different animation in the boss3_phase2.atlas file.
<img width="1000" height="600" alt="34dbb648-d2ba-4f0c-92e6-eefa3c361023 copy" src="https://github.com/user-attachments/assets/556441eb-34ce-4e83-9471-bac47efca7d7" />

# Implementation Details
## Boss3HealthPhaseSwitcher Component
* Handles phase transitions dynamically.
* Monitors the boss’s health ratio every frame.
* When a threshold is crossed:
  * Disables the static TextureRenderComponent.
  * Enables the AnimationRenderComponent.
  * Plays the relevant cracking animation.
Key thresholds are sorted and applied immediately on creation, in case the boss spawns below full health.

## Boss3 Entity Setup (createBoss3)
The boss is configured with:
* Combat stats: 500 HP, attack damage based on config.
* Rendering:
  * Static PNG at full health.
  * Phase animations from boss3_phase2.atlas.
* Attack Components:
  * EnemyMudBallAttackComponent (CPU/tech-based projectile).
  * EnemyMudRingSprayComponent (radial spray attack).
* Phase Switching:
  * Boss3HealthPhaseSwitcher manages transitions at 50%, 40%, and 25% health.

# Visual Feedback for Players
* Above 50% health: Boss looks stable, static image.
* 50%–40% health: Cracks begin to show.
* 40%–25% health: Damage intensifies, cracks spread.
* Below 25% health: Boss is heavily damaged, signaling near defeat.
This progressive cracking effect ensures players can read the boss’s state without needing the UI.

# Test plan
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

## Additional Tests to Add (Recommended)
A. Rendering/ARC lifecycle
* Creates ARC + disables TRC when first triggering
  * Given: TRC present, no ARC.
  * When: drop below 50%.
  * Then: TRC setEnabled(false) called, ARC added, startAnimation("crack50"), and entity scale preserved (verify entity.getScale() after arc.scaleEntity() equals initial).
* Uses existing ARC if present (no new ARC created; you partially cover this—add explicit negative verify on adding components).
B. Atlas/Animation robustness
* Animation missing
  * ARC returns hasAnimation("crack50") = false.
  * Expect: no startAnimation call (and no exception).
* Atlas path mismatch / null atlas
  * Mock getAsset to return null or throw; ensure no crash (function exits gracefully).
  * (If current code would NPE, document as known limitation or add guard.)
C. Threshold ordering & equality
* Out-of-order addPhase
  * Add phases in random order; verify first trigger still picks the highest crossed threshold due to sorting.
* Exact boundary equals threshold
  * Health ratio exactly 0.50/0.40/0.25 triggers transition.
* Duplicate thresholds
  * Two phases with same threshold (e.g., 0.40 with different names). Verify first match only (document intended behavior).
D. Health oscillation / increases
* Health goes back up
  * After crossing 0.50, increase ratio above 0.50; verify no reverse or re-trigger.
* Zero or invalid max health
  * getMaxHealth() == 0 (or negative) → ratio treated as 1.0; no trigger.
E. Immediate lower-than-multiple-thresholds spawn
* Spawn at 0.20 → should take lowest threshold’s animation (crack25) on create() only (not 50 then 40 then 25).
F. Performance/Idempotence
* Many updates in same phase
  * Call update() N times without health change; verify no additional calls to startAnimation.
G. Resource flags
* ARC dispose flag preserved
  * When ARC is created by switcher, setDisposeAtlas(false) is called.
## Suggested Test Method Names
* swap_createsArcDisablesTrcAndPreservesScale_onFirstTrigger()
* swap_usesExistingArc_doesNotCreateAnotherArc()
* apply_skipsWhenAnimationMissing()
* create_handlesNullAtlas_gracefulNoCrash() (or document limitation)
* phases_sortingStillTriggersCorrectPhase_whenAddedOutOfOrder()
* threshold_exactBoundary_triggers()
* threshold_duplicate_noMultipleTriggers()
* health_increase_noReverseTransitions()
* ratio_maxHealthZero_treatedAsFull_noTriggers()
* create_spawningWellBelowAllThresholds_triggersDeepestPhaseOnly()
* update_idempotentWithinPhase_noExtraStarts()
* arc_created_setsDisposeAtlasFalse()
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