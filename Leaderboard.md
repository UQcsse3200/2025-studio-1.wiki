# Overview
The Leaderboard feature introduces a way for players to track and compare their in-game performance across multiple runs within a single session. It provides visibility into currency earned and time survived for each completed round, allowing players to measure improvement over time.
The initial scope is limited to local session storage only: leaderboard entries reset when the player exits the game. Future tickets could extend this to include persistence across sessions or online/global leaderboards.

<img width="800" height="500" alt="Screenshot 2025-10-07 at 11 35 41 AM" src="https://github.com/user-attachments/assets/d3adaf07-d766-4f6c-89e4-eabe278219d1" />

## Feature Summary

| **Feature** | **Description** |
|--------------|-----------------|
| **Leaderboard UI** | Displays a clean, ranked list of completed game runs (time + currency). |
| **Score Submission** | Automatically records the player's stats when a round ends. |
| **Data Management** | Stores runs locally during a session, clears upon exit. |
| **Navigation** | Accessible via button on the death/win screen. |
| **Session Reset** | Clears stored entries when the game restarts or exits. |

## Sub-Features & Components

### 1. Leaderboard UI

* Dedicated leaderboard screen with a clean and accessible layout.
* Displays **High Score** in the center top and followed by each round’s:
  - **Round number** (Round 1, Round 2, etc.)
  - **Time survived** (formatted in in MM:SS)
  - **Score **(calculated by **Currency + time**)
* Accessible after the game ends (player dies) by a button on the end screen.
* Displays player runs in a ranked/chronological list.
* UI built using Table, Label, and ScrollPane from the Scene2D UI library.
* The display auto-updates as new runs are recorded.
* Buttons at the bottom:
  - Main Menu:- returns player to start screen
  - Try Again:- restarts a new round
  - Exit Game:- closes the game and resets leaderboard

### 2. Leaderboard Data Management

* Stores each completed run’s time and currency at the end of a round.
* Maintains multiple entries during the session.
* Resets the leaderboard once the game is exited.

### 3. Score Submission Flow

* Automatically records player data (time + currency) when a round ends.
* Appends new entries in highest order of score(e.g., Round 1, Round 3, Round 2).
* On death/win screen, the player can access the leaderboard using a dedicated button.
* Upon exiting the game, all leaderboard data is cleared from memory.

**Example Flow:**

1. Start the game: leaderboard is empty.
2. High score is set to 0. 
3. Complete Round 1: data stored as Round 1 (time + currency).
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
<img width="3840" height="646" alt="Untitled diagram | Mermaid Chart-2025-10-07-042832" src="https://github.com/user-attachments/assets/19f3d5f1-206c-49c0-a1a9-e274deed9527" />

### Sequence Diagram
<img width="1704" height="737" alt="Screenshot 2025-10-07 at 4 24 14 PM" src="https://github.com/user-attachments/assets/1af06b6c-8f60-406e-bb17-1c5493f04d1c" />


### Testing

### Dependencies
Score Tracking System → provides round completion data (time + currency).
UI Framework → used for navigation and displaying leaderboard entries.
Game Session Manager → ensures leaderboard resets correctly between sessions.
UI HUD → provides timer and text colour updates for run information.
Leaderboard UI → provides the menu navigation and leaderboard screen.