# CombatStatsComponent Testing Plan

## `isDead`
This is tested by checking a `CombatStatsComponent` is alive when instantiated, and then checking if it is dead after setting the health to 0.

## `set/getHealth`
First, `getHealth()` is called to see if it starts with the correct health. Then, the health is set to a higher amount, and then retrieved to ensure it is the correct value. Finally, the health is set to a negative value, and then confirmed to be 0 (since health is $\ge 0$)

## `set/getMaxHealth`
This is tested the same as similarly as above

## `set/getCooldown`
This method is tested by setting cooldown to different values and then retrieving it

## `addHealth`
This method is tested by adding health and then checking the new health value

## `set/getBaseAttack`
This method is tested similarly to the other set/get methods

## `hit`
Hit is first tested by creating a new `CombatStatsComponent` and then calling hit on the original `CombatStatsComponent`. Then the new health is checked to see if it matches the correct value. After this, a fatal blow is dealt to the original. Then, the original is checked to be dead through `isDead()`, and the `GameArea` is checked to have have no entities left in it, ensuring the lethal blow has removed the component from the game.

## `applyDamage`
This is checked by applying damage to the component and then ensuring the new health is correct.

