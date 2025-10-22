# KeyBindings Control Tutorial Feature

## Overview

This feature adds a **Control Tutorial** overlay to both the Settings and Pause menu screens. Players can view all control mappings and keyboard shortcuts in a clear, accessible format. The tutorial is accessible via a "Control" button in both menus, and displays a list of actions and their corresponding keys.

---

## How It Works

- **Settings Menu:**  
  - The "Control" button opens the control tutorial overlay (`ControlDisplay`).
  - The overlay lists all keybindings and actions, with a "Back" button to return to the settings menu.

- **Pause Menu:**  
  - The "Control" button opens the same control tutorial overlay.
  - The overlay can be closed to return to the pause menu.

- **Control Tutorial Display:**  
  - Shows a table of actions (e.g., Move Left, Jump, Inventory) and their keys (e.g., A, Space, I).
  - All keys are shown as disabled buttons for clarity.

---

## Key Classes

- `SettingsMenuDisplay`: Main settings menu UI, includes a "Control" button to show the control tutorial.
- `PauseMenuDisplay`: Pause menu UI, includes a "Control" button to show the control tutorial.
- `ControlDisplay`: Overlay UI that displays the control tutorial and a "Back" button.

---

## Example Keybindings Table

| Key      | Action         |
|----------|---------------|
| A        | Move Left      |
| D        | Move Right     |
| S        | Crouch         |
| Space    | Jump           |
| Spacex2  | Double Jump    |
| I        | Inventory      |
| E        | Pick Item      |
| R        | Drop Item      |
| Tab      | Open Mini-map  |
| LMB      | Fire Weapon    |
| Q        | Reload         |

---

## Usage

- From the **Settings menu**, click "Control" to view the control tutorial.
- From the **Pause menu**, click "Control" to view the control tutorial.
- Click "Back" to return to the previous menu.

---

## Testing

- Open Settings or Pause menu and click "Control".
- Verify all keybindings are displayed correctly.
- Click "Back" and confirm you return to the previous menu.

---

## UML Diagram
<img width="492" height="409" alt="image" src="https://github.com/user-attachments/assets/c0e1144d-788c-4481-976c-336507ab065d" />

---

## Sequence Diagram
<img width="743" height="559" alt="image" src="https://github.com/user-attachments/assets/94738214-cf4c-4606-9324-3ffc1ae950e5" />

