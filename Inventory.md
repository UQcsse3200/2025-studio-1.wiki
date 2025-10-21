
The Player inventory is the underlying class for which many of the player package classes interact with. The inventory allows players to see a small sprite of their currently equipped item and all their other items that are in their inventory, while also showing slots that arent filled. These are linked with the number keys 1 - 5 for the 5 spaces in the inventory.<br>
The use of currency is linked in with inventory and will allows the player to purchase items and weapons to throughout the map. The currency is in the form of processor's a stylistic choice for the robotic enemies the player will be fighting throughout the game. The player is given 1000 processors at the start of the game, which they can use for gambling or upgrades.

***
## Components 
The InventoryComponent class has methods for setting, getting and removing items from the inventory including their textures, as well as adding to the specific index in the inventory bar. This and the methods for adjusting the processor counts that can buy items and weapons.

## UML 
<img width="1000" height="871" alt="Screenshot 2025-09-02 200423" src="https://github.com/user-attachments/assets/3cbc25b2-e87b-42cd-9f1a-4964e9419cf4" /> <br>
# Sprint 1 Implementation

## Features 
* Added a basic UI to show the currently selected inventory slot. Future updates will include new sprites.
* Inventory handler - added the functionality for successfully storing items in the inventory as well as the basis for the currency system of processor's. 
* Functions for removing an item from the inventory.
## User interface 

See below for how the UI currently displays information at the end of sprint 1. This interface will be further refined in later sprints to match the projects current art styles. 

As seen below the user can see their currently selected inventory slot.<br>
<img width="287" height="130" alt="Screenshot 2025-09-02 125450" src="https://github.com/user-attachments/assets/c6fb5532-34d4-4cf6-a381-046f4b604f3f" /><br>
Inventory slots with items in them.<br>
<img width="528" height="126" alt="Screenshot 2025-09-02 125842" src="https://github.com/user-attachments/assets/de5897b0-ac7e-4344-8640-b6d7f0bf5ba6" />
