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
* Setup: Create a `TutorialClip` with `frameCount = -1` and pass to `AnimatedClipImage`
* Expect: `IllegalArgumentException`
### 2. `missingFrameThrows()`
* Objective: Fails when any frame file is missing
* Setup: Use a non-existent folder and build `AnimatedClipImage`
* Expect: `GdxRuntimeException`
### 3. `zeroFpsBuilds()`
* Objective: Cover fps = 0 branch (clamps to 1 FPS)
* Setup: Create two empty frame files; build a clip with fps = 0f
* Expect: Construction succeeds (no exception)
### 4. `loopingAdvancesFrame()`
* Objective: Verify `act()` advances frames when looping
* Setup: Two frames, fps = 1f, loop = true; call `act(>1)`
* Expect: Drawable’s `TextureRegion` changes (`assertNotSame`)
### 5. `nonLoopingClampsToLastFrame()`
* Objective: Verify non-looping animation clamps to the last frame
* Setup: Three frames, fps = 10f, loop = false; call `act(10)` twice
* Expect: Drawable’s `TextureRegion` remains the same on subsequent calls (`assertSame`)
### 6. `disposeAssetsUnloadsTextures()`
* Objective: Ensure cleanup unloads all frame textures
* Setup: Build with two frames; call `disposeAssets()`; inspect fake `ResourceService`
* Expect: Exactly two paths unloaded (`assertEquals(2, unloaded.size())`)
### 7. `removeCallsDisposeAssets()`
* Objective: Ensure `remove()` frees textures
* Setup: Build with two frames; call `remove()`; inspect fake `ResourceService`
* Expect: Exactly two paths unloaded (`assertEquals(2, unloaded.size())`)

## TutorialScreenDisplayTest
### 1. `startsAtFirstStep()`
* Objective: Verify that tutorial begins on the first page
* Setup: Construct `TutorialScreenDisplay` with two steps, call create()
* Assert: `currentStep == 0`
### 2. `mainMenuButtonSwitchesScreen()`
* Objective: Verify that the 'Main Menu' button returns to the main menu
* Setup: Call `display.backMainMenu()`
* Assert: `verify(mockGame).setScreen(GdxGame.ScreenType.MAIN_MENU)`
### 3. `nextAndPreviousButtonChangesStep()`
* Objective: Verify that the 'Previous' and 'Next' buttons change steps
* Setup: Record initial `currentStep`, call `showStep(initial)`, increment `currentStep` and call `showStep(...)`, then decrement and call `showStep(...)` again
* Assert: Index moves to 1 then back to 0
### 4. `testCreateMethodExecutesWithoutException()`
* Objective: Verify that create() builds the layout
* Setup: New display with two steps; call `create()`
* Assert: No exception thrown
### 5. `testLabelAndButtonCreatedCorrectly()`
* Objective: Verify the labels and buttons are created correctly
* Setup: Capture the `Table` passed to `stage.addActor(...)`
* Assert: No exception thrown
  * Title label text equals first step title
  * Description label text equals first step description
  * Presence of the 'Main Menu' button
  * Presence of 'Previous' and 'Next' buttons
### 6. `testShowStepWithClipLoadsAnimation()`
* Objective: Verify that a valid `TutorialClip` loads and displays an animated clip
* Setup: Create a `TutorialStep` with a real `TutorialClip`; call `showStep(0)`
* Assert: `AnimatedClipImage` is added to the UI without exception
### 7. `BadClip_hitsCatch_andShowsFallback()`
* Objective: Verify fallback message when clip load fails
* Setup: Provide a `TutorialClip` pointing to a nonexistent folder
* Assert: Label “Demo unavailable” is displayed
### 8. `prevAndNext_buttons_playClickSound()`
* Objective: Verify that navigation arrows play click sounds
* Setup: Mock `ButtonSoundService`; find left/right arrows
* Assert: `verify(mockSound).playClick(`) called at least twice (once per click)
### 9. `disposeRunsWithoutException()`
* Objective: Verify cleanup runs without errors
* Setup: Create display, call `create()` then `dispose()`
* Assert: No exception thrown

## TutorialScreenTest
### 1. `constructor_initializesTutorialScreenUiAndStage_withoutErrors()`
* Objective: Ensure the Tutorial screen wires services, stage, and UI correctly
* Setup: Mock `images/background.png` texture; new `TutorialScreen(game)`; call `tutScreen.createUIScreen(tutScreen.getStage())`
* Assert:
  * `getStage()` is not null
  * `createUIScreen(stage)` returns an `Entity` with `InputDecorator` and `TutorialScreenDisplay`

# Manual UI Test Plan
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
    * Debug log: "Previous Button clicked" or "Next Button clicked" is recorded
    * Clicking on the left arrow goes back to the previous step; Clicking on the right arrow goes to the next step

### Objective: 'Main Menu' button switches to main menu
* Setup: Load the tutorial page
* Execution: Click on 'Main Menu' button
* Expected Outcomes:
    * Debug log: "Main Menu Button clicked" is recorded
    * Switches to main menu

[▶ Tutorial Page Demo](https://github.com/UQcsse3200/2025-studio-1/raw/bddf56792728268064ad7f43c99f8d5b6d02f0e6/assets/wiki/tutorial_page_recording.mp4)
