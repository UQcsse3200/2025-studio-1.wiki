# Enemies
Enemies are of class [Entity](https://github.com/UQcsse3200/2025-studio-1/wiki/Entities). Entity is a super class that contains the position and scale of the enemies. It also contains the [components](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-%E2%80%90-Core-Functionality#components) that the enemy has which defines the enemy's attack, movement and death logic. The enemies are created through the [NPCFactory](../blob/main/source/core/src/main/com/csse3200/game/entities/factories/NPCFactory.java) class. 

# Class Diagram
![EnemyUML](https://github.com/user-attachments/assets/70003c75-07f4-409f-be98-70c9ca5becc2)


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
The combat stats of the enemy are stored by the [CombatStatsComponent](https://github.com/UQcsse3200/2025-studio-1/wiki/CombatStatComponent) class which extends the `Component` class mentioned above. The stats that an enemy has are the following:

| Stat | Explanation |
|------|-------------|
|`(int) health`| The health points of the enemy. 100 is the default value of a base enemy. |
|`(int) maxHealth`| The maximum health an enemy can have. |
|`(int) baseAttack`| The minimum attack damage that an enemy does. 10 is the default values of a base enemy. |
|`(int) thresholdForBuff`| The minimum health that an enemy needs to reach to gain a buff. |

### Assigning stats
The stats of an enemy can be set in the following manner:
```java
public Entity createEnemy() {
  CombatStatsComponent stats = new CombatStatsComponent(config.health, config.baseAttack);
  
  return new Entity()
    .addComponent(stats);
}
```
The `config.health` needs to be replaced with the health that the enemy should have and the `config.baseAttack` should be replaced by the baseAttack that the enemy should have. At the moment the `maxHealth` stat has not been used for anything and hence does not need to be passed while creation and the `thresholdForBuff` is set to be 20.

## Attack
There are two kinds of attack that an enemy can have, projectile and melee attacks. 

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
## GhostGPT
The base enemy, it is a slow moving enemy which speeds up when it sees the player. It uses the "ghostGPT" [texture](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-art#ghostgpt) and [config](../blob/main/source/core/assets/configs/NPCs.json). As seen in the config, the inital health of this enemy is 100 and its base attack is 10. Its attack type is only close range, melee attacks. It pushes the player back upon contact (knockback effect) by 1.5f. It also has an attack buff, that is its attack increases by 10 when it reaches a health less than or equal to 20. 

# Creating Enemies
The following way can be used to create an enemy and spawn them on the map:
```java
ForestGameArea.spawnGhostGPT();
```
At the moment using the function above from the [ForestGameArea](../blob/main/source/core/src/main/com/csse3200/game/areas/ForestGameArea.java) class, will spawn 4 enemies on the map. To change the number of enemies that needs to be spawned on the map, the `private static final int NUM_GHOST_GPTS = 4;` on line 25 needs to be changed to the required number. 

Waves will be implemented next sprint.