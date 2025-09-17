# Overview
in this part，we do some logic to improve the boss fight.
we added the AttackProtectionDisplay as damage reduction 

For boss1, we added the cocoon phase when the boss-1 health is 30%.
# Introduction
AttackProtectionDisplay:
After taking 6 hits, call TouchAttackComponent to set damage to 0 for 2 seconds. 
The toughness bar(the gray one under the health point) below decreases by 1/6 with each hit; once it’s fully depleted, it returns to full after 2 seconds.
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


