The main goal of the enemies in this game is to attack and take down the player. Different types of enemies will accomplish this is in different ways (See enemy types below). The player defeats the enemies by attacking and bringing the enemy's health down to zero. The enemies spawn in waves which is explained more on the [Enemy Waves page](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning).

This page documents the art and summary of the enemy types, including GhostGPT, Droid, DeepSpin, Vroomba, drawn by (@Feiy-Shen) inspirations taken from Mario (goomba) and destiny (shank, harpy). 

## Enemy Types
### Deepspin
![Deepspin](https://github.com/user-attachments/assets/2860bfe4-baa0-40a0-a74b-79077f8fdd0b)

* The simplest enemy in the game which flies around the map.
* Can be encountered on the first floor of the game.
* Has 3 different variants, normal which is seen above and the same in red and blue. Each have different stats.
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 100 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) for normal variant and 150 for the red and blue variants upon death.
* Normal variant deals damage of 10 points of health initially which is increased to 20 points when its health is below 20 points. DeepSpin itself has a health of 50 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

### GhostGPT
![GhostGPT](https://github.com/user-attachments/assets/04147b79-484d-4746-a3e2-b1b2385162be)

* A tank enemy that has an increase in attack when it reaches low health.
* Can be encountered on floors 2 and higher in the game.
* It is a grounded enemy type.
* Has 3 different variants, normal which is seen above and the same in red and blue. Each have different stats which can be found in [config](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/assets/configs/NPCs.json).
* Chases slowly when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range or with projectiles when the player is far but in line of sight. 
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 100 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) for normal variant and 150 for the red and blue variants upon death.
* Normal variant deals damage of 10 points of health initially which is increased to 20 points when its health is below 20 points. GhostGPT itself has 100 points of health.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

# Vroomba
![Vroomba](https://github.com/user-attachments/assets/bc12cbe1-7121-42a7-baf5-252e095d68bd)

* A suicide bomber enemy aka, it explodes when it comes close to the player.
* Can be encountered in floors 2 and higher in the game.
* It is a grounded enemy type.
* Has 3 different variants, normal which is seen above and the same in red and blue. Each have different stats which can be found in [config](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/assets/configs/NPCs.json).
* Chases slowly when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Has an explosion radius of 1.6f and a trigger radius of 1.2f and has a delay of 1.5f seconds before exploding.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 100 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) for normal variant and 150 for the red and blue variants upon death.
* Normal variant deals damage of 10 points of health when it explodes which is increased to 40 points when its health is below 20 points. Vroomba itself has 75 points of health.

# GrokDroid
![GrokDroid](https://github.com/user-attachments/assets/23cf6e83-7a05-4275-830e-dc9e40ac6f0c)

* A flying enemy which has the same health stats as GhostGPT.
* Can be encountered in floors 2 and higher in the game.
* Has 3 different variants, normal which is seen above and the same in red and blue. Each have different stats which can be found in [config](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/assets/configs/NPCs.json).
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range or with projectiles when the player is far but in line of sight. 
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 100 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) for normal variant and 150 for the red and blue variants upon death.
* Normal variant deals damage of 10 points of health initially which is increased to 20 points when its health is below 20 points. GrokDroid itself has a health of 100 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

# Turret 
![Turret](https://github.com/user-attachments/assets/ab2e0a30-cea9-4fcf-b294-7cec033c580f)

* A stationary enemy that can attack with projectiles in a straight line 
* Can be encountered from floor 1 onwards in the game.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals a damage of 5 points of health and itself has a health of 250 points.

# Variants

![colourGif](https://github.com/user-attachments/assets/52b6a084-8a37-455f-88c9-6cb31fc58194)

* Some of the enemies have colored variants
* Red enemies have double damage
* Blue enemies have double health 
* They both give increased rewards to the player

All the enemies stats given are their base stats and these have a scaling factor applied which is detailed [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles).

### Notes
Inspiration
https://www.mariowiki.com/Goomba
https://www.destinypedia.com/Harpy 
https://www.destinypedia.com/Shank