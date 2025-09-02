# Overview
Ground-moving boss (“Robot_1”) built on the ECS framework.

This is a ground-moving melee boss with four states: Wander, Chase, Enraged, and Death.
# Entity
## Factory
```java
  public static Entity createRobot(Entity target) {
    Entity robot = createBaseNPC(target);

    AnimationRenderComponent animator = new AnimationRenderComponent(
            ServiceLocator.getResourceService().getAsset("images/Robot_1.atlas", TextureAtlas.class));
    animator.addAnimation("Idle",   0.12f, Animation.PlayMode.LOOP);
    animator.addAnimation("attack", 0.06f, Animation.PlayMode.LOOP);
    animator.addAnimation("fury",   0.10f, Animation.PlayMode.LOOP);
    animator.addAnimation("die",    0.10f, Animation.PlayMode.NORMAL);

    robot
            .addComponent(animator)
            .addComponent(new CombatStatsComponent(100, 5))
            .addComponent(new BossAnimationController());

    return robot;
  }
```
## Spawning
```java
  private void spawnRobots() {
    GridPoint2 minPos = new GridPoint2(0, 0);
    GridPoint2 maxPos = terrain.getMapBounds(0).sub(2, 2);

    for (int i = 0; i < NUM_ROBOTS; i++) {
      GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
      Entity robot = NPCFactory.createRobot(player);
      spawnEntityAt(robot, randomPos, true, true);
    }
  }
```
## Assets
core/assets/images/Robot_1.atlas (TexturePacker/atlas text file)
Animations: Idle, attack, fury, die

# Component
## BossStateMachineComponent
### Purpose: Drives boss behaviour/state.
### Constructor params
aggroRange – start chasing when player is within this distance.

attackRange – perform an attack when within this distance.

attackCooldown – delay between consecutive attacks.

enrageThresholdRatio – trigger ENRAGED when HP ≤ maxHP × ratio (e.g., 0.3 → 30%).
### States & Events (outgoing)
WANDER → wanderStart

CHASE → chaseStart

ATTACK → boss:attackStart (for animation/effects) and boss:doAttack (to actually deal damage or fire projectiles)

ENRAGED → boss:enraged (one-time when threshold first reached)

DEAD → boss:dead


## BossAnimationController
### Purpose: Listen to boss events and switch animations.
### Listens to
wanderStart → Idle

chaseStart → Idle(loop)

boss:attackStart → attack(loop)

boss:enraged → fury (loop)

boss:dead → die (play once)

### Other key components (inherited from createBaseNPC)
PhysicsComponent, PhysicsMovementComponent – Box2D body & movement.

ColliderComponent, HitboxComponent(PhysicsLayer.NPC) – collisions.

TouchAttackComponent(PhysicsLayer.PLAYER, range) – contact damage.

AITaskComponent – includes WanderTask and ChaseTask so the robot moves without bespoke pathfinding code.

# Test plan
## BossStateMachine transitions
Given HP above threshold and player outside aggroRange → state is WANDER (fires wanderStart).

Move player inside aggroRange → state becomes CHASE (fires chaseStart).

Move player inside attackRange with cooldown ≤ 0 → state ATTACK (fires boss:attackStart, boss:doAttack), then returns to CHASE or WANDER depending on distance.

Reduce HP to ≤ 30% (or configured ratio) → ENRAGED (fires boss:enraged) only once; subsequent updates remain enraged logic.

Set HP to 0 → DEAD (fires boss:dead).
## BossAnimationController reactions
Mock AnimationRenderComponent, send each event, verify startAnimation("Idle"|"fury"|"attack"|"die") is called with correct names.
## Cooldown behaviour
Trigger ATTACK, ensure the next ATTACK cannot happen until attackCooldown seconds have elapsed.