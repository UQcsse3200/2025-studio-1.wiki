# Overview
Enemy animations are handled by the GhostAnimationController and the AnimationRenderComponent. There was no way to render a damage animation by playing a specific animation once and returning to the previous animation. This has been revised to allow for it and utilised in the GhostAnimationController.

# Changes
`AnimationRenderComponent` new methods.
- `playAnimationOnce` plays the specified animation once and returns to the most recent looping animation. 

`GhostAnimationController`.
- Modified the constructor to automatically make a call to play the damage animation when the message 'damageTaken' is received. If no animation has been created for this, it will simply do nothing at all.

# Usage
In order to make use of the damage animation functionality, the enemy should have the `GhostAnimationController` component attached to it. This controller also depends on the `CombatStatsComponent` component to work as that component makes the calls to 'death' and "damageTaken". 

To implement this damage animation, the atlas file used to render the enemy should contain a section similar to the following where there are frames defined for the animation "damage_taken". After this is done this animation must be added to the `AnimationRenderComponent` using the same name "damage_taken" and the animation must also have the a play mode that is NOT looped.

## Other usages
The `playAnimationOnce` method in the `AnimationRenderComponent` class can also be used by itself. As long as a non-looping animation has been created, that method can be used to play the specified animation once and return to the most recent looping animation afterward.

# Example
```java
AnimationRenderComponent animator = new AnimationRenderComponent(ServiceLocator.getResourceService().getAsset("images/Deepspin.atlas",TextureAtlas.class));

animator.addAnimation("angry_float", 0.1f, Animation.PlayMode.LOOP);
animator.addAnimation("float", 0.1f, Animation.PlayMode.LOOP);
animator.addAnimation("damage_taken", 0.1f, Animation.PlayMode.NORMAL);
```
Once this component is added to an entity, it will play the "damage_taken" animation every time it's takes damage, provided the entity also has a `GhostAnimationController`, `CombatStatsComponent` and an atlas containing a "damage_taken" animation.

# Current Usages
At the moment, this has been used to play damage and death sound effects for the Deepspin entity, to see the usage visit this [file](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/entities/factories/characters/NPCFactory.java)

The Deepspin enemy has 3 animations, the bottom of which is the damage animation. That is the animation that plays when it is damaged. To see the animation in action, run the game and shoot a Deepspin enemy.

# Related Components
- `CombatStatsComponent` triggers the "damageTaken" event and is required for the damage animation to work.