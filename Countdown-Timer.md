Countdown Timer is a simple utility for tracking countdowns during the game. It integrates with GameTime to measure elapsed time and can be paused, resumed, or queried for remaining time. It is designed to work with the game’s UI and screen systems, such as the end screen, to display elapsed or remaining time.

## Example
The time is started when the game begins. The end screen (DeathScreen or WinScreen) shows how long the player survived.

The Countdown Timer provides:
* Remaining time in milliseconds _(Displayed as MM:SS in user's screen)_
* Elapsed time in seconds _(via `(duration - remaining) / 1000)`_
* A flag to check if time is up
* Pause/ Resume functionality that hooks into to the game state _(pausing during the main game also pauses the timer)_

## Usage
### Creating a Timer
```
GameTime gameTime = new GameTime();
CountdownTimerService timer = new CountdownTimerService(gameTime, 60000); // 60s
```
### Check Remaining Timer and Display in Main Game Screen
```
long remainingMs = timerService.getRemainingMs();
int min = (int) (remainingMs / 60000);
int sec = (int) ((remainingMs / 1000) % 60);
String timeText = String.format("%02d:%02d", min, sec);
```

### Detecting Completion
```
if (countdownTimer.isTimeUP()) {
            setDeathScreen(); \\ Lose the game
}
```

### Pause and Resumer
```
// Pause the countdown timer
timer.pause();
// Resume the countdown timer
timer.resume();
```