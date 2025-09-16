## Overview
This wiki page describes how the enemies spawn in the game.

## Class Diagram
![EnemyWaves](https://github.com/user-attachments/assets/2a3b0588-37a0-4b4c-a6e9-72f2194866f9)

## Waves
As of the writing of this page, enemies no longer spawn on the map when the game starts or when the player goes to a different floor. This is done so as to de-clutter the map and also for easier demonstration of features. The enemies spawn when the `waves` command is entered in the game terminal which can be accessed by pressing `F1` when in a floor after clicking start in the main menu of the game. 

Once the `waves` command has been entered, enemies will now spawn on the map. The number and type of enemies are decided based on the floor the player is in which is described in more detail [below](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles). The difficulty of the enemies also scales with the floor that the player is in so as to keep the game challenging as the player progresses through the game (more about this, [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles)). The enemies will always spawn at the same location on the map so as to reduce variability in the early game. Also, floors 4 and higher will have two waves of enemies spawning with a delay of 5 seconds after the player has defeated all the enemies in the first wave.

## Wave Composition and Cycles
### Floor 1
There will be 4 [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at the top of room with [turret](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#turret) spawning on the floor of the current room. All of these enemies will have their base stats as described in the [config](../blob/main/source/core/assets/configs/NPCs.json) file. 

### Floor 2
There will be 2 [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at _ and two [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemies spawning at _. All of these enemies will have a scaling factor of 1.4f applied to their base stats. 

### Floor 3
There will be 1 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemy spawning at _ and two [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemies spawning at _. All of these enemies will have a scaling factor of 2.25f applied to their base stats.

### Floor 4
There will be 2 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemy spawning at _ and two [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at _. All of these enemies will have a scaling factor of 3.3f applied to their base stats.

### Floor 5
There will be 1 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemy spawning at _, 1 [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemy spawning at _ and two [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at _. All of these enemies will have a scaling factor of 4.55f applied to their base stats. 

### More floor to be designed soon.

## Spawning
The spawning logic for the above waves are contained within the [GameArea](../blob/main/source/core/src/main/com/csse3200/game/areas/GameArea.java) class as the following methods:

| Method Name | Explanation |
|--------|-------------|
|`startWaves`| Starts the waves in the current floor by calling the `startWave()` function in [EnemyWaves](../blob/main/source/core/src/main/com/csse3200/game/components/enemy/EnemyWaves.java)|
|`spawnEnemies`| Spawns an enemy with the scaleFactor applied in the current floor by calling on the respective enemy type spawner methods|
|`spawnGhostGPT`| Spawns a GhostGPT enemy in the current floor |
|`spawnVroomba`| Spawns a Vroomba enemy in the current floor |
|`spawnDeepspin`| Spawns a Deepspin enemy in the current floor |
|`spawnGrokDroid`| Spawns a GrokDroid enemy in the current floor |
|`spawnTurret`| Spawns a turret in the current floor |
|`getEnemySpawnPosition`| Gives the position where each enemy type should spawn in the current floor |

