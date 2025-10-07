Countdown Timer is a simple utility for tracking countdowns during the game. It integrates with GameTime to measure elapsed time and can be paused, resumed, or queried for remaining time. It is designed to work with the game’s UI and screen systems, such as the end screen, to display elapsed or remaining time.

## Example
The time is started when the game begins. The end screen (DeathScreen or WinScreen) shows how long the player survived.

The Countdown Timer provides:
* Remaining time in milliseconds _(Displayed as MM:SS in user's screen)_
* Elapsed time in seconds _(via `(duration - remaining) / 1000)`_
* A flag to check if time is up
* Pause/ Resume functionality that hooks into to the game state _(pausing during the main game also pauses the timer)_
* The timer becomes red in color in the last 10 seconds

Timer in game:
<img width="1920" height="194" alt="timer_example" src="https://github.com/user-attachments/assets/7d0d4dcf-75f9-407c-8960-5b08d7615e12" />

Timer in game (last 10 seconds):
<img width="1920" height="192" alt="timer_10s_example" src="https://github.com/user-attachments/assets/33f5f68a-aa44-4ecb-880e-09f95e6304b0" />

## UML
<img width="833" height="374" alt="timer_uml" src="https://github.com/user-attachments/assets/4456cb6e-d10c-4c62-b89c-d79f04645cbc" />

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