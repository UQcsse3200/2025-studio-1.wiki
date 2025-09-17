# Overview
Added a timed damage-reduction/immunity phase for Bosses.

in this part，we do some logic to improve the boss fight.
we added the AttackProtectionDisplay as damage reduction 

For boss1, we added the cocoon phase when the boss-1 health is 30% and changed the chase logic to achieve the function of only walking on the ground without leaving the ground and tracking upwards.

# Introduction
AttackProtectionDisplay:
After taking 6 hits, call TouchAttackComponent to set damage to 0 for 2 seconds. 
The toughness bar(the gray one under the health point) below decreases by 1/6 with each hit; once it’s fully depleted, it returns to full after 2 seconds.

## Uml process
<img width="2062" height="1340" alt="image" src="https://github.com/user-attachments/assets/d6f8273e-c5af-4b81-95e2-052a89c2fb44" />


## founction flow
Initialization
→ When created, it sets up a listener on the entity’s "updateHealth" event.
→ Keeps track of the last known health.

First health update
→ If lastHealth is unset (initial run), just record the current health.
→ No hit is counted.

On subsequent health updates
→ Compare cur (current health) with lastHealth.
→ If cur < lastHealth → this means real damage taken.
→ Increase hits counter by 1.

Check hit limit
→ If hits >= limit:
→ Get DamageReductionComponent from the entity.
→ Call dr.start(1f, seconds) → activates temporary no-damage protection.
→ Reset hits back to 0.

Always update memory
→ Update lastHealth = cur for the next comparison.
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/71aff19a-4379-4b31-9516-051d82b55400" />

## Damage Reduce Performance

* DamageReductionComponent reduces incoming damage by a ratio for a duration.

* BossDefenseComponent is a one-time trigger that starts damage reduction when HP falls below a threshold and (optionally) disables the boss’s own damage while defending.

* CombatStatsComponent integrates via a hook that calls DamageReductionComponent.apply(...) before health deduction.

### Flow
**Monitoring**

Each frame, BossDefenseComponent.update() checks CombatStatsComponent.getHealth().

**Trigger**

When currentHP ≤ triggerHp and not used before → call DamageReductionComponent.start(reduction, durationSec) and (optionally) WeaponsStatsComponent.setDisableDamage(true).

**During Defense**

Every time damage arrives, combat calls the hook → dr.apply(damage) → returns the rounded reduced value.

**Expiry & Restore**

DamageReductionComponent.update() auto-expires when current time ≥ endAtMs;

If self-damage was disabled, BossDefenseComponent restores it (setDisableDamage(false)).

The defense trigger is one-shot (used = true).

### Code Logic
DamageReductionComponent

**State:** active, reduction∈[0,1], endAtMs (via ServiceLocator.getTimeSource()).

**Start**
```java
void start(float reduction, float durationSec) {
  active = true;
  this.reduction = clamp01(reduction);
  endAtMs = time.getTime() + (long)(durationSec * 1000);
}
```
**Per-frame**
```java
void update() { 
  if (active && time.getTime() >= endAtMs) {
    stop();
  }
}
```
**Apply**
```java
int apply(int incoming) {
  if (!active || incoming <= 0) return incoming;
  return Math.round(incoming * (1f - reduction)); // round to int
}
```
**BossDefenseComponent**

* Trigger once when hp.getHealth() ≤ triggerHp → dr.start(reduction, durationSec) and (optional) w.setDisableDamage(true); mark used = true.

* After DR ends (!dr.isActive()), if attack was disabled → w.setDisableDamage(false).

**Combat integration**
```java
private int reduceIncomingDamage(int damage) {
  if (damage <= 0 || entity == null) return damage;
  DamageReductionComponent dr = entity.getComponent(DamageReductionComponent.class);
  return (dr != null) ? dr.apply(damage) : damage;
}
```

## Boss1 ChaseTask (Ground Only)
This is a ground chasing logic that allows you to only chase targets on the same or lower level, not on the upper level.

It will not start or continue chasing if the player is above the boss (by more than ABOVE_EPS = 1f).
Chasing also requires line-of-sight and the target to be within configured distances.

### Flow
**Start**
On start, the task creates and starts a MovementTask toward the target and fires the event "chaseStart".

**Update**
Each frame it retargets the MovementTask to the target’s current position and keeps it active.

**Priority rules (drives start/stop)**

Inactive → Active:

* start chasing whentarget not above

* distance < viewDistance

* isTargetVisible() (line-of-sight) is true.

Active → Stop: 
* drop priority (task stops) whentarget becomes above

* distance > maxChaseDistance

* visibility lost.

### Code Logic
**Parameters**

target: entity to chase

priority: scheduler priority while chasing

viewDistance: distance threshold to start chasing

maxChaseDistance: distance threshold to stop chasing

ABOVE_EPS: 1f (built-in), tolerance for “above” check

