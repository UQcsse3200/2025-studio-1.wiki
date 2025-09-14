# Objectives - Tutorial System
**Objective:** Verify Screen loads correctly when `Tutorial` button is clicked in Main Menu

**Setup:** Have Main Menu opened
**Execution:** Click on `Tutorial` button
**Expected Outcomes:**
* Background image (menu_background.png) is shown
* First step of the Tutorial is displayed:
  * A Title Label 'Welcome' is displayed at the top
  * A description Label 'Use WASD to move your character.' is displayed below the Title Label
  * An Animated Clip is displayed below the description label

# Test Environment
**Unit tests:** JUnit

**UI:** logger.debug messages

# Unit Test Plan
## TutorialStepTest
### 1. `gettersReturnSetValues()`
* Objective: Verify that step getters return values
* Setup: Create `TutorialStep("Title","Use WASD", clip)`
* Assert: Title/description/clip getters return the same instances/values
### 2. `allowNullClip()`
* Objective: Veify that clip can be null
* Setup: new `TutorialStep("OnlyText","No clip", null)`
* Assert: `getClip()` is null

## TutorialClipTest
### 1. `storesFields()`
* Objective: Verify that data object stores clips correctly
* Setup: `new TutorialClip("images/tutorial/move","frame_%04d.png",25,12f,true)`
* Assert: All fields match constructor inputs (folder, pattern, frameCount, fps, loop)

## AnimatedClipImageTest
### 1. `negativeFrameCountThrows()`
* Objective: Reject invalid clip configuration
* Setup: Create a `TutorialClip` with `frameCount = -1` and pass to `AnimatedClipImage`.
* Expect: `IllegalArgumentException`

# UI Test Plan
### Objective: Verify Tutorial Page displays correctly
* Setup: Go to main menu
* Execution: Click on the `Tutorial` button
* Expected Outcomes:
    * Tutorial screen is displayed
    * Background image(background.png) is shown
    * Title("Welcome!", "Use WASD to move your character.") is shown
    * Demo video is shown and playing in loops
    * Arrows(left/right) are shown
    * 'Main Menu' button is shown

### Objective: Arrows navigate between steps
* Setup: Load the tutorial page
* Execution: Click on the left/right arrows
* Expected Outcomes:
    * Debug log: "Previous Button clicked" is recorded
    * Debug log: "Next Button clicked" is recorded
    * Clicking on the left arrow goes back to the previous step
    * Clicking on the right arrow goes to the next step

### Objective: 'Main Menu' button switches to main menu
* Setup: Load the tutorial page
* Execution: Click on 'Main Menu' button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded
    * Switches to main menu

