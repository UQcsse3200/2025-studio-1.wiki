# Description

The Pool minigame can be played at the billiards table located in the casino room.  
It is a two–player 8-ball style pool game featuring full physics simulation, turn-based rules, and score tracking.  

Players alternate turns by taking shots with the cue ball to pot object balls into one of six pockets.  
The active player continues their turn after each successful pot and forfeits their turn on a miss or foul.  
If the cue ball is pocketed (scratch), the opponent gains control and receives ball-in-hand.  
The first player to pot all their assigned balls wins the round.

This game integrates Box2D physics for realistic ball motion, collision response, and pocket detection.  
All scoring, fouls, and turn changes are handled by the in-game rules engine, while the UI displays scores, current turn, and cue controls.

---

<img width="240" height="136" alt="table" src="https://github.com/user-attachments/assets/dc7b2e7d-88a1-441d-9c0f-cdb323414459" />
Source: https://chasersgaming.itch.io/asset-pack-8-ball-pool-sms

---

## Game UI

The Pool Game features a fully interactive UI that includes a cue control interface, power slider, aim guide, and player HUD.

* **Cue Control** — Click and drag on the table to aim; adjust shot strength with the power slider.  
* **Power Bar** — Displays current shot strength and scales the cue ball’s impulse accordingly.  
* **Turn Indicator** — Shows whose turn it is (Player 1 or Player 2).  
* **Scoreboard** — Updates dynamically as balls are potted.  
* **Foul Display** — Displays messages for scratches or invalid shots.  
* **Buttons** —  
  - **Rack:** Resets and sets up a new game.  
  - **Shoot:** Executes the current aimed shot.  
  - **Reset:** Restarts the match from the beginning.  
  - **Close:** Exits the Pool UI and returns to free exploration.

The visual layout uses stylized billiard textures, realistic ball sprites, and smooth cue animations.  
A transparent aiming guide helps players line up shots and visually see trajectory limits based on table collisions.
---

### Physics and Rules

Under the hood, the Pool Game uses:
* **Box2D Physics:** Custom `PoolWorld`, `TableBuilder`, and `BallFactory` systems simulate accurate movement and collision response.  
* **PocketContactSystem:** Detects when balls enter pockets and triggers score or foul events.  
* **BasicTwoPlayerRules:** Handles turns, scoring, and fouls between two alternating players.

The system is modular, allowing future rule variations (e.g. 9-ball or solo practice) without code duplication.