**Integration**
```java
AITaskComponent ai = new AITaskComponent()
    .addTask(new BossChaseTask(
        target,
        10,
        12f,
        18f 
    ));
robot.addComponent(ai);
```

**Ground-only logic**
```java
private boolean isTargetAbove() {
  float myY = owner.getEntity().getCenterPosition().y;
  float ty  = target.getCenterPosition().y;
  return ty > myY + ABOVE_EPS; // ABOVE_EPS = 1f
}
```
Uses center Y comparison with a small epsilon so the boss won’t chase upward onto higher platforms.

**Line-of-sight check**
```java
if (physics.raycast(from, to, PhysicsLayer.OBSTACLE, hit)) {
  debugRenderer.drawLine(from, hit.point);
  return false;
}
debugRenderer.drawLine(from, to);
return true;
```
Raycasts from boss center to target center against PhysicsLayer.OBSTACLE.
If blocked, the boss won’t start/continue chasing. Debug lines are drawn for visualization.


# Boss-1 Cocoon phase:
When Boss1's health drops to 30%, three cocoons will spawn on the map. While the cocoons exist, the boss will be in an invincible state; only when the cocoons are destroyed will the boss exit the invincible state.

**Mechanics**
Trigger: Boss health drops to 30%.
Effect: Boss becomes completely invulnerable.
Cocoon Count: 3 cocoons spawn at fixed positions.
Exit Condition: All cocoons must be destroyed.

**Boss1 Cocoon Flow**

1.Boss health drops to 30%.

2.3 cocoons spawn at predetermined positions.

3.Boss becomes invulnerable (100% damage reduction).

4.Player destroys cocoons one by one.

5.Each cocoon destruction updates Boss defense in real-time.

6.Last cocoon destroyed → Boss becomes vulnerable again.

**Code Logic**
**CocoonSpawnerComponent**
```java
private void onBossHealthUpdate(int currentHealth) {
    float healthPercent = (float) currentHealth / maxHealth;
    
    if (healthPercent <= 0.30f && !cocoonsSpawned) {
        spawnCocoons();
        updateBossDefenseState();
    }
}

private void updateBossDefenseState() {
    boolean hasActiveCocoons = !activeCocoons.isEmpty();
    
    DamageReductionComponent defense = entity.getComponent(DamageReductionComponent.class);
    if (defense != null) {
        if (hasActiveCocoons) {
            defense.start(1.0f, 999f); // Complete immunity
        } else {
            defense.start(0.0f, 0.1f); // Remove immunity
        }
    }
}

private void onCocoonDestroyed(Entity cocoon) {
    activeCocoons.remove(cocoon);
    updateBossDefenseState(); // Real-time defense updates
}
```

**IndividualCocoonComponent.java**
```java
// Individual cocoon behavior and death handling
public class IndividualCocoonComponent extends Component {
    private boolean isDestroyed = false;
    
    @Override
    public void create() {
        super.create();
        entity.getEvents().addListener("death", this::onCocoonDeath);
        
        // Debug: Monitor cocoon health
        entity.getEvents().addListener("hit", () -> {
            CombatStatsComponent stats = entity.getComponent(CombatStatsComponent.class);
            System.out.println("Cocoon hit! Health: " + stats.getHealth());
        });
    }
    
    @Override
    public void update() {
        super.update();
        // Monitor health and trigger death if needed
        CombatStatsComponent combatStats = entity.getComponent(CombatStatsComponent.class);
        if (combatStats != null && combatStats.getHealth() <= 0 && !isDestroyed) {
            onCocoonDeath();
        }
    }
    
    // Handle cocoon destruction
    private void onCocoonDeath() {
        if (isDestroyed) return;
        isDestroyed = true;
        
        // Immediate visual removal
        entity.setPosition(-1000f, -1000f); // Move off-screen
        entity.setScale(0f, 0f); // Scale to zero
        
        // Disable texture rendering
        TextureRenderComponent texture = 
            entity.getComponent(TextureRenderComponent.class);
        if (texture != null) {
            texture.setEnabled(false);
        }
        
        System.out.println("White cocoon destroyed!");
        entity.getEvents().trigger("cocoonDestroyed");
    }
}
```

**Cocoon Entity Creation**
```java
// In CocoonSpawnerComponent
private Entity createCocoonEntity(Vector2 position) {
    Entity cocoon = new Entity()
        .addComponent(new ColliderComponent())
        .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
        .addComponent(new CombatStatsComponent(20)) // Low health for easy destruction
        .addComponent(new TextureRenderComponent("images/white_cocoon.png"))
        .addComponent(new IndividualCocoonComponent());
    
    cocoon.setPosition(position);
    cocoon.getComponent(TextureRenderComponent.class).scaleEntity();
    cocoon.setScale(new Vector2(1.0f, 1.0f));
    
    return cocoon;
}
```


