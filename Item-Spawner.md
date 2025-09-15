# Item Spawner System 

## Overview
The Item Spawner is a generalized system responsible for placing items into the game world either at the beginning of a level or during gameplay events such as item drops.

**It is used in two main cases:**
1. **Game Start / Map Load:-** items (weapons, consumables, perishables, etc.) are placed at fixed locations defined in configuration files.
2. **During Gameplay:-** when a player drops an item from their inventory, the system respawns it back into the world near the player.

Instead of having separate spawners for each item type (weapons-only, consumables-only), this system provides a single reusable entry point for spawning all item categories across all maps.

**It works by reading from a configuration file that defines:**
* Item type (e.g.- Dagger, Rifle, Potion)
* Spawn position (grid coordinates on the map)
* Quantity (how many items should appear at that position)

Once created, items are set as static entities in the physics world, ensuring they stay fixed until picked up or interacted with.

The design is also extensible: new items can be added by extending the configuration and various factories(item factory, weapon factory, etc. while new maps can be supported by simply adding their own configuration methods without touching the spawner’s core logic.

This makes the system flexible, scalable, and easy for multiple teams to contribute new content without breaking existing functionality.

# Implementation
## How it works

The Item Spawner relies on three components:

### **1. ItemSpawnConfig**

* A configuration class that stores spawn data for each map.
* Each entry contains:
  * Item Type: what to spawn (e.g.- "dagger", "apple", "bread").
  * Position: map grid coordinates (e.g.- (5, 5)).
  * Quantity: how many items to place at that position.

```
public static Map<String, List<ItemSpawner.ItemSpawnInfo>> forestmap() {
    Map<String, List<ItemSpawner.ItemSpawnInfo>> config = new HashMap<>();

    // for Weapons
    config.put(Weapons.DAGGER.name(), Arrays.asList(
        new ItemSpawner.ItemSpawnInfo(new GridPoint2(9, 7), 1),
        new ItemSpawner.ItemSpawnInfo(new GridPoint2(5, 15), 1)
    ));
    config.put(Weapons.PISTOL.name(), Arrays.asList(
        new ItemSpawner.ItemSpawnInfo(new GridPoint2(11, 7), 1),
    ));
    
    return config;
}
```
**This tells the spawner to place:**
* 2 daggers (at (9,7) and (5,15))
* 1 pistols (at (11,7))

**To add a new map, just create another method (e.g., desertMap()) with its own config.**

### **2. ItemSpawner**
* Reads the map config.
* Calls factories to create entities.
* Places them in the correct GameArea.
* Ensures static bodies so items don’t roll away.

**If we add new maps or new item categories, the ItemSpawner will need updates in these two places:**
1. **spawnInGameArea()**
```
private void spawnInGameArea(Entity item, GridPoint2 position) {
    if (gameArea instanceof ForestGameArea forestArea) {
        forestArea.spawnItem(item, position);
    } else if (gameArea instanceof DesertGameArea desertArea) {
        desertArea.spawnItem(item, position);
    }
    // and so on for new maps
}
```
This way it can be extended for other maps(e.g.- DesertGameArea is extended here)

2. **makeItem()**

If more items are added, it should be extended as it is only supporting weapons from the Weapons enum via WeaponsFactory.

```
protected Entity makeItem(String type) {
    try {
        Weapons weapon = Weapons.valueOf(type.toUpperCase());
        return WeaponsFactory.createWeapon(weapon);
    } catch (IllegalArgumentException e) {
        //can add items like consumables/perishables, etc.
        switch (type.toLowerCase()) {
            default:
                logger.warn("Unknown item type: {}", type);
                return null;
        }
    }
}
```

### **3. Factories**

* Convert configuration data (like an item name or texture path) into actual game entities.
* The spawner does not depend on any one factory — it delegates to the appropriate factory(e.g.- item factory, weapon factory) based on the item type.
* This makes the system work seamlessly with weapons, consumables, perishables, or any new categories that may be added in the future.
* Includes a helper method _createItemFromTexture()_ to reconstruct dropped items from inventory textures.

```
protected Entity makeItem(String type) {
    try {
        Weapons weapon = Weapons.valueOf(type.toUpperCase());
        return WeaponsFactory.createWeapon(weapon);
    } catch (IllegalArgumentException e) {
        // Can handle other items like consumable and perishables from other factories
        logger.warn("Unknown item type: {}", type);
        return null;
    }
}
```
**This means that:-**
* If the type is a weapon, it’s created via the Weapons factory.
* If it’s unknown, it’s logged and ignored.
* Other factories (like item factory which has items like consumable and perishable items) can be added later.

## Runtime Respawn (Dropping Items from Inventory)
When a player drops an item (press R), the item is respawned near the player at runtime. This is done in the `ItemPickUpComponent` under the `onDropFocused()` method.
### Flow:
* **Validate focus & slot contents**. If there’s no focused slot `(focusedIndex < 0 || focusedIndex >= 5)` or the slot is empty, the drop is ignored.
* **Remove from inventory & clear focus**. The item is removed via `InventoryComponent.remove(index)` and `focusedIndex` is reset to -1 to prevent accidental repeat drops.
* **Recreate a world entity**. The code reads the stored texture path from the slot’s `ItemComponent` and calls `createItemFromTexture(tex)` to build a new entity (e.g., via WeaponsFactory). If the texture is unknown or missing, respawn is skipped safely.
* **Make it behave like a placed world prop**. If present, the new entity’s `PhysicsComponent` is set to StaticBody so it stays on the ground and does not move unless it is picked up again.
* **Place it at the player’s feet**. The drop position is the player’s center plus a small downward offset (for visibility) and a tiny random X jitter so multiple drops don’t stack perfectly `MathUtils.random(-0.65f, 0.65f);` . The entity is injected into the world via the currently active GameArea:
```
GameArea area = ServiceLocator.getGameArea();
if (area != null) {
  area.spawnEntity(newItem);
}
```

_More information about the method and its testing can be found here_ [Player/Item-Pickup](https://github.com/UQcsse3200/2025-studio-1/wiki/Item-Pickup)

# Testing

We tested the system in two ways:

**1. Unit Tests**
* ItemSpawnerTest verifies that:
   * Items spawn at correct coordinates.
   * Correct quantities are spawned.
   * Unknown item types don’t break the system.
   (Mocked ForestGameArea was used with Mockito to check spawn calls.)

**2. Manual Tests**
* Pick up items (E), check inventory.
* Drop items (R):
* Item disappears from inventory.
* Respawns slightly below player for visibility.
* Focus resets.

# UML


