# Overview
`EnemyDeathRewardComponent` is a game component responsible for awarding the player a processor reward when an enemy entity dies. It listens for the `"death"` event on its associated entity and, upon death, increments the player's processor count by a specified amount (100 processors).

# Usage
Attach this component to any enemy entity that should reward the player with processors upon death. The component requires:
* The amount of processor to reward (rewardProcessor)
* A reference to the player's `InventoryComponent` (to update the processor count).

# Constructor
```java
EnemyDeathRewardComponent(int rewardProcessor, InventoryComponent playerInventory)
``` 
* `rewardProcessor` The amount of processor to award the player when the enemy dies.
* `playerInventory` The player's inventory component to update.

# Methods
* `create` Registers a listener for the `"death"` event on the entity. When the event is triggered, the `onDeath()` method is called.
* `onDeath` Checks if the playerInventory is not null. If valid, adds the `rewardProcessor` amount to the player's processor count using `addProcessor()`.

# Example
```java
Entity enemy = new Entity().addComponent(new EnemyDeathRewardComponent(100, playerInventory));
```
When this enemy dies, the player will receive 100 processors.

# Related Component
* `InventoryComponent` Used to store and update the player's processor count.