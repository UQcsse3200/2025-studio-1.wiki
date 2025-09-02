# Player Component - Item Pick-Up

## Overview

The Item Pickup feature lets the player acquire nearby items and manage them through the existing inventory and hotbar UI. When the player’s hitbox overlaps an in-world item (an entity with `ItemComponent`), that item becomes the current pickup target. Pressing E attempts to add the target to the player’s `InventoryComponent`. The player can then select a slot using 1–5 (left-to-right) and press R to drop the selected item, which clears that slot in the UI and removes the item from the inventory. 

### Controls
* E – Pick up the item currently in range
* 1–5 – Focus hotbar slot 1–5 (left→right)
* R – Drop the currently focused slot (no effect if empty / no focus)
### UML 
<img width="766" height="769" alt="Screenshot 2025-09-02 200705" src="https://github.com/user-attachments/assets/277137d1-0d6a-433d-b406-eda7ef1bdb2c" />


<img width="576" height="128" alt="Screenshot 2025-09-01 at 8 57 38 pm" src="https://github.com/user-attachments/assets/51add09c-39f8-4591-a62a-fb2f63defd89" />

_This picture shows how the UI currently looks. Here we can see that the player has two items in its inventory (slot 1 and 2) and slot 1 is focused (GhostKing image)._


<img width="576" height="128" alt="Screenshot 2025-09-01 at 8 57 47 pm" src="https://github.com/user-attachments/assets/567fa03a-99db-4ab7-8454-d201eba07d71" />

_This picture shows that the item in the focused slot (slot 1) was removed by pressing 'R'. Leaving the item in slot 2 untouched._

## Implementation 

At the core of this feature is `ItemPickUpComponent`, which is attached to the player entity. It listens for collision events to discover items in proximity and responds to `"pick up"`, `"focus item"`, and `"drop focused"`. On pickup, it adds the target item to the `InventoryComponent`; on drop, it removes the currently focused slot. The inventory emits UI events consumed by `PlayerInventoryDisplay`, ensuring the hotbar stays in sync. `KeyboardPlayerInputComponent` emits gameplay events from keys (E, R, 1–5).

## Feature Details

**Item detection.** When the player’s sensor collides with another entity, the physics layer provides a `BodyUserData` that exposes the colliding `Entity`. If that entity has an `ItemComponent`, it becomes the current pickup target until the collision ends. This avoids hard-coding types and allows any future item to be made pickable by attaching `ItemComponent`.
**Pickup.** Pressing E raises a `"pick up"` event. If a target exists and the inventory has capacity, the item is inserted at the next free slot. The component then clears the target reference so the player can move away safely without repeatedly picking the same item.
**Selection & focus.** Pressing 1–5 raises `"focus item"` with the corresponding slot index (0–4). The pickup component tracks the focused index for drop logic, and the UI highlights the focused slot to give immediate feedback.
**Drop.** Pressing R raises `"drop focused"`. If a valid slot is focused and contains an item, `InventoryComponent.remove(index)` clears that slot. The inventory emits `"remove item"` to the UI, which updates the hotbar accordingly. (Optional world re-spawn of the dropped item can be added later.)

`ItemPickUpComponent` belongs on the player entity alongside input and physics components. `InventoryComponent` also lives on the player so game logic can query and mutate items. `PlayerInventoryDisplay` is a UI component that may be attached to a UI entity; it only needs to receive the relevant events to stay up to date. `Physics` integration requires that the player’s hitbox be set as a sensor and that the global contact listener populate `BodyUserData` with a reference to the colliding entity.

## Testing

Tests implemented in `ItemPickUpComponentTests` validate that pickup increases inventory size and clears the target, that full inventories reject pickups, that focus handling accepts valid indices and clears on invalid ones, and that drop removes items only when the focused slot is occupied.

## Known Limitations & Follow-ups

The current implementation removes the item from the inventory and updates the inventory UI when dropping. Re-spawning the dropped item as a physical entity on the ground (with restored collision and rendering near the player) is planned as a follow-up.

## Usage
Event wiring when the component is created. Registers the pickup component to listen for physics collisions and gameplay events. This is the bridge between input (E, 1–5, R), physics, and inventory/UI updates.
```
@Override
public void create() {
  entity.getEvents().addListener("collisionStart", this::onCollisionStart);
  entity.getEvents().addListener("collisionEnd", this::onCollisionEnd);
  entity.getEvents().addListener("pick up", this::onPickupRequest);
  entity.getEvents().addListener("focus item", this::onFocusItem);
  entity.getEvents().addListener("drop focused", this::onDropFocused);
}
```



Detecting items in range. When the player’s fixture `(me)` overlaps another fixture `(other)`, we read `BodyUserData` to recover the other `Entity`. If it has `ItemComponent`, we mark it as the current `targetItem`. When the collision ends, we clear that target.
```
private void onCollisionStart(Fixture me, Fixture other) {
  Object ud = other.getBody().getUserData();
  if (ud instanceof BodyUserData bud) {
    Entity e = bud.entity;
    if (e.getComponent(ItemComponent.class) != null) {
      targetItem = e;
    }
  }
}

private void onCollisionEnd(Fixture me, Fixture other) {
  Object ud = other.getBody().getUserData();
  if (ud instanceof BodyUserData bud && targetItem == bud.entity) {
    targetItem = null;
  }
}
```



When picking up a target item, the player press 'E', to try and add the `targetItem` to the player’s `InventoryComponent`. If successful, we dispose the world entity to remove it from the scene and clear the target reference.
```
private void onPickupRequest() {
  if (targetItem != null) {
    pickUpItem(targetItem);
  }
}

private void pickUpItem(Entity item) {
  if (inventory.addItem(item)) {
    item.dispose();        // remove from world (current design)
    targetItem = null;     // avoid re-picking the same entity
  }
}
```