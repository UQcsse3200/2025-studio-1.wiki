# Test Environment
Unit test: JUnit
Logs: logger.debug messages

# Unit Test Plan
## CountdownTimerServiceTest
### 0. `beforeEach`
Setup: 
* Create a mock GameTime returning 0L.
* Create a CountdownTimerService with a duration of 5000ms

### 1. `testStartingGameRemainingTime()`
* Objective: Verify that the timer initialises correctly with the full duration and that time up status is false at the start
* Assert: getRemainingMs() returns full duration/ isTimeUP() returns false

### 2. `testCountdown()`
* Objective: Ensure the remaining time decreases as the game time runs continuously.
* Setup: Mock GameTime.getTime() to return 2000L.
* Assert: getRemainingMs() returns full duration/ isTimeUP() returns false

### 3. `testTimesUp()`
* Objective: Confirm that the timer reports zero remaining time and flags time-up when duration is reached.
* Setup: Mock GameTime.getTime() to return 5000L.
* Assert: getRemainingMs() returns 0 ms/ isTimeUP() returns true

### 4. `testHandleNegativeRemainingTime()`
* Objective: Ensure the timer handles overflow correctly and never returns negative values.
* Mock GameTime.getTime() to return 6000L.
* Assert: getRemainingMs() returns 0 ms/ isTimeUP() returns true

### 5. `testPauseAndResumeTimer()`
* Objective: Verify that the timer correctly pauses and resumes
* Setup:
    1. Set GameTime.getTime() to 2000L (should leave 3000 ms).
    2. Call pause(); change time to 4000L.
    3. Call resume(); change time to 6000L.
* Assert: While paused, remaining time stays 3000 ms/ After resuming, remaining time correctly reduces to 1000 ms.

### 6. `testIsPausedFlag()`
* Objective: Ensure the pause/resume flags reflect correctly
* Setup: Start timer, then call pause(), then call resume()
* Assert
    * Initially: isPaused is false
    * After pause(): isPaused() is true
    * After resume(): isPaused() is false

### 7. `testGetDuration()`
* Objective: Verify that the duration returned by getDuration() matches the initialized value
* Setup: Initialise timer with duration 5000 ms
* Assert: getDuration() equals 5000 ms

# Manual Test Plan
### Objective: Verify Timer displays correctly in game
* Execution: Start a new game
* Expected Outcomes: 
    * Timer starts counting from 4 minutes
    * On-screen timer decreases accurately with elapsed time

### Objective: Pause and Resume Functionality
* Setup: Start a new game
* Execution: Pause the game, wait a few seconds, then resume
* Expected Outcomes: 
    * Timer freezes during pause and continues correctly after resuming

### Objective: Timer reaches zero
* Setup: Start a new game
* Execution: Let the timer run out.
* Expected: 
    *  Game ends and triggers the Death Screen that shows 'Time: 4:00'

### Objective: Timer reaches zero
* Setup: Start a new game
* Execution: Wait a few seconds and enter 'Winscreen' in Terminal to simulate the game ending.
* Expected: 
    *  The Win Screen correctly displays the time used — for example: Time: 00:08 (if 8 seconds have passed since the start).