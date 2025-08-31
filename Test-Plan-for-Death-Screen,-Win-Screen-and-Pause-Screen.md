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

Objective: Verify "Main Menu" button restarts the game
* Setup: Load the Death Screen
* Execution: Click "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen

# Objectives - Win Screen
Objective: Verify Win loads correctly
* Setup: Start the main game
* Execution: Load terminal by clicking `fn+f1` and type `winscreen` to terminal
* Expected Outcomes:
    * Win Screen is displayed
    * Background image (menu_background.png) is shown
    * "Victory" label is displayed and scaled appropriately
    * Round and time labels are visible but not bind to game at current sprint
    * Two buttons ("Continue" and "Main Menu") are displayed

Objective: Verify "Main Menu" button restarts the game
* Setup: Load the Death Screen
* Execution: Click "Main Menu" button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded    
    * Screen switches to Main Menu screen