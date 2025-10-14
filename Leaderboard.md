# Overview
The Leaderboard feature introduces a way for players to track and compare their in-game performance across multiple runs within a single session. It provides visibility into currency earned and time survived for each completed round, allowing players to measure improvement over time.
The initial scope is limited to local session storage only: leaderboard entries reset when the player exits the game. Future tickets could extend this to include persistence across sessions or online/global leaderboards.

The high score of the leaderboard is calculated like this;
- If the player looses, no time bonus so only based on currency remaining.
- If the player wins, the remaining seconds of the timer is added as time bonus to the currency to calculate the high score.



**Example;**

Player loose; 5600 currency left + 0 time bonus = 5600 total score for that game.

Player win; 8315 currency left + 73 time bonus = 8388 total score for that game (73 comes from 1min 13sec remaining on timer).

<img width="800" height="500" alt="Screenshot 2025-10-08 at 9 46 00 am" src="https://github.com/user-attachments/assets/8749438e-c6c1-40d4-8c59-da2eb2fa8540" />

## Feature Summary

| **Feature** | **Description** |
|--------------|-----------------|
| **Leaderboard UI** | Displays a clean, ranked list of completed game runs (time + currency). |
| **Score Submission** | Automatically records the player's stats when a round ends. |
| **Data Management** | Stores runs locally during a session, clears upon exit. |
| **Navigation** | Accessible via button on the death/win screen. |
| **Session Reset** | Clears stored entries when the game restarts or exits. |

The leaderboard feature is made of a few small parts that work together. As you play, each finished run is saved as a simple record of how long you survived and how much currency you earned/have; these records are kept for the current play session only. The `Leaderboard Manager` holds those records and keeps them ordered so your best results appear at the top. A `Game Session` is just one “playthrough session,” and each new session starts with a fresh leaderboard so old results don’t carry over. The `Session Manager` starts and ends sessions and makes sure the leaderboard is cleared when you leave the game. On screen, the `Leaderboard Display` shows a title, your current best score, and a tidy list of runs, plus buttons to try again, go to the main menu, or exit. The `Leaderboard Screen` is simply the page that contains that display. Behind the scenes, a small `Service Locator` hands the display whatever it needs (like the leaderboard data or a click sound), and a tiny time helper formats seconds into easy-to-read “MM:SS.” Altogether, this keeps the logic simple, the screen clear, and your game results easy to understand.

## Sub-Features & Components

### 1. Leaderboard UI

* Dedicated leaderboard screen with a clean and accessible layout.
* Displays **High Score** in the center top and followed by each round’s:
  - **Round number** (Round 1, Round 2, etc.)
  - **Time survived** (formatted in in MM:SS)
  - **Score** (calculated by **Currency + time(sec)**)
* Accessible after the game ends (player dies) by a button on the end screen.
* Displays player runs in a ranked/chronological list.
* UI built using Table, Label, and ScrollPane from the Scene2D UI library.
* The display auto-updates as new runs are recorded.
* Buttons at the bottom:
  - Main Menu:- returns player to start screen
  - Try Again:- restarts a new round
  - Exit Game:- closes the game and resets leaderboard

### 2. Leaderboard Data Management

* Stores each completed run’s time, remaining time of timer and currency at the end of a round.
* Maintains multiple entries during the session.
* Resets the leaderboard once the game is exited.

### 3. Score Submission Flow

* Automatically records player data (time(sec) + currency) when a round ends.
* Appends new entries in highest order of score(e.g., Round 1, Round 3, Round 2).
* On death/win screen, the player can access the leaderboard using a dedicated button.
* Upon exiting the game, all leaderboard data is cleared from memory.

**Example Flow:**

1. Start the game: leaderboard is empty.
2. High score is set to 0. 
3. Complete Round 1: data stored as Round 1 (time(sec) + currency).
4. High score updates as we play rounds.
5. Click “Leaderboard”: see all recorded runs (Round 1, Round 2…).
6. Exit Game: leaderboard resets to empty state.
```mermaid
---
---
config:
  layout: fixed
---
flowchart LR
    A(("Game Start")) --> B(("Play one game: Win/Lose"))
    B --> C(("Death Screen"))
    B --> J(("Win Screen"))
    C --> D(("Leaderboard Button Clicked"))
    J --> D

    subgraph horizontal_flow [ ]
        direction LR
        D --> E(("Leaderboard Screen"))
        E --> F(("Highest Score + Round Data visible"))
        F --> G{"Player Action Buttons"}
    end

    G -- Try again --> B
    G -- Main Menu --> H(("Returns to Main Menu"))
    G -- Exit Game --> I(("Leaves the game and clears all the round scores"))
```

***


### UML
<img width="1700" height="500" alt="Untitled diagram | Mermaid Chart-2025-10-07-042832" src="https://github.com/user-attachments/assets/19f3d5f1-206c-49c0-a1a9-e274deed9527" />

### Sequence Diagram
<img width="1704" height="737" alt="Screenshot 2025-10-07 at 4 24 14 PM" src="https://github.com/user-attachments/assets/1af06b6c-8f60-406e-bb17-1c5493f04d1c" />


## Testing
We verify the leaderboard feature with focused unit tests (pure logic), plus a light UI/LibGDX “headless” test for the screen actions. Below are the test classes:
### **Unit tests**
`LeaderBoardManagerTest`
* Validates the core leaderboard logic — ensuring addRound() inserts and sorts entries by descending score (currency + time), getLeaderBoard() returns a consistent list without nulls, setLeaderboard() safely handles null input and re-sorts, and reset() clears data completely while preserving internal stability.

`RoundDataTest`
* Checks that RoundData correctly stores currency and time values, computes scores accurately across normal and edge cases (zero or large inputs), and maintains consistent equality and hashing behavior when used in collections.

`SessionManagerTest`
* Ensures session lifecycle correctness — startNewSession() creates unique sessions with incrementing IDs, getCurrentSession() always references the latest active session, and endSession() properly resets the active leaderboard and nulls the session to avoid reuse.

`GameSessionTest`
* Confirms that a GameSession correctly assigns its session ID, creates a new LeaderBoardManager on initialization, and that each new session begins with a clean, empty leaderboard ready for use.


### **UI/Service wiring tests (headless LibGDX + static mocks)**
`LeaderboardScreenDisplayTest` ensures non-rendering logic invoked by UI actions and the private getHighestScore() method.

* Start a headless LibGDX app in @BeforeAll so Gdx.files, Gdx.app, Gdx.gl20 aren’t null:
```
app = new HeadlessApplication(new ApplicationAdapter(){}, new HeadlessApplicationConfiguration());
Gdx.gl20 = mock(GL20.class);
Gdx.gl = Gdx.gl20;
```
* Mock static ServiceLocator.getLeaderBoardManager() and getButtonSoundService() using Mockito-inline:
```
try (MockedStatic<ServiceLocator> sl = mockStatic(ServiceLocator.class)) {
  sl.when(ServiceLocator::getLeaderBoardManager).thenReturn(mockLbm);
  sl.when(ServiceLocator::getButtonSoundService).thenReturn(mockSound);
  // tests...
}
```
* It covers getHighestScore() returns 0 on null/empty LBM and max when present, onStart() plays click and calls game.setScreen(MAIN_GAME) and onExit() plays click and calls game.exit().

### Dependencies
Score Tracking System → provides round completion data (time + currency).
UI Framework → used for navigation and displaying leaderboard entries.
Game Session Manager → ensures leaderboard resets correctly between sessions.
UI HUD → provides timer and text colour updates for run information.
Leaderboard UI → provides the menu navigation and leaderboard screen.