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

<img width="1920" height="1200" alt="Screenshot 2025-09-17 at 11 15 29 AM" src="https://github.com/user-attachments/assets/cdd0f554-44f6-4c96-86df-d054b57b5bbd" />



