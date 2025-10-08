The main goal of the enemies in this game is to attack and take down the player. Different types of enemies will accomplish this is in different ways (See enemy types below). The player defeats the enemies by attacking and bringing the enemy's health down to zero. The enemies spawn in waves which is explained more on the [Enemy Waves page](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning).

This page documents the art and summary of the enemy types, including GhostGPT, Droid, DeepSpin, Vroomba, drawn by (@Feiy-Shen) inspirations taken from Mario (goomba) and destiny (shank, harpy). 

## Enemy Types
### Deepspin
![Deepspin](https://github.com/user-attachments/assets/5e81a528-c6f4-4d1c-947f-eec99d9b31fd)


* The simplest enemy in the game which flies around the map.
* Can be encountered on the first floor of the game.
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 20 points of health initially which is increased to 30 points when its health is below 20 points. DeepSpin itself has a health of 50 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

### GhostGPT
![GhostGPT](https://github.com/user-attachments/assets/7a5a50f5-8161-431e-acf8-08e1bca24a99)

* A tank enemy that has an increase in attack when it reaches low health.
* Can be encountered on floors 3 and higher in the game.
* It is a grounded enemy type.
* Chases slowly when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range or with projectiles when the player is far but in line of sight. 
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 20 points of health initially which is increased to 30 points when its health is below 20 points. GhostGPT itself has 100 points of health.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

# Vroomba
![Vroomba](https://github.com/user-attachments/assets/5b3f16a4-0844-4771-b633-ddd81ffa247f)

* A suicide bomber enemy aka, it explodes when it comes close to the player.
* Can be encountered in floors 2 and higher in the game.
* It is a grounded enemy type.
* Chases slowly when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Has an explosion radius of 1.6f and a trigger radius of 1.2f and has a delay of 1.5f seconds before exploding.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 20 points of health when it explodes which is increased to 40 points when its health is below 20 points. Vroomba itself has 50 points of health.

# GrokDroid
![GrokDroid](https://github.com/user-attachments/assets/e5a65628-e9af-41c5-8833-c861378825fb)

* A flying enemy which has the same health stats as GhostGPT.
* Can be encountered in floors 6 and higher in the game.
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range or with projectiles when the player is far but in line of sight. 
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 10 points of health initially which is increased to 20 points when its health is below 20 points. GrokDroid itself has a health of 100 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

# Turret 
![Turret](https://github.com/user-attachments/assets/a16f3e83-64e4-44f1-bd33-87c2ee35240e)

* A stationary enemy that can attack with projectiles in a straight line 
* Can be encountered from floor 1 onwards in the game.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals a damage of 5 points of health and itself has a health of 150 points.

All the enemies stats given are their base stats and these have a scaling factor applied which is detailed [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning#wave-composition-and-cycles).

### Notes
Inspiration
https://www.mariowiki.com/Goomba
https://www.destinypedia.com/Harpy 
https://www.destinypedia.com/Shank