# Player Component - Item Pick-Up

## Overview

The Item Pickup feature lets the player acquire nearby items and manage them through the existing inventory and hotbar UI. When the player’s hitbox overlaps an in-world item, that item becomes the current pickup target. Pressing E attempts to add the target to the player’s InventoryComponent. The player can then select a slot using 1–5 (left-to-right) and press R to drop the selected item, which clears that slot in the UI and removes the item from the inventory. 

## Implementation 

At the core of this feature is ItemPickUpComponent, which is attached to the player entity. It listens for collision events to discover items in proximity and for gameplay events emitted by input handling. On pickup, it adds the target item to the InventoryComponent; on drop, it removes the currently focused slot. The inventory emits UI events consumed by PlayerInventoryDisplay, ensuring the hotbar stays in sync. 

## Feature Details

**Item detection.** When the player’s sensor collides with another entity, the physics layer provides a BodyUserData that exposes the colliding Entity. If that entity has an ItemComponent, it becomes the current pickup target until the collision ends. This avoids hard-coding types and allows any future item to be made pickable by attaching ItemComponent.
**Pickup.** Pressing E raises a "pick up" event. If a target exists and the inventory has capacity, the item is inserted at the next free slot. The component then clears the target reference so the player can move away safely without repeatedly picking the same item.
**Selection & focus.** Pressing 1–5 raises "focus item" with the corresponding slot index (0–4). The pickup component tracks the focused index for drop logic, and the UI highlights the focused slot to give immediate feedback.
**Drop.** Pressing R raises "drop focused". If a valid slot is focused and contains an item, InventoryComponent.remove(index) clears that slot. The inventory emits "remove item" to the UI, which updates the hotbar accordingly. (Optional world re-spawn of the dropped item can be added later.)

ItemPickUpComponent belongs on the player entity alongside input and physics components. InventoryComponent also lives on the player so game logic can query and mutate items. PlayerInventoryDisplay is a UI component that may be attached to a UI entity; it only needs to receive the relevant events to stay up to date. Physics integration requires that the player’s hitbox be set as a sensor and that the global contact listener populate BodyUserData with a reference to the colliding entity.

## Testing

Tests implemented in ItemPickUpComponentTests validate that pickup increases inventory size and clears the target, that full inventories reject pickups, that focus handling accepts valid indices and clears on invalid ones, and that drop removes items only when the focused slot is occupied.

## Known Limitations & Follow-ups

The current implementation removes the item from the inventory and updates the inventory UI when dropping. Re-spawning the dropped item as a physical entity on the ground (with restored collision and rendering near the player) is planned as a follow-up.