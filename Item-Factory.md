# ItemFactory
## Overview
The ItemFactory is a utility class that creates item entities which can be placed in the game world and later picked up by the player. Each item has the necessary texture, physics, hitbox, and item metadata to be detected by the pickup system and integrated with the inventory.

We created this factory so that we can use our ItemPickUpComponent to test if item pickup works correctly and verify that items are properly added to the player’s inventory. Items created with this factory can be spawned at specific or random positions on the map and automatically work with the pickup system if they include the required components.

## Implementation

* Static Factory – ItemFactory cannot be instantiated. It only contains static methods, and trying to create one will throw an error.

* Entity Creation – createItem() makes a new item entity with:

* TextureRenderComponent – shows the item’s image (e.g., heart.png).

* PhysicsComponent – gives the item a physics body (StaticBody so it doesn’t move).

* ColliderComponent – allows the player to detect the item when they collide with it.

* HitboxComponent – defines the area for collisions.

* ItemComponent – stores the item’s ID and texture path.

* Scaling and Collider – The item’s hitbox is scaled to match the image size using PhysicsUtils.setScaledCollider().

* User Data – The physics body stores the entity as user data, so collision events know which item was hit.

## Usage

Spawning Items – Call ItemFactory.createItem() to create an item, then place it in the game world at the desired position.

Pickup Mechanism – Items created with this factory automatically work with ItemPickUpComponent because they have an ItemComponent.

Inventory – When the player picks up the item, it is added to the inventory.
```
## Example
// Spawn 5 random heart items on the map
for (int i = 0; i < 5; i++) {
    GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
    Entity heart = ItemFactory.createItem();
    spawnEntityAt(heart, randomPos, true, false);
}
```
This creates 5 hearts at random positions. The player can walk over them and press E to pick them up.

## Testing

Tests for ItemFactory should check:

* The item has the correct texture (TextureRenderComponent).

* The physics body is correctly set (StaticBody) and stores the entity as user data.

* The collider and hitbox exist and are scaled correctly.

* The ItemComponent is properly created with ID and texture path.

* The private constructor cannot be called (throws an error).