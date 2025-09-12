# Cheatcodes
## Overview

The **Terminal** provides a developer/debug console that players can open with **F1**.
It integrates seamlessly with the existing **event-driven architecture** used in the Item Pickup & Inventory system.

- **Toggle:** Player presses **F1** → terminal opens/closes.
- **Input:** While open, keystrokes append to the terminal buffer.
- **Submit:** Pressing **Enter** submits the buffer.
- **Cheats:** If the string matches a registered **cheat code**, the corresponding effect is executed (e.g., god mode, heal, spawn items).
- **Feedback:** Events notify the UI and systems about success/failure.

This feature applies **Template Method**, **Strategy**, **Command**, and **Observer** patterns for clean, extensible design.