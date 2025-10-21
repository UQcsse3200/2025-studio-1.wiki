# Test Environment
**Unit tests:** JUnit

**UI:** logger.debug messages

## ScreensTest
### 1. `constructor_initializesDeathScreenUiAndStage_withoutErrors()`
* Objective: Death Screen boots with services, stage, and UI
* Setup: Mock `images/death_screen_background.png` texture; new `DeathScreen(game)`
* Assert:
  * `getStage()` not null
  * `getUiDisplay()` not null
  * `createUIScreen(stage)` returns an `Entity` with `InputDecorator` and `BaseEndScreenDisplays`
### 2. `updateTime_callsDeathUiDisplaySetElapsedSeconds()`
* Objective: Timer updates are forwarded to the end-screen UI in Death Screen
* Setup: Reflectively inject a mocked `BaseEndScreenDisplays` into `DeathScreen.uiDisplay`; call `updateTime(42L)`
* Assert: `uiDisplay.setElapsedSeconds(42L)` called with `42`
### 3. `constructor_initializesWinScreenUiAndStage_withoutErrors()`
* Objective: Win Screen boots with services, stage, and UI
* Setup: Mock `images/win_screen_background.png` texture; new `WinScreen(game)`
* Assert:
  * `getStage()` not null
  * `getUiDisplay()` not null
  * `createUIScreen(stage)` returns an `Entity` with `InputDecorator` and `BaseEndScreenDisplays`
### 4. `updateTime_callsWinUiDisplaySetElapsedSeconds()`
* Objective: Timer updates are forwarded to the end-screen UI in Win Screen
* Setup: Reflectively inject a mocked `BaseEndScreenDisplays` into `WinScreen.uiDisplay`; call `updateTime(42L)`
* Assert: `uiDisplay.setElapsedSeconds(42L)` called with `42`

# Unit Test Plan
## PauseMenuDisplayTest
### 1. `build_addsDimmer_andButtons_exist()`
* Objective: Ensure the pause overlay builds correctly
* Setup: Create `PauseMenuDisplay`, attach to an `Entity`, call `create()`, capture actors added to the Stage
* Assert:
  * A dimmer `Image` is added to the Stage.
  * Root `Table` exists
  * Buttons "Resume", "Restart", "Main Men"u, "Save" are present
### 2. `resumeButton_triggersResume_and_playsClick()`
* Objective: "Resume" button triggers the `resume` event and plays click sound
* Setup: Subscribe `ui.getEvents().addListener("resume", …)`; find "Resume" button; fire `ChangeEvent`
* Assert:
  * `ButtonSoundService.playClick()` called
  * `resume` event count == 1
### 3. `restartButton_switchesToMainGame_and_playsClick()`
* Objective: "Restart" button switches screen and plays sound
* Setup: Find "Restart"; fire `ChangeEvent`
* Assert:
  * `playClick()` called
  * `game.setScreen(GdxGame.ScreenType.MAIN_GAME)` called
### 4. `mainMenuButton_switchesToMainGame_and_playsClick()`
* Objective: "Main Menu" button switches screen and plays sound
* Setup: Find "Main Menu"; fire `ChangeEvent`
* Assert:
  * `playClick()` called
  * `game.setScreen(GdxGame.ScreenType.MAIN_MENU)` called
### 5. `saveButton_switchesToMainGame_and_playsClick()`
* Objective: "Save" button triggers the `save` event
* Setup: Subscribe `ui.getEvents().addListener("save", …)`; find "Save"; fire `ChangeEvent`
* Assert:
  * `playClick()` called
  * `save` event count == 1
### 6. `zIndex_isHigh()`
* Objective: Pause UI draws above everything
* Setup: New `PauseMenuDisplay()`
* Assert: `getZIndex() == 100f`
### 7. `dispose_runsWithoutException()`
* Objective: Cleanup removes dimmer and releases resources safely
* Setup: `create()`; then call `dispose()`
* Assert: No exception thrown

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