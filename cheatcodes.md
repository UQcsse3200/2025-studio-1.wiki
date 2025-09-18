# Cheatcodes
## Overview
The Cheat Code System lets testers/tutors/devs quickly reach specific game states for demos and debugging. Players press F1 to open the terminal, type a command (e.g., damageMultiplier on), then press Enter to apply.
Cheats integrate with existing gameplay via small, focused components and events, keeping production code clean and testable.

**Goal**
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
<img width="691" height="1123" alt="Screenshot 2025-09-16 at 6 24 32 PM" src="https://github.com/user-attachments/assets/33bddaee-64d0-4a13-9aaa-4b9fb117cdf6" />


## UML
<img width="1100" height="600" alt="CheatCodes" src="https://github.com/user-attachments/assets/ce2345f2-54f9-4b04-88a5-26588bce0fe0" />


## Implementation
### 1. Registration(In Terminal)

    //com.csse3200.game.ui.terminal.Terminal
    addCommand("disableDamage", new DisableDamageCommand());
    addCommand("damageMultiplier", new DamageMultiplierCommand());
    addCommand("pickupAll", new PickupAllCommand());


### 2. Disable Damage

File: ui/terminal/commands/DisableDamageCommand.java

Behavior: disableDamage on|off → sets a boolean flag to detect the cheat code is on

**Usage**

    disableDamage on   // player becomes invulnerable
    disableDamage off  // back to normal

This implementation depends on the current Health System changes.

### 3. Damage Multiplier

File: ui/terminal/commands/DamageMultiplierCommand.java

Behavior: Sets damageBoostEnabled = true.

    public int getBaseAttack() {
        if (damageBoostEnabled) {
            return baseAttack * 10;
        }
        return baseAttack;
    }

By default it’s ×10, but can be extended to configurable multipliers.

Typical Integration
	•In WeaponsStatsComponent#getBaseAttack(), apply the multiplier when enabled

**Usage**
 
    damageMultiplier on       // enable default boost (baseAttack × 10)
    damageMultiplier off      // disable boost

### 4. Pickup All Item

File: ui/terminal/commands/PickupAllCommand.java

Behavior: Finds the local player and triggers player.getEvents().trigger("pickupAll").
ItemPickUpComponent listens to "pickupAll" and collects all pick-up-able items in the current level (inventory capacity rules still apply).

    private void onPickupAll() {
        if (inventory == null) {
            logger.warn("pickupAll: inventory not found on player");
            return;
        }
        //pickup all entities at once
        var entities = ServiceLocator.getEntityService().getEntities();
        int picked = 0;

        for (Entity candidate : entities) {
            if (candidate == entity) continue;
            //only pickup ItemComponet
            if (candidate.getComponent(ItemComponent.class) == null) continue;

            // If the bag is full, then return false
            boolean added = inventory.addItem(candidate);
            if (added) {
                candidate.dispose();
                picked++;
            } else {
                logger.info("pickupAll: inventory full after picking {} item(s)", picked);
                break;
            }
        }

        logger.info("pickupAll: finished, picked {} item(s)", picked);
    }

**Usage**

    pickupAll

## Testing
### 1. Unit Tests: 
**Parsing & Dispatch**

	•Terminal.processMessage() correctly routes damageMultiplier on/off, disableDamage on/off, pickupAll.

### 2. Integration Tests: 
    **Damage Multiplier**
	•Spawn player + dummy enemy. Record base damage, enable damageMultiplier, confirm damage scales (e.g., ×10).
	•Disable and confirm return to base.
    
    **Disable Damage**
	•	Enemy hits player. With disableDamage on, player HP unchanged; with off, HP decreases.

    **Pickup All**
	•Spawn N items. Call pickupAll. Assert:
	•Inventory contains min(N, capacity) new entries.
	•Corresponding world entities are disposed/removed.
	•No dupes/overflow/exceptions.

## Known Limitations & Follow-ups
- Cheats reset on game restart (no persistence).
- No built-in cooldown or rate limiting → players can spam cheats.
- Currently only accessible through the terminal — direct key-combo cheats could be added later.
