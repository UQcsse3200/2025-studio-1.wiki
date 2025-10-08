# Casino Room Overview

## Purpose
A self-contained room that loads casino assets, builds walls/doors/floor, spawns the Player, in-room minigames and handles navigation back to the Spawn/Forest area.

## Core Components

### CasinoGameArea
* Sets up terrain with a subtle overlay (TerrainType.CASINO).
* Loads/unloads casino textures & sounds.

### Spawns:
* Borders & door (left wall, right door gap, right top wall segment).
* (Floor (via GenericLayout helpers).
* Player at (25, 10).
* Minigames through entity interactions e.g. (WhackAMole, BlackJack, etc)

## Events & Game Flow

### High-level Lifecycle
1. Enter Casino → create()
2. Assets Load → textures/sounds ready
3. Geometry → walls, door trigger, floor, overlay
4. Player Spawn
5. Stations Spawn → Blackjack & Whack-A-Mole
6. Interact With Door → loadSpawnFromCasino()
7. Unload Assets → unloadAssets()
8. Transition → clearAndLoad(() -> new ForestGameArea(...))

## Common Events (emitted/consumed)

### Area/World
* Interact on the door → loads Spawn

### Minigames
* Interact on station → opens respective UI
* win / lose / tie → handled by minigame UIs and BettingComponent

### UI/Time
* UIs pause time on `show()` and resume on `hide()`

## Casino Room Background
<img width="452" height="395" alt="Picture 1" src="https://github.com/user-attachments/assets/0caf8700-08cd-4198-9627-0fe124e490ad" />

Source: ChatGPT

## Testing
See **[Casino Testing](https://github.com/UQcsse3200/2025-studio-1/wiki/Casino-Testing)**

