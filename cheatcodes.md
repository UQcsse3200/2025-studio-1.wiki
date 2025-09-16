# Cheatcodes
## Overview
The Cheat Code System lets testers/tutors/devs quickly reach specific game states for demos and debugging. Players press F1 to open the terminal, type a command (e.g., damageMultiplier on), then press Enter to apply.
Cheats integrate with existing gameplay via small, focused components and events, keeping production code clean and testable.

##Goal 
- Speed up testing (skip grindy steps).
- Validate combat & UI quickly.
- Provide consistent, scriptable hooks for demos.

## Controls
- **F1** → Toggle terminal open/close
- **Typing** → Enter cheat code text into terminal buffer
- **Backspace** → Delete the last typed character
- **Enter/Return** → Submit typed buffer
  - If the buffer matches a cheat code, execute its effect
  - Clear the buffer after submission
  - Optionally auto-close the terminal when a cheat is accepted

## Features
- **Cheat Code Activation**: 
    
    -Example: 
        
        1.damageMultiplier on → Boost player attack damage ×10

        2.disableDamage on → Player takes no damage

        3.disableDamage off → Restore normal behaviour
- **Command Encapsulation**: Each cheat is implemented as a Command in com.csse3200.game.ui.terminal.commands.
- **Event-Driven Architecture**: The terminal raises events (e.g. "processMessage"), and components like WeaponsStatsComponent or CombatStatsComponent react.
- **Inventory Integration**: Cheats can add/remove items or modify hotbar state through `InventoryComponent`.
- **UI Feedback**: Successful or invalid cheats trigger `"cheatUsed"` or `"cheatInvalid"` events, which update the terminal UI (`TerminalDisplay`).

## Example
<img width="600" height="500" alt="Screenshot 2025-09-16 at 5 12 26 PM" src="https://github.com/user-attachments/assets/4b977538-a39e-4a5c-ab53-1e77e1a01749" />
<img width="600" height="500" alt="Screenshot 2025-09-16 at 5 12 45 PM" src="https://github.com/user-attachments/assets/ba0fa0a7-7c97-499c-8b77-ac184eda0e1b" />
<img width="600" height="500" alt="Screenshot 2025-09-16 at 5 21 05 PM" src="https://github.com/user-attachments/assets/e69003d5-2f24-4f06-864c-6e51b39f5b8c" />


## UML
<img width="1100" height="600" alt="CheatCodes" src="https://github.com/user-attachments/assets/ce2345f2-54f9-4b04-88a5-26588bce0fe0" />


## Implementation
### Example Cheat

## Testing
### Unit Tests: Verify cheats toggle the correct boolean flags in components (damageBoostEnabled, disableDamage).
### Integration Tests: 
    1.Spawn player + enemy, enable cheat, confirm expected damage/health outcomes.

    2.Validate terminal input parsing (damageMultiplier on, disableDamage off).

## Known Limitations & Follow-ups
- Cheats are **one-way** (e.g., `godmode` cannot be disabled once enabled).
- No built-in cooldown or rate limiting → players can spam cheats.
- Cheat effects reset when the game restarts (no persistence).
- Currently only accessible through the terminal — direct key-combo cheats could be added later.


## Usage
1. Press F1 to open the terminal.

2. Type a cheat code (e.g. damageMultiplier on).

3. Press Enter to apply.

4. Observe changes in combat or UI feedback.