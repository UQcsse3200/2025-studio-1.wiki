# Description
The Robot Fighting Game, titled Clanker Royale, is an interactive minigame located within the casino area.
Players pit their chosen robot fighters against an opponent in a high-energy arena battle featuring dynamic animations, encouragement mechanics, and real-time combat simulation.

Players select one of two Clankers, place a bet, and then encourage their fighter mid-battle to boost performance. The match plays out automatically as both robots exchange attacks, with the player’s encouragement affecting damage output and overall morale.
Victory, defeat, or draw is determined by each fighter’s remaining health when the round ends.

The game combines cinematic UI presentation with randomised combat logic, animated fighters, and reactive narration — creating an exciting “robot sports” experience that blends strategy, timing, and luck.

## Assets
This minigame utilises only **existing** game assets 

<img width="200" height="200" alt="ghostGPT" src="https://github.com/user-attachments/assets/9a209b01-09c9-4de4-b00d-0d380e739538" /> ghostGPT.png

<img width="200" height="200" alt="Deepspin" src="https://github.com/user-attachments/assets/4a0a2d06-5a70-454c-b96c-e934ecc2b2a8" /> Deepspin.png

## Game UI

The Clanker Royale interface features a layered and animated 2D arena built using Scene2D.
All transitions, effects, and combat narration are handled through the `RobotFightingDisplay` component.

**Screens**
* Welcome Screen – Introduces the player with title text and a “Start Game” button.
* Bet Screen – Allows players to set their wager using “+10” and “−10” buttons and confirm their bet.
* Fight Screen – Displays the main arena, fighters, health bars, and the “Encourage!” button.

**UI Elements**
* Fighter Arena – Two animated robots face off with idle oscillation and attack sequences.
* Health Bars – Display each fighter’s remaining HP, updating dynamically after each hit.
* Encourage Button – Allows the player to motivate their fighter, increasing their attack multiplier up to 2×.
* Narrator Bar – A dynamic typewriter-style text display at the bottom of the screen delivering match commentary and results.
* Win/Loss Dialogues – Animated text feedback such as “YOU WON!!!”, “YOU SUCK!!!”, or “how did you draw” following each round.
* Dimmer and Frame – Semi-transparent background overlay and framed panel for visual focus during gameplay.

## Gameplay Flow
1. Enter the Arena — The player interacts with the game entity to launch the game.
2. Place a Bet — The player selects a wager amount before the fight begins.
3. Select Fighter — Choose between Deep Spin and Ghost GPT, each with distinct animations.
4. Fight Start — Robots exchange attacks autonomously in timed intervals.
5. Encourage Phase — The player presses Encourage! to strengthen morale and increase damage multiplier.
6. Round Resolution — Once a fighter’s HP reaches 0, the match outcome (win, lose, draw) is displayed.
7. Reset — After a brief pause, the UI returns to the betting screen for the next round.

## Combat System
The battle logic is governed by the `RobotFightingGame` class.
* Health System: Both fighters begin at 100 HP. Attacks decrease HP by a randomised amount based on current encouragement multiplier.
* Encouragement Multiplier: Boosts attack power (logarithmic scaling, capped at 2×). Gradually decreases over time via `loseCourage()`.
* Attack Timers: Separate scheduled loops for player and opponent attacks handled through LibGDX’s `Timer` tasks.
* Win Conditions:
   * Win — Opponent HP ≤ 0 and player HP > 0
   * Lose — Player HP ≤ 0 and opponent HP > 0
   * Draw — Both HP reach 0 simultaneously
* Animations: Fighters lunge forward to strike and flash red on hit.
* Event-Driven: Game events like `"robotFighting:startFight"`, `"robotFighting:encourage"`, and `"robotFighting:choose"` trigger visual and logical updates.