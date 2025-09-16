## Overview

This task fixes several issues in the Boss system in sprint 1. which is no interaction with other entity player, has no damage and can't be attacked. Also, when the enemy death, there will not be any feedback to player. 


## key components

#### BossDeathConponment.java from enemy team : learn from the code and make our boss explosion component
#### CombatStatsComponent.java : give the entity the health
#### ColliderComponent.java: check the collision between target and boss
#### WeaponsStatsComponent.java will give the damage for remote attack
#### TouchAttackComponent.java give the player attack due to we have a ground boss, which have a collision damage

## Example
```java
Entity robot = new Entity()
                .addComponent(new PhysicsComponent())
                .addComponent(new PhysicsMovementComponent(moveSpeed))
                .addComponent(new ColliderComponent())
                .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
                .addComponent(new BossAnimationController())
                .addComponent(new TouchAttackComponent(PhysicsLayer.PLAYER, 1.5f))
                .addComponent(new CombatStatsComponent(1000))
                .addComponent(new WeaponsStatsComponent(5))
                .addComponent(new BossStatusDisplay("Boss_1"))
                .addComponent(new BossDeathComponent())
```
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/28f175d0-c5d5-4d32-a979-adb11014b4b9" />
## Architecture / Event Flow

#### takeDamage → reduceIncomingDamage → setHealth → updateHealth / death, plus any UI listeners).

## Damage Pipeline

#### TouchAttackComponent / ranged projectile → CombatStatsComponent.takeDamage → DamageReductionComponent.apply → setHe









