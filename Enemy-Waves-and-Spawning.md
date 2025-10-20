## Overview
This wiki page describes how the enemies spawn in the game.

## Class Diagram
![EnemyWaves](https://github.com/user-attachments/assets/2a3b0588-37a0-4b4c-a6e9-72f2194866f9)

## Waves
The enemies now spawn in every room (except the Casino, boss rooms and the secret room) as the player progresses through the game in waves. The positions of the spawn and the enemy types are pre-determined so as to maintain balance and stability in the game. The enemies also spawn when the `waves` command is entered in the game terminal which can be accessed by pressing `F1` when in a floor after clicking start in the main menu of the game. The player will be unable to leave the room until they clear all the enemies. This is a designed feature of the game so that the player does not just speed-run through the rooms (though it is difficult to do so). Once the player clears the room, the room remains cleared and the player can come back to the room and have no enemies spawn in the room. This is useful since the player might want to save the game and stop playing but not be bombarded with enemies when they load up their game again. 

Once the `waves` command has been entered or the player progresses to the next room, enemies will spawn on the map. The number and type of enemies are decided based on the floor the player is in which is described in more detail [below](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles). The difficulty of the enemies also scales with the floor that the player is in so as to keep the game challenging as the player progresses through the game (more about this, [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles)). The enemies will always spawn at the same location on the map so as to reduce variability in the early game. Also, floors 4 and higher will have two waves of enemies spawning with a delay of 5 seconds after the player has defeated all the enemies in the first wave.

To improve the player's situational awareness during enemy waves, a wave info display has been added to the game UI. This display shows the following information:
- Number of enemies left vs original number of enemies 
- Current wave number (waves spawned)
- Maximum waves
- Delay between waves in seconds (e.g., Next wave in: 4s)

The wave info display can be seen at the top-left corner of the screen once the first wave is spawned. It disappears after all sets of waves of the `waves` command are cleared.


<img height="500" alt="Screenshot 2025-10-02 13-51-50" src="https://github.com/user-attachments/assets/15af5f6a-50aa-4a50-add8-0e31d8374d3d" />


Additionally, there is an alert that will show up on the screen, warning the player that the enemies are going to be spawning in. This is so that the player is not caught by surprise and has a bearing on what's going on in the game.

(Insert Image) 

## Wave Composition and Cycles
### Floor 1
There will be 4 [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at the top of room with [turret](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#turret) spawning on the floor of the current room. All of these enemies will have their base stats as described in the [config](../blob/main/source/core/assets/configs/NPCs.json) file. 

### Floor 2
There will be 1 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemy spawning at the top right platform and two [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemies spawning at the bottom platform and the left platform. All of these enemies will have a scaling factor of 1.4f applied to their base stats.

### Floor 3
There will be 2 [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at the top of the room and two [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemies spawning on the floor of the room. All of these enemies will have a scaling factor of 2.25f applied to their base stats.

### Floor 4
There will be 2 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemies, one spawning on the top right platform and another on the floor and two [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at the top of the room. All of these enemies will have a scaling factor of 3.3f applied to their base stats.

### Floor 5
There will be 1 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemy spawning on the top left platform, 1 [Vroomba](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#vroomba) enemy spawning on the middle platform and two [Deepspin](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#deepspin) enemies spawning at the top of the room. All of these enemies will have a scaling factor of 4.55f applied to their base stats. 

### Floor 6
There will be 2 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemies spawning on the floor at the right side of the room and 2 [GrokDroid](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#grokdroid) enemies spawning at the top of the room. All of these enemies will have a scaling factor of 6.75f applied to their base stats. For the second wave, the enemies will spawn at the same spots but with a scaling factor of 7.5f applied to their base stats.

### Floor 7 and above
There will be 3 [GhostGPT](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#ghostgpt) enemies, two of which will spawn on the floor, one on the right side of the room and another on the left, the last one spawning near the door at the top right platform and 2 [GrokDroid](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemies-Summary-and-Art#grokdroid) enemies spawning at the top of the room. All of these enemies will have a scaling factor of (1 + (0.4f * floor number - 1)) * (1 + 0.25f * total waves so far)f applied to their base stats. The second wave will have enemies spawning in the same locations but with a different scaling factor which is given by the formula stated before.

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

