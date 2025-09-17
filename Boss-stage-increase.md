# Overview
## Boss-1(Ground Moving Boss):
Boss1 is a Ground Moving Boss that only can do the ground touching attack.
The initial boss1 has wander, chase, attack three stages. Now there is a fury stage. The fury stage is like an enhanced version of the attack.
## Boss-2(Flying Boss):

## Boss-3(Static Ground Boss):
Boss3 is a powerful enemy that evolves its visual state as the fight progresses.
When the boss’s health drops below defined thresholds, it visually cracks and changes appearance, signaling increased aggression and difficulty.

This mechanic increases the tension of the battle and provides clear feedback to players about the boss’s remaining strength.

# stage transition（Health Threshold Phases）
## Boss1 
Boss1 goes through four main phases based on its current health ratio (currentHealth / maxHealth) and recognition range:
<img width="2048" height="1280" alt="Robot_1" src="https://github.com/user-attachments/assets/8fc97c0e-4253-48e8-b48b-6a4a209a1711" />

### Wonder stage
* initial form
* When the player and the boss exceed the specified recognition radius, they will return to the wandering state

### Chase stage
* When the player is within the boss's chase range, he will transform into a chase(attack) form.

### Attack stage
* Touch attack
* Each collision with the player will cause 5 damage
<img width="658" height="383" alt="image" src="https://github.com/user-attachments/assets/429c3202-481d-4800-8d7c-d57c3478e143" />

### Fury stage
* When the HP is less than 50%, it transforms into a new form and becomes larger, the chase speed becomes faster, and the single damage becomes bigger.
<img width="1015" height="751" alt="image" src="https://github.com/user-attachments/assets/cd667423-f4c4-40a4-b499-1d299fe61d1b" />
## Boss2 
 this boss goes through the Boss stages by 2 stages

### normal stage

in this stage, the boss will use the fireball and blackhole, and has the normal attack
### Attack stage

in this stage, after the boss stage's health has 50% health, the blackhole attack removed, add a new crash attack, 
### angry stage

in this stage, after the boss stage's health has 30% health, the fireball attack removed, add a new missue attack. 
and the boss a

### missile attack

the missle attack is randonly attack, before the attack, there will be a warning to remind the olayer.

## Boss3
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
## Boss1
### BossFuryTask
**Configuration Parameters**

thresholdRatio (float): Health ratio threshold for activation (e.g., 0.5 = 50%).

speedMultiplier (float): Multiplier applied to base movement speed.

damageBonus (int): Additional attack damage granted.

newCooldown (Float): Optional new attack cooldown (seconds).
**BossFactory**
```java
 robot.addComponent(new BossFuryTask(
                0.5f,
                1.5f,
                5,
                0.25f
                ));
```

**Trigger Condition**
* Activated when current health ≤ max health × thresholdRatio.
* Trigger occurs only once per battle and lasts until the end.
```java
    @Override
    public void update() {
        if (triggered) return;
        CombatStatsComponent cs = entity.getComponent(CombatStatsComponent.class);
        if (cs == null || maxHealth <= 0) return;

        if (cs.getHealth() <= maxHealth * thresholdRatio) {
            enterFury();
            triggered = true;
        }
    }
```

**Behavior**
Event
```java
entity.getEvents().trigger("boss:enraged");
```
**Animation**
```java
AnimationRenderComponent animator = entity.getComponent(AnimationRenderComponent.class);
if (animator != null && animator.hasAnimation("fury")) {
    animator.startAnimation("fury");
}
```
**Combat Changes**
```java
WeaponsStatsComponent weapon = entity.getComponent(WeaponsStatsComponent.class);
if (weapon != null) {
    weapon.setBaseAttack(weapon.getBaseAttack() + damageBonus);
    if (newCooldown != null) {
        weapon.setCoolDown(newCooldown);
    }
}
```
**Movement**
```java
PhysicsMovementComponent move = entity.getComponent(PhysicsMovementComponent.class);
if (move != null) {
    move.setSpeed(new Vector2(2.5f * speedMultiplier, 2.5f * speedMultiplier));
}
```
**Size**
```java
final float furyScale = 1.5f;
Vector2 sc = entity.getScale();
entity.setScale(sc.x * furyScale, sc.y * furyScale);
```
**UI Phase Lable**
```java
BossStatusDisplay display = entity.getComponent(BossStatusDisplay.class);
if (display != null) {
    display.setPhase("FURY");
}
```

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