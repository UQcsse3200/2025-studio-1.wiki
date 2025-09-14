# Cheatcodes
## Overview


The **Cheat Code System** extends the in-game terminal to support special developer/debug commands. When the terminal is opened with **F1**, the player can type predefined code strings and confirm with **Enter**. If the code matches an entry in the `CheatRegistry`, the associated effect is executed on the player or game world.

This feature reuses the terminal input infrastructure and leverages **design patterns** (Template Method, Strategy, Command, Observer) for clean integration with other systems like **Inventory** and **UI**. This page outlines how the cheat code functionality works, how it fits into the architecture, and how to extend it.

## Controls
- **F1** → Toggle terminal open/close
- **Typing** → Enter cheat code text into terminal buffer
- **Backspace** → Delete the last typed character
- **Enter/Return** → Submit typed buffer
  - If the buffer matches a cheat code, execute its effect
  - Clear the buffer after submission
  - Optionally auto-close the terminal when a cheat is accepted

## Features
- **Cheat Code Activation**: Enter codes such as `godmode`, `heal`, or `giveall`.
- **Command Encapsulation**: Each cheat is implemented as a `CheatAction` strategy.
- **Event-Driven**: The terminal raises `"enter cheat"`, and `CheatCodeComponent` listens and reacts.
- **Inventory Integration**: Cheats can add/remove items or modify hotbar state through `InventoryComponent`.
- **UI Feedback**: Successful or invalid cheats trigger `"cheatUsed"` or `"cheatInvalid"` events, which update the terminal UI (`TerminalDisplay`).

## UML
<img width="5696" height="4976" alt="CheatCodes" src="https://github.com/user-attachments/assets/ce2345f2-54f9-4b04-88a5-26588bce0fe0" />


## Implementation
### Example Cheat

## Testing
### Unit Tests
### Integration Tests

## Known Limitations & Follow-ups
- Cheats are **one-way** (e.g., `godmode` cannot be disabled once enabled).
- No built-in cooldown or rate limiting → players can spam cheats.
- Cheat effects reset when the game restarts (no persistence).
- Currently only accessible through the terminal — direct key-combo cheats could be added later.


## Usage