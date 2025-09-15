# Player Component - Item Pick-Up

## Overview

The Item Pickup feature lets the player acquire nearby items and manage them through the existing inventory and hotbar UI in the `ItemPickUpComponent`. When the player’s hitbox overlaps an in-world item (an entity with `ItemComponent`), that item becomes the current pickup target. Pressing E attempts to add the target to the player’s `InventoryComponent`. The player can then select a slot using 1–5 (left-to-right) and press R to drop the selected item, which clears that slot in the UI, removes the item from the inventory and respawns the item back into the world near the player.

### Controls
* E – Pick up the item currently in range
* 1–5 – Focus hotbar slot 1–5 (left→right)
* R – Drop the currently focused slot (no effect if empty / no focus)
### UML 
<img width="766" height="769" alt="Screenshot 2025-09-02 200705" src="https://github.com/user-attachments/assets/277137d1-0d6a-433d-b406-eda7ef1bdb2c" />

### Pictures of Functionality
<img width="632" height="133" alt="Screenshot 2025-09-15 at 11 07 25 am" src="https://github.com/user-attachments/assets/205ac670-8d59-478c-aeea-c8726417fc57" />

_This picture shows an empty inventory bar._

<img width="594" height="119" alt="Screenshot 2025-09-15 at 11 08 25 am" src="https://github.com/user-attachments/assets/5ec3a00b-5157-46d0-a88a-d8343c0250c2" />

_This pictures shows a full inventory bar. The player has picked up (by pressing 'E') 5 items._

<img width="594" height="116" alt="Screenshot 2025-09-15 at 11 08 40 am" src="https://github.com/user-attachments/assets/e1850985-e125-4740-937a-8fd71de0c1a9" />

_This picture shows that the player has focused on slot 2 by pressing '2'._

<img width="1204" height="242" alt="Screenshot 2025-09-15 at 11 08 55 am" src="https://github.com/user-attachments/assets/c7ff84f3-8eca-44ce-a11f-0f24b7a794f8" />

_This picture shows that the player pressed 'R' when focused on slot 2, and the item is removed from the inventory and respawned close to the player._


## Implementation 

At the core of this feature is `ItemPickUpComponent`, which is attached to the player entity. It listens for collision events to discover items in proximity and responds to `"pick up"`, `"focus item"`, and `"drop focused"`. On pickup, it adds the target item to the `InventoryComponent`; on drop, it removes the currently focused slot and respawns the item into the world. The inventory emits UI events consumed by `PlayerInventoryDisplay`, ensuring the hotbar stays in sync. `KeyboardPlayerInputComponent` emits gameplay events from keys (E, R, 1–5).

## Feature Details

**Item detection.** When the player’s sensor collides with another entity, the physics layer provides a `BodyUserData` that exposes the colliding `Entity`. If that entity has an `ItemComponent`, it becomes the current pickup target until the collision ends. This avoids hard-coding types and allows any future item to be made pickable by attaching `ItemComponent`. When the player collides with another entity, check if it has an `ItemComponent`. If yes, mark it as the current pickup target.

```
private void onCollisionStart(Fixture me, Fixture other) {
  Object data = other.getBody().getUserData();
  if (!(data instanceof BodyUserData userData)) return;

  Entity otherEntity = userData.entity;
  if (otherEntity.getComponent(ItemComponent.class) != null) {
    targetItem = otherEntity;
  }
}
```
When the collision ends with the same entity, clear the target so the player no longer considers it pickable.
```
private void onCollisionEnd(Fixture me, Fixture other) {
  Object data = other.getBody().getUserData();
  if (!(data instanceof BodyUserData userData)) return;

  if (targetItem == userData.entity) {
    targetItem = null;
  }
}
```

**Pickup.** Pressing E raises a `"pick up"` event. If a target exists and the inventory has capacity, the item is inserted at the next free slot. The component then clears the target reference so the player can move away safely without repeatedly picking the same item.

**Selection & focus.** Pressing 1–5 raises `"focus item"` with the corresponding slot index (0–4). It checks that the index is within 0-4 and if not it resets it back to default -1.
```
private void onFocusItem(int index) {
        if (index >= 0 && index < 5) {
            focusedIndex = index;
            logger.debug("Focus set to slot {}", focusedIndex);
        } else {
            focusedIndex = -1;
        }
    }
```
The pickup component tracks the focused index for drop logic, and the UI highlights the focused slot to give immediate feedback.

**Drop.** Pressing R raises `"drop focused"`. If a valid slot is focused and contains an item, `InventoryComponent.remove(index)` clears that slot. The inventory emits `"remove item"` to the UI, which updates the hotbar accordingly. The item is reconstructed from its stored texture (via `createItemFromTexture`). 
```
ItemComponent ic = item.getComponent(ItemComponent.class);
String tex = (ic != null) ? ic.getTexture() : null;

Entity newItem = createItemFromTexture(tex);
```
The dropped items are made static so they behave like map-placed items.
```
PhysicsComponent phys = newItem.getComponent(PhysicsComponent.class);
if (phys != null) phys.setBodyType(BodyDef.BodyType.StaticBody);
```
A random X-axis shift is applied so multiple drops don’t overlap perfectly, `float shiftX = MathUtils.random(-0.65f, 0.65f)`. If no texture is available, respawn is skipped.

`ItemPickUpComponent` belongs on the player entity alongside input and physics components. `InventoryComponent` also lives on the player so game logic can query and mutate items. `PlayerInventoryDisplay` is a UI component that may be attached to a UI entity; it only needs to receive the relevant events to stay up to date. `Physics` integration requires that the player’s hitbox be set as a sensor and that the global contact listener populate `BodyUserData` with a reference to the colliding entity.

## Testing
**Unit testing;**
The `ItemPickUpComponentTest` covers the following cases:
* `pickUpAddsItemAndClearsTarget` – Picking up a valid target item adds it to the inventory and clears the target.
* `pickUpFailsWhenFull` – Picking up with a full inventory does not add the item and keeps the target unchanged.
* `validFocusAccepted` – Valid focus indices (0–4) are accepted and stored correctly.
* `invalidFocusClears` – Invalid focus indices clear the focus back to -1.
* `dropWithoutFocusNoop` – Dropping with no focused slot does nothing.
* `dropEmptyFocusedNoop` – Dropping an empty focused slot does nothing and leaves the slot empty.
* `dropRemovesFocusedItem` – Dropping a focused slot with an item removes it from the inventory and clears the slot.
* `dropIgnoresOutOfRangeFocus` – Dropping with an out-of-range focus index is ignored.
* `dropClearsFocusWithoutGameArea` – Dropping when no GameArea is registered removes the item and clears focus without errors.
* `dropUnknownTextureNoRespawn` – Dropping an item with an unknown texture removes it but skips respawn.
* `dropSkipsRespawnWhenNoTexture` – Dropping an item without a texture removes it but skips respawn.

**Manual Testing**
1. Start the game and walk the player into an in-world item.
2. Press E → the item should disappear from the ground and appear in the inventory bar.
3. If you fill all inventory slots, then try to pick up another item → it should not be picked up.
4. Press number keys 1–5 → the corresponding inventory slot should become highlighted (focused).
5. With a focused slot that contains an item, press R → the item should be removed from the inventory bar and dropped back into the world near the player.
6. With an empty or unfocused slot, press R → nothing should happen.
7. Drop multiple items while standing in the same spot → items should appear slightly scattered near the player’s feet (not stacked exactly on top of each other).