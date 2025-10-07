# Summary
Inside of the `CombatStatsComponent`, another field was created, called `knockbackResistance`. All projectiles, through the `WeaponStatsComponent`, provide a knockback force to entities it hits. By default, `CombatStatsComponent` won't provide any knockback resistance by default, but now you're able to specify the knockback resistance for each individual component (it's the 2nd argument). 

For resistance, you need to specify a value between 0 and 1 (inclusive both ends). 0 means no resistance whatsoever, and 1 means 100% resistance. In other words, the entity is unaffected by knockback. Consequently, a value of 0.25 and 0.77 mean 25% and 77% resistance respectively. A 50% knockback resistance essentially means that the knockback force of the projectile gets halved, and 25% knockback resistance means the knockback force is 3/4 its original strength.

# Usage
```java
entity.addComponent(new CombatStatsComponent(100, 0.75f));
```
Here, we have the entity have 75% knockback resistance.
