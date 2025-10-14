# Introduction 
The pause and resume feature is used for stopping all actions in the game and allows the user to adjust settings, quit, resume, save and load. 

## Overview of pause display
After the 'esc' key is pressed the game will freeze all entities and display the pause screen Ui until the game is resumed. While in this state the internal game clock is stopped preventing any actions outside interacting with the Pause screen can occur. Additionally any button presses (excluding the debug terminal, 'esc' key, and clicking the buttons on screen) will not be validated. Whilst this screen is open the player can resume by pressing 'esc' or by clicking the resume button, save the game, access settings or quit to the main menu screen.

---
<img width="1919" height="985" alt="image" src="https://github.com/user-attachments/assets/abe46931-d5cb-4431-bfe0-240e73678c6f" /> <br>
## Save Button
the save button will save the game as is described in [Saving and loading](https://github.com/UQcsse3200/2025-studio-1/wiki/Saving-Loading) at which point the game will exit and the terminal will display whether or not the game was saved successfully
