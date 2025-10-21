# Introduction 
The pause and resume feature is used for stopping all actions in the game and allows the user to adjust settings, quit, resume, save and load. 

## Overview of pause display
After the 'esc' key is pressed the game will freeze all entities and display the pause screen Ui until the game is resumed. While in this state the internal game clock is stopped preventing any actions outside interacting with the Pause screen can occur. Additionally any button presses (excluding the debug terminal, 'esc' key, and clicking the buttons on screen) will not be validated. Whilst this screen is open the player can resume by pressing 'esc' or by clicking the resume button, save the game, access settings or quit to the main menu screen.

---
<img width="1919" height="985" alt="image" src="https://github.com/user-attachments/assets/abe46931-d5cb-4431-bfe0-240e73678c6f" /> <br>
## Save Button
the save button will save the game as is described in [Saving and loading](https://github.com/UQcsse3200/2025-studio-1/wiki/Saving-Loading) at which point the game will exit and the terminal will display whether or not the game was saved successfully

## Testing
**Unit testing**

The `PauseMenuDisplayTest`  covers the following cases:
* **Headless Setup:-** Verifies the pause menu screen can be created properly in a headless (non-graphical) testing environment without loading actual game graphics or UI assets.
* **Z-Index Verification:-** Confirms the pause screen always appears on top of the main game and HUD layers, ensuring it visually overlays everything when activated.
* **Button UI Construction:-** Checks that all key buttons like Resume, Restart, Main Menu, and Save are correctly built in the user interface, even when game assets (fonts, skins) aren’t loaded.
* **Button Interaction Logic:-** Ensures that when a button is used, the correct sound effect plays through the game’s ButtonSoundService and that the appropriate action (e.g., screen switch or resume trigger) occurs.
* **ESC Key Handling:-** Tests that pressing the ESC key resumes the game only once per press, preventing duplicate pause/resume actions from a single key event.
* **Dimmer Cleanup:-** Confirms that the background dimmer overlay (the dark transparent layer) is properly removed from the screen when the pause menu is closed or the game resumes.

**Manual Testing**
1. Open the game and press ESC -> The game should freeze, showing a dimmed background and the Pause Menu UI in the center.
2. Check that no gameplay continues -> Player movement, enemies, or animations should all stop while the menu is open.
3. Test each button:
   * Resume: Returns to gameplay. The pause menu and dimmer disappear.
   * Restart: The current level restarts, and gameplay resumes from the beginning.
   * Main Menu: Returns to the game’s main menu screen.
   * Save: Triggers a save confirmation and exits to the main menu.
4. Press ESC again while paused -> The menu should close and gameplay should resume normally (only one ESC press should work per pause).
5. Close the game and re-open it -> Ensure the pause menu does not remain on screen and the dimmer overlay should be gone.
6. Check click sounds -> Each button click should play a short “click” sound (via `ButtonSoundService`).
