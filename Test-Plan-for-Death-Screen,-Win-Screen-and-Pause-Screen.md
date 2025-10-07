# Manual UI Test Plan
## Death Screen
Objective: Verify Screen loads correctly
* Setup: Start the main game
* Execution (Any of the following): 
  1. Let player character die by getting attacked by enemies 
  2. Let timer counts down to 0
  3. Load terminal by clicking `fn+f1` and type `deathScreen` to terminal
* Expected Outcomes:
    * Death Screen is displayed
    * Background image (death_screen_background.png) is shown
    * "Defeated" label is displayed and scaled appropriately
    * Round and time labels are displayed
    * Two buttons ("Try Again" and "Main Menu") are displayed

Objective: Verify "Try Again" button restarts the game
* Setup: Load the Death Screen
* Execution: Click the "Try Again" button
* Expected Outcomes:
    * Debug log: "Try Again Button clicked" is recorded    
    * Screen switches to Main Game screen
    * Player starts from the beginning of the game: health is full and map is reloaded

Objective: Verify "Main Menu" button switches to Main Menu screen
* Setup: Load the Death Screen
* Execution: Click the "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Death Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/ba76c21a52979d4770c2116e2bd6eda7b58934ee/assets/wiki/death_screen_recording.mp4)

## Win Screen
Objective: Verify Win Screen loads correctly
* Setup: Start the main game
* Execution: Load terminal by clicking `fn+f1` and type `winScreen` to terminal
* Expected Outcomes:
    * Win Screen is displayed
    * Background image (win_screen_background.png) is shown
    * "Victory" label is displayed and scaled appropriately
    * Round and time labels displayed
    * Two buttons ("Continue" and "Main Menu") are displayed

Objective: Verify "Main Menu" button restarts the game
* Setup: Load the Win Screen
* Execution: Click the "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Win Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/ba76c21a52979d4770c2116e2bd6eda7b58934ee/assets/wiki/win_screen_recording.mp4)

## Pause Screen
Objective: Verify Pause Screen loads correctly
* Setup: Start the main game
* Execution: Press `esc` on keyboard
* Expected Outcomes:
    * Debug log: "ESC pressed" is recorded   
    * Pause Screen overlay is displayed
    * Player character, enemies, and timer stop moving
    * Player character cannot be moved
    * Buttons ("Resume", "Restart" and "Main Menu") are visible and clickable

Objective: Verify "Resume" button continues the game
* Setup: Load the Pause Screen overlay
* Execution: Press `esc` on keyboard or click the "Resume" button
* Expected Outcomes:
    * Debug log: "Resume button clicked" is recorded
    * Pause Screen overlay is removed
    * Game resumes from paused state (enemies and timer start moving again; player character can be moved)

Objective: Verify "Restart" button restarts the game
* Setup: Load the Pause Screen overlay
* Execution: Click the "Restart" button
* Expected Outcomes:   
    * Debug log: "Restart button clicked" is recorded   
    * Screen switches to a new Main Game screen
    * Player starts from the beginning of the game: health is full and map is reloaded

Objective: Verify "Main Menu" button switches to Main Menu screen
* Setup: Load the Pause Screen overlay
* Execution: Click the "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu button clicked" is recorded    
    * Screen switches to Main Menu screen

[▶ Pause Screen Demo](https://github.com/UQcsse3200/2025-studio-1/raw/ba76c21a52979d4770c2116e2bd6eda7b58934ee/assets/wiki/pause_screen_recording.mp4)