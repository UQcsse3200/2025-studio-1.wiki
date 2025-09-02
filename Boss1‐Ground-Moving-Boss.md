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
# Component

# Test plan