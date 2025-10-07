# Overview
Item use and display is system specific to the player's inventory so that the player can select the weapons that are there. This system can be useful in certain scenarios:

1. When the player spawns in the game, it ensures the player does not have any weapon on its hand/body.
2. When the player wants to get equip a weapon on its body.

# Sprint-2 Implementation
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

Currently, equipping a weapon from a selected slot on pressing 'I' prints the message "<message>", allows player to attack with the weapon and unequipping with 'O' prints <message> and doesn't allow to attack with the weapon. 
(functionality for rendering the weapon so it actually displays in player's hand/body will be added in sprint-3)

# UML
<img width="1108" height="799" alt="Screenshot 2025-09-17 at 11 03 26 AM" src="https://github.com/user-attachments/assets/2d012f52-eb05-4333-9128-e210c37c30f2" />

# Testing
We tested the system in 2 ways :
### Manually 
* when the game starts the player spawns emty-handed.
* pressing 1-5 highlights the selected slot.

### PlayerActionsTest verifies that:
* when a valid key is pressed slot is getting selected.
* when inventory is empty nothing is selected(returns-1).
* when pressing invalid number key(other than 1-5) nothing is selected(returns -1).

(Weapon equipping tests will be added in sprint-3)

# User Interface

See below how the how UI currently spawns player at the beginning and highlights the selected slot.

<img width="697" height="275" alt="Screenshot 2025-09-17 at 11 15 33 AM" src="https://github.com/user-attachments/assets/563412c6-22ec-4d91-8a52-85f0c95dac69" />


# Sprint-3 Implementation
## Weapon Equipping System
The updated weapon equipping system allows player to hold all weapons in its hands with the press of a number key. Now the player can equip or unequip a selected weapon from the inventory by pressing the number key instead of 'I' or 'O'. The first click would select the slot, 2nd will equip a weapon on the player's body, and 3rd will unequip a weapon.

1. equipItem(String tex)
Creates an item from texture, sets its Z-index above the player, makes it static, spawns it, and attaches it to the player using its offset.

2. setItem(Entity item, Vector2 offset)
* Disposes of any existing item.
* Saves the new item and offset.
* Updates item’s position = player’s position + offset.

3. getZIndex() & setZIndex(Float value)
* Returns custom Z-index if set. Otherwise returns -entity.position.y (lower Y = front).
* Sets custom Z-index value. Higher value = drawn in front. Used so equipped items render above the player.

4. unequipItem()
* Calls setItem(null, null) to unequip.
* Clears item and offset in PlayerEquipComponent.
* Disposes of the old item automatically.


# UML
<img width="1466" height="740" alt="Screenshot 2025-10-07 at 1 21 18 PM" src="https://github.com/user-attachments/assets/f44a0e0a-870e-48e7-bfd7-439acc0d8c93" />


# Sequence Diagram
<img width="1052" height="730" alt="Screenshot 2025-10-07 at 1 19 13 PM" src="https://github.com/user-attachments/assets/9da5e823-3ef3-49ef-b422-f41d76197524" />


# Testing
We tested the system in 2 ways:

### Manually
While playing the game, the num key functionality can be verified visually

<img width="607" height="248" alt="Screenshot 2025-10-07 at 1 56 03 PM" src="https://github.com/user-attachments/assets/a649898b-cfdc-4bdc-8039-30560b3461e0" />


## Unit Testing 
### PlayerEquipComponentTest verifies the following :
* A new PlayerEquipComponent starts with no item (item == null) and zero offset (offset == (0,0)).
* Assigning an item and offset via setItem() correctly stores both values.
* Passing null to setItem() unequips the current item and clears the reference.
* Calling update() with no item equipped causes no errors or movement.
* Equipping an item positions it relative to the player and offset.
* Equipping a new item disposes of the previously equipped one.
* During updates, the equipped item follows the player’s position with the correct offset.

### KeyboardPlayerInputComponentTest verifies the following :
* Selecting an inventory slot with checkSlot(0) equips the item if none is equipped.
* Calling equipCurrentItem() sets equipped = true and keeps the same focused slot.
* Calling unequipCurrentItem() sets equipped = false and resets focusedItem = -1.