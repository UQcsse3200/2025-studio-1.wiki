# Overview
Item use and display is system specific to the player's inventory so that the player can select the weapons that are there. This system can be useful in certain scenarios:

1. When the player spawns in the game, it ensures the player does not have any weapon on its hand/body.
2. When the player wants to get equip a weapon on its body.

# Implementation
## 1. player spawning unequipped
### unequipPlayer()
This method(which is later called in PlayerFactory inside createPlayer()):
 * Gets the player's InventoryComponent (if available).
 * Sets the equipped slot index to -1 (meaning no slot is selected).
 * Clears the currently equipped item (sets it to null).
 * Triggers a "focus item" event with -1 to notify other systems that no item is equipped.
[code snippet]

## 2. Highlighting item which is in use 
selecting inventory slots with number keys 

### setSelectSlot()

This method set the selectedSlot to: 
* for valid number key press[1-5] --> sets to that slot(0-indexed)

### getSelectedSlot()

* Retrieves which slot is currently selected.
* Ensures the stored selectedSlot is still valid (within range).
* Returns -1 if nothing is selected or the selected slot is invalid.

### create() & focusItem()

* Registers an event listener so whenever the "focus item" event is triggered anywhere, this component will respond by calling onFocusItem() with the slot index.
* Reacts to the "focus item" event.
* Updates selectedSlot using setSelectSlot.
* Notifies other systems (UI, gameplay logic) by triggering "inventoryItemSelected".

## 3. Weapon Equipping System

### equipCurrentWeapon()

* Gets the InventoryComponent and PlayerActions from the entity.
* Checks that a valid slot is selected and contains a weapon.
* Updates inventory to mark this weapon as equipped.
* Triggers a "focusItem" event to refresh UI and game logic.
* Calls PlayerActions.equipWeapon() to visually equip and position the weapon.

### equipWeapon()

* If a weapon is already equipped, unequips it first.
* Stores the new weapon as currentWeapon.
* Enables its TextureRenderComponent so it becomes visible.
* Calls updateWeaponPosition() to place it in the player's hand.

### updateWeaponPosition()

* Updates the weapon's position relative to the player's current position.
* Works with physics if available, otherwise falls back to direct positioning.
* If player is facing right, weapon is offset positively.
* If player is facing left, weapon is mirrored to the other side.

# UML
<img width="1108" height="799" alt="Screenshot 2025-09-17 at 11 03 26 AM" src="https://github.com/user-attachments/assets/2d012f52-eb05-4333-9128-e210c37c30f2" />



# User Interface

See below how the how UI currently spawns player at the beginning.
<img width="207" height="242" alt="Screenshot 2025-09-17 at 9 26 15 AM" src="https://github.com/user-attachments/assets/1c8a85a9-2d7a-424b-9f3f-b6d8c96f7f37" />


