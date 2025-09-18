# Overview
## Boss-1(Ground Moving Boss):
Boss1 is a Ground Moving Boss that only can do the ground touching attack.
The initial boss1 has wander, chase, attack three stages. Now there is a fury stage. The fury stage is like an enhanced version of the attack.
## Boss-2(Flying Boss):
Boss2 is a Flying Moving Boss that have the Remote attack.
The first boss has wander task， the second stage has crash task. the third boss stage has missile attack.
each stage have new boss attack.
## Boss-3(Static Ground Boss):
Boss3 is a powerful enemy that evolves its visual state as the fight progresses.
When the boss’s health drops below defined thresholds, it visually cracks and changes appearance, signaling increased aggression and difficulty.

This mechanic increases the tension of the battle and provides clear feedback to players about the boss’s remaining strength.

# stage transition（Health Threshold Phases）
## Boss1 
Boss1 goes through four main phases based on its current health ratio (currentHealth / maxHealth) and recognition range:
<img width="2048" height="1280" alt="Robot_1" src="https://github.com/user-attachments/assets/8fc97c0e-4253-48e8-b48b-6a4a209a1711" />
### UML
<img width="2432" height="662" alt="image" src="https://github.com/user-attachments/assets/9ffce095-ee72-467e-aeb8-b73845eff322" />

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
* this boss goes through the Boss stages by 2 stages

### UML
<img width="2146" height="546" alt="205c3ff593b66ca333ebfbb0b3f62208" src="https://github.com/user-attachments/assets/dfa6670a-4545-4b14-acd6-acda049f0206" />

### normal stage
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/773b95be-6f1e-412d-8bbe-d8a1a188fa73" />
in this stage, the boss will use the fireball and blackhole, and has the normal attack
### Attack stage
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/95cc8f27-355a-48a5-9922-82ddc4b16ac3" />

in this stage, after the boss stage's health has 50% health, the blackhole attack removed, add a new crash attack, 
### angry stage
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7f5536b3-5195-45ff-b30f-34b99fdc051a" />

in this stage, after the boss stage's health has 30% health, the fireball attack removed, add a new missue attack. 
and the boss a

### missile attack
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3105ef52-e952-461e-a844-5250d4a516cd" />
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
## boss2

### boss stage switch
```java
private void enterStage2() {
        currentStage = 2;
        BlackholeComponent balckhole = entity.getComponent(BlackholeComponent.class);
        balckhole.setAttack(false);
        BossChargeSkillComponent move = entity.getComponent(BossChargeSkillComponent.class);
        move.setCrash(true);
    }
```
add each attack task has a attack contoller, though this to control the boss attack
```java
  private boolean attack = true;
  if (!attack ) {
            return;
        }
  public void setAttack(boolean attack)
    {
        this.attack = attack;
    }
```
## missile attack

### Setup
→ Attach this component to a boss entity.
→ setAttack(true) enables periodic warnings + missiles.
→ setAttack(false) disables the system.

### Update loop
→ Each frame, if attack == false, do nothing.

### spawnWarnings()
→ Randomly choose X position between minX and maxX, with fixed Y.
→ Create a ground warning entity via BossFactory.createWarning().
→ Store a WarningEntry with: position, time = 0, and warning visual.
→ Add entry to actives list.

### Advance warnings
→ For each active warning:
  Increase elapsed time t.
  f t >= warnTime:

### launchMissile()
→ Spawn a missile entity at (ground.x, ground.y + skyHeight).
→ Register it so the missile handles its own fall.

### Dispose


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

