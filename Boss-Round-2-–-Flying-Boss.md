##Overview

The Flying Boss is introduced in Boss Round 2 as a special enemy designed to provide a challenging mid-to-late game encounter.

Unlike ground bosses, it can move on the top of the the map, and add some crash.

It attacks players with two unique abilities:

Fireball: A ranged normal attack.

Blackhole: A attack which may can't let the player move  .

Charge: A attack that lock player's positon and speeded up to charge the player.
//////////////
## Summary
This page contains the features, game entities and what the game will generally be.
## Easter Egg
- An easter egg is "a hidden message, image, feature, or interaction within the game that is not part of the game's main content or intended to be discovered during normal gameplay"
- In this game, the player will be able to find access cards through gameplay. Using these cards, they can find rooms that when unlocked, hold items needed to escape the facility. These rooms can also hold treasure.
- After collecting these items, the player can enter a final boss arena. If they beat the boss (can we name it "The Clanker"?), they can escape.

## Game Entities

### Player
- Player is a human.
- [Insert Graphic]

### AI
- Based off different LLMs
- e.g chatGPT, Gemini, etc
### Bosses
- [Insert AI] will be the boss for round [x]

### Currency
- Processors.

### Weapons
- Something futuristic (TBA)

### Storyline Items (Keycards)
- There will be a variety of keycards (different colours) that will give the player access to special rooms around the map
- These rooms will contain some item needed to shut the AI down and escape

## Features

### User Interface / HUD
#### Main Menu
- Start Game
- Quit
- Load Profile

#### In Game
- Health
- Ammo
- Currency
- Hotbar
- Items Collected
- Upgrades

### Difficulties
#### Easy
- The player can respawn 3 times to the last boss round
- AI has less health and deals less damage
- AI is slower
#### Normal
- Player cannot respawn
- AI has normal health and deals normal damage
- AI is normal speed

### Player View
The player's view will be from side on, like the following:
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/platformer.webp" alt="Player View Example" width="400">
</p>

### Map
The map will consist of a large area with smaller, inter-connected rooms within. 
Note, when the player moves between rooms, the game will not "reload", as this may cause glitches with the AI respawning. Instead, the whole map will be loaded in so moving between rooms is seamless. Thus, the map must be smaller than the image below to compensate for subpar hardware.
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/minimap.webp" alt="Minimap Example" width="400">
</p>

### Rounds
- A certain amount of AI will spawn each round
- After defeating all AI that round, a rest period will commence, and then a new round
- Each round, the AI will get more difficult and more will spawn
- There will be a cap on the amount of AI present at once, as to avoid swarming and system lag

#### Event Rounds (Extension?)
- On random rounds, an event round will occur
- In an event round, the player must do some task, otherwise they die
- Examples include defending a point, solving some puzzle, flicking some switch, etc.
- The chance of an event round should increase as the rounds go on, and once the event has happened, reset to a low chance.
- NOTE - the whole map will probably have to be unlocked first

## Extension Features

### Leaderboard
- Longest round leaderboard
- Quickest easter egg run
- Easy and Normal mode players will be ranked seperately
### Weapon Skins
- TBA
### Playable Characters
- TBA


