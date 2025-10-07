# Overview

A simple Whack-A-Mole mini-game inside the CasinoGameArea, accessing the game by interacting with a Mole entity. Players begin by placing a bet, integrated via `BettingComponent` / `BettingLogic`. Then opening a UI panel with a 3×3 grid of “holes,” a Start/Stop toggle, Close button, and a live score. The gameplay loop periodically raises a random “mole” for a short window; clicking a visible mole scores a point. Players win at 20 points and lose after 2 misses (a miss occurs when a mole despawns unclicked). The UI shows an end dialog on win/lose and resets to allow replay.

## Screenshots & Art

**Mole sprite**  
<img width="253" height="200" alt="mole" src="https://github.com/user-attachments/assets/cbe970f5-842e-439d-a334-9b2a59712b57" />

**In-game UI (modal)**  
<img width="452" height="332" alt="ui" src="https://github.com/user-attachments/assets/34b0c199-c090-4565-a9f2-1f64251d6d19" />

## Reference
Mole png: https://www.vhv.rs/viewpic/hwwohxJ_transparent-whack-a-mole-clipart-diglett-png-png/


## What’s Included

- **Logic:** `WhackAMoleGame` – rounds, hits/misses, win/lose  
- **UI:** `WhackAMoleDisplay` – modal with grid, score, Start/Stop, hit effects  
- **Station:** Interactable world entity created via `InteractableStationFactory`  
- **Betting Gate:** Game requires a bet (`"betPlaced"` event) before starting  

## How to Play

1. **Interact** with the station to open the UI.  
2. **Place a bet** via the Betting panel (separate interactable).  
3. **Press Start:**
   - Reach **20 points** to win  
   - **2 misses** ends the round with a loss  
4. **Close or Stop** to exit/reset  


## How has it been Tested?
[**CasinoTesting**](https://github.com/UQcsse3200/2025-studio-1/wiki/Casino-Testing)


