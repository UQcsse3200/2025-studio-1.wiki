# Objectives - Death Screen
Objective: Verify Screen loads correctly when player dies
* Setup: Start the main game and allow player character to lose all health
* Execution: Let player character dies by getting ghosts' attack
* Expected Outcomes:
    * Death Screen is displayed
    * Background image (menu_background.png) is shown
    * "Defeated" label is displayed and scaled appropriately
    * Round and time labels are visible but not bind to game at current sprint
    * Two buttons ("Try Again" and "Main Menu") are displayed

Objective: Verify "Try Again" button restarts the game
* Setup: Load the Death Screen
* Execution: Click "Try Again" button
* Expected Outcomes:
    * Debug log: "Try Again Button clicked" is recorded    
    * Screen switches to Main Game screen
    * Player starts from the beginning of the game: health is full and map is reloaded

Objective: Verify "Main Menu" button switches to Main Menu screen
* Setup: Load the Death Screen
* Execution: Click "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Death Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/4fab57da4a5c2599b76ec4770b51cb38cd0c1cff/assets/wiki/death_screen_recording.mp4)

# Objectives - Win Screen
Objective: Verify Win Screen loads correctly
* Setup: Start the main game
* Execution: Load terminal by clicking `fn+f1` and type `winscreen` to terminal
* Expected Outcomes:
    * Win Screen is displayed
    * Background image (menu_background.png) is shown
    * "Victory" label is displayed and scaled appropriately
    * Round and time labels are visible but not bind to game at current sprint
    * Two buttons ("Continue" and "Main Menu") are displayed

Objective: Verify "Main Menu" button restarts the game
* Setup: Load the Win Screen
* Execution: Click "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Win Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/4fab57da4a5c2599b76ec4770b51cb38cd0c1cff/assets/wiki/win_screen_recording.mp4)

# Objectives - Pause Screen
Objective: Verify Pause Screen loads correctly
* Setup: Start the main game
* Execution: Press `esc` on keyboard
* Expected Outcomes:
    * Debug log: "ESC pressed" is recorded   
    * Pause Screen overlay is displayed
    * Player character and ghosts stop moving
    * Player character cannot move using W, A, S, D keys
    * Buttons ("Resume", "Restart" and "Main Menu") are visible and clickable

Objective: Verify "Resume" button continues the game
* Setup: Load the Pause Screen overlay
* Execution: Click "Resume" button
* Expected Outcomes:
    * Debug log: "Resume button clicked" is recorded   
    * Game resumes from paused state (player and ghosts start moving again)
    * Pause Screen overlay is removed

Objective: Verify "Restart" button restarts the game
* Setup: Load the Pause Screen overlay
* Execution: Click "Restart" button
* Expected Outcomes:   
    * Debug log: "Restart button clicked" is recorded   
    * Screen switches to a new Main Game screen
    * Player starts from the beginning of the game: health is full and map is reloaded

Objective: Verify "Main Menu" button switches to Main Menu screen
* Setup: Load the Pause Screen overlay
* Execution: Click "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Pause Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/4fab57da4a5c2599b76ec4770b51cb38cd0c1cff/assets/wiki/pause_screen_recording.mp4)