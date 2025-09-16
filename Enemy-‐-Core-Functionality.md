# Enemies
Enemies are of class [Entity](https://github.com/UQcsse3200/2025-studio-1/wiki/Entities). Entity is a super class that contains the position and scale of the enemies. It also contains the [components](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-%E2%80%90-Core-Functionality#components) that the enemy has which defines the enemy's attack, movement and death logic. The enemies are created through the [NPCFactory](../blob/main/source/core/src/main/com/csse3200/game/entities/factories/NPCFactory.java) class. 

# Class Diagram
![EnemyUML](https://github.com/user-attachments/assets/f350896c-91d1-444b-bad6-6a525bdabfb3)

# Components
The [Component](../blob/main/source/core/src/main/com/csse3200/game/components/Component.java) superclass creates the following different components that an entity can have. Its documentation can be found [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Components).

## Movement
There are a few different movement logics for the enemies, they are all described below:

| Movement Logic | Explanation |
|----------------|-------------|
|`ChaseTask`     |The enemy moves towards the player. |
|`DashAttackTask`|The enemy dashes increases its movement speed while chasing the player. |
|`GPTFastChaseTask`|The enemy increases its movement speed and moves towards the player once the player is within their line of sight. |
|`GPTSlowChaseTask`|This is similar to `WanderTask` in the sense that the enemy just wanders around waiting for the player to enter its line of sight. |
|`MovementTask`  |The enemy moves to a given position and stops when it is close enough to that position. |
|`WanderTask`    |The enemy moves to a random position within a radius of its starting position with no actual aim in mind. |
|`WaitTask`      |The enemy waits a bit before moving again. |
|`GPTGroundFastChaseTask`|The enemy increases its movement speed and moves towards the player once the player is within their line of sight but only on platforms, that is, the enemy is grounded.|
|`GPTGroundSlowChaseTask`|This is similar to `WanderTask` in the sense that the enemy just wanders around waiting for the player to enter its line of sight but only on platforms, that is, the enemy is grounded.|

All of these movement logics are classes of their own and every one of them extend the `DefaultTask` class and implement the `PriorityTask` interface. Furthermore these movement logics need to be passed to an [AITaskComponent](https://github.com/UQcsse3200/2025-studio-1/wiki/AI#Further-Reading) object to be used. 

Alongside the above movement logics, the enemies can also be made to jump over obstacles. Description of this can be found on the page [Enemy Jump Mechanism](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Jump-Mechanism).

### Usage
The above mentioned movement logics can be added to the enemy Entity in the following way:
```java
public Entity createEnemy() {
  AITaskComponent aiComponent = new AITaskComponent()
    .addTask(new GPTFastChaseTask(target))
    .addTask(new GPTSlowChaseTask(target));
  
  return new Entity()
    .addComponent(aiComponent);
}
```

## Combat Stats
The health stats of the enemy are stored by the [CombatStatsComponent](https://github.com/UQcsse3200/2025-studio-1/wiki/CombatStatsComponent) class which extends the `Component` class mentioned above. The stats that an enemy has are the following:

| Stat | Explanation |
|------|-------------|
|`(int) health`| The health points of the enemy. 100 is the default value of a base enemy. |
|`(int) maxHealth`| The maximum health an enemy can have. |
|`(int) thresholdForBuff`| The minimum health that an enemy needs to reach to gain a buff. |

The damage stats of the enemy are stored by the [WeaponsStatsComponent](../blob/main/source/core/src/main/com/csse3200/game/components/WeaponsStatsComponent.java) class which extends the `Component` class mentioned above. The damage stats that an enemy has are the following:

| Stat | Explanation |
|------|-------------|
|`(int) baseAttack`| The minimum attack damage that an enemy does. 10 is the default values of a base enemy. |

### Assigning stats
The stats of an enemy can be set in the following manner:
```java
public Entity createEnemy() {
  CombatStatsComponent healthStats = new CombatStatsComponent(config.health);
  WeaponsStatsComponent weaponStats = new WeaponStatsComponent(config.baseAttack);
  
  return new Entity()
    .addComponent(healthStats);
    .addComponent(weaponStats);
}
```
The `config.health` needs to be replaced with the health that the enemy should have and the `config.baseAttack` should be replaced by the baseAttack that the enemy should have. At the moment the `maxHealth` stat has not been used for anything and hence does not need to be passed while creation and the `thresholdForBuff` is set to be 20.

## Attack modes
There are two kinds of attack modes that an enemy can have, projectile and melee attacks. 

| Attack Logic | Explanation |
|--------------|-------------|
|[ProjectileLauncherComponent](https://github.com/UQcsse3200/2025-studio-1/wiki/ProjectileLauncherComponent)| Allows the enemy to shoot projectiles that deal damage to the player upon contact. |
|[TouchAttackComponent](../blob/main/source/core/src/main/com/csse3200/game/components/TouchAttackComponent.java)| Allows the enemy to deal damage to the player when the player is within a certain range of the enemy sprite. This can deal knockback as well. |

### Assigning attack mode
The attack type of an enemy can be set in the following manner:
```java
public Entity createEnemy() {
  // PhysicsLayer.PLAYER is the player's physics layer, it can be replaced with any 
  // target layer and the enemy would attack that target when in range.
  TouchAttackComponent attack = new TouchAttackComponent(PhysicsLayer.PLAYER);

  // knockback would be a float value that denotes the amount of knockback required.
  TouchAttackComponent withKnockback = new TouchAttackComponent(PhysicsLayer.PLAYER, knockback);
  
  // gameArea is a ForestGameArea object that denotes the current game area and target is the target
  // at which the projectile should be launched at.
  ProjectileLauncherComponent projectileAttack  = new ProjectileLauncherComponent(gameArea, target);
  
  // attack can be replaced with the above two objects to apply those attack types to the enemy.
  return new Entity()
    .addComponent(attack);
}
```

## Other Components
At the moment the enemy can have more components. These are:
* [Death Particles](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component)
* [Death Animation](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation)
* [Reward Component](https://github.com/UQcsse3200/2025-studio-1/wiki/Reward-Component)
* [Low Health Attack Buff](https://github.com/UQcsse3200/2025-studio-1/wiki/Low-Health-Attack-Buff)
* [Health Bar](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Health-Bar)

# Current Enemy Types
This is described in detail on the [Enemies Summary and Art](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art) wiki page. 

# Creating and Spawning Enemies
The following way can be used to create an enemy on the map:
```java
NPCFactory.createGhostGPT();
```

And they can be spawned on the map as follows:
```java
int roomNumber = 1;
GameArea.spawnEnemies(roomNumber);
```

At the moment using the function above from the [GameArea](../blob/main/source/core/src/main/com/csse3200/game/areas/GameArea.java) class, will spawn the number of enemies for the given roomNumber which is described [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning) alongside more information about the spawning of enemies.