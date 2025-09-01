The `LowHealthAttackBuff` class gives an attack buff to the [Entity](https://github.com/UQcsse3200/2025-studio-1/wiki/Entities) when called. It extends the [Component](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/Component.java) class and can be added as a component to an entity.

## Usage
The entity can be made to have an attack buff at low health by doing the following:
```java
public Entity createEntity() {
  CombatStatsComponent stats = new CombatStatsComponent(config.health, config.baseAttack);
  
  return new Entity()
    .addComponent(stats)
    .addComponent(new LowHealthAttackBuff(attackBuff, stats);
}
```
As seen above this class needs the `CombatStatsComponent` to be present for the entity. The `attackBuff` would be replaced by the amount of extra damage that the entity should do upon getting buffed.

## Members
* `(int) attackBuff` - The amount of extra damage that the entity should do when buffed.
* `(CombatStatsComponent) stats` - The current combat stats of the entity.
* `(boolean) triggered` - A flag to ensure that multiple buffs aren't applied on the same entity.

## Methods
* `create()` - Registers a listener for the `"buff"` event on the entity. When this event is triggered the following `onBuff()` method is called.
* `onBuff()` - Increments the base attack of the entity by the `attackBuff` member initialised in the constructor if the buff hasn't been triggere before.

## Related Component
[CombatStatsComponent](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/CombatStatsComponent.java) - used to store and update the entity's attack.