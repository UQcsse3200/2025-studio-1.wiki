Countdown Timer is a simple utility for tracking countdowns during the game. It integrates with GameTime to measure elapsed time and can be paused, resumed, or queried for remaining time. It is designed to work with the game’s UI and screen systems, such as the end screen, to display elapsed or remaining time.

## Example
The time is started when the game begins. The end screen (DeathScreen or WinScreen) shows how long the player survived.

The Countdown Timer provides:
* Remaining time in milliseconds _(Displayed as MM:SS in user's screen)_
* Elapsed time in seconds _(via `(duration - remaining) / 1000)`_
* A flag to check if time is up
* Pause/ Resume functionality that hooks into to the game state _(pausing during the main game also pauses the timer)_
