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

## Damage Pipeline

#### On collision, TouchAttackComponent reads the attacker’s damage and calls the target’s CombatStatsComponent.takeDamage; setHealth then updates HP and emits updateHealth/death events, which drive UI updates and death/reward handling for player feedback.

## Boss death explosion flow

#### Death event received: BossDeathComponent listens for the entity’s "death" event.
#### Asset check: Verifies images/boss_explosion.atlas is loaded; if not, skips the effect safely.
#### Spawn FX entity: Creates a temporary effect Entity with an AnimationRenderComponent, adds a one-shot (PlayMode.NORMAL) explosion animation, scales if needed.
#### Register & play: Registers the FX entity with EntityService and starts the explosion animation.
#### dispose boss: Immediately disables boss rendering; schedules a safe dispose via Gdx.app.postRunnable.
Self-cleanup: OneShotDisposeComponent waits for the animation to finish, then schedules disposal of the FX entity (also via postRunnable).

## UML process
<img width="882" height="1178" alt="image" src="https://github.com/user-attachments/assets/2e94c518-69af-483f-82a1-a0fc3dbb5447" />







