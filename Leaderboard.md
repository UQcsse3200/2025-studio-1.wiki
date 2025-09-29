# Overview
The Leaderboard feature introduces a way for players to track and compare their in-game performance across multiple runs within a single session. It provides visibility into currency earned and time survived for each completed round, allowing players to measure improvement over time.
The initial scope is limited to local session storage only: leaderboard entries reset when the player exits the game. Future tickets could extend this to include persistence across sessions or online/global leaderboards.
## Sub-Features & Components
### 1. Leaderboard UI
* Dedicated leaderboard screen with a clean and accessible layout.
* Accessible after the game ends (player dies) by a button on the end screen.
* Displays player runs in a ranked/chronological list.
### 2. Leaderboard Data Management
* Stores each completed run’s time and currency at the end of a round.
* Maintains multiple entries during the session.
* Resets the leaderboard once the game is exited.
### 3. Score Submission Flow
* Automatically records player data (time + currency) when a round ends.
* Appends new entries in chronological order (e.g., Run 1, Run 2, Run 3).


***

### Example flow:
Start of game: You cannot see the leaderboard.
After Round 1: Leaderboard button shows on the exit screen.
Click leaderboard button: Shows the currency and time of the game (and previous ones if played).
Upon exit: All stored data is cleared.

### Dependencies
Score Tracking System → provides round completion data (time + currency).
UI Framework → used for navigation and displaying leaderboard entries.
Game Session Manager → ensures leaderboard resets correctly between sessions.
UI HUD → provides timer and text colour updates for run information.
Leaderboard UI → provides the menu navigation and leaderboard screen.