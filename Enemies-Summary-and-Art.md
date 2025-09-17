The main goal of the enemies in this game is to attack and take down the player. Different types of enemies will accomplish this is in different ways (See enemy types below). The player defeats the enemies by attacking and bringing the enemy's health down to zero. The enemies spawn in waves which is explained more on the [Enemy Waves page](https://github.com/UQcsse3200/2025-studio-1/wiki/Enemy-Waves-and-Spawning).

This page documents the art and summary of the enemy types, including GhostGPT, Droid, DeepSpin, Vroomba, drawn by (@Feiy-Shen) inspirations taken from Mario (goomba) and destiny (shank, harpy). 

## Enemy Types
### Deepspin
<img width="1000" height="1000" alt="DeepspinDamage" src="https://github.com/user-attachments/assets/f4c10bf7-4e71-4fbb-94bd-3db454dc8056" />


* The simplest enemy in the game which flies around the map.
* Can be encountered on the first floor of the game.
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 20 points of health initially which is increased to 30 points when its health is below 20 points. DeepSpin itself has a health of 50 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

### GhostGPT
<img width="1000" height="1000" alt="BigGhostGPT" src="https://github.com/user-attachments/assets/ddd1eb3e-239c-44f5-9a46-a790d62da72a" />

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
<img width="1000" height="1000" alt="VroombaUpdated" src="https://github.com/user-attachments/assets/b596129d-e1e5-4fec-a93d-1153f846cd3e" />


* A suicide bomber enemy aka, it explodes when it comes close to the player.
* Can be encountered in floors 2 and higher in the game.
* It is a grounded enemy type.
* Chases slowly when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Has an explosion radius of 1.6f and a trigger radius of 1.2f and has a delay of 1.5f seconds before exploding.
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 20 points of health when it explodes which is increased to 40 points when its health is below 20 points. Vroomba itself has 50 points of health.

# GrokDroid
<img width="1000" height="1000" alt="IrobotV1" src="https://github.com/user-attachments/assets/92c2bb0d-7abe-41b4-aa22-ee1600c981cc" />

* A flying enemy which has the same health stats as GhostGPT.
* Can be encountered in floors 6 and higher in the game.
* Stays idle when the player is not in sight and increases speed and moves towards the player once the player is in their line of sight.
* Attacks the player if in close range or with projectiles when the player is far but in line of sight. 
* Causes an explosion animation on death which is shown [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Death-Animation) with usage details on this [page](https://github.com/UQcsse3200/2025-studio-1/wiki/Particle-Spawner-Component).
* Rewards the player with 15 processors ([in-game currency](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline#currency)) upon death.
* Deals damage of 10 points of health initially which is increased to 20 points when its health is below 20 points. GrokDroid itself has a health of 100 points.
* Also pushes the player back upon contact (knockback effect) by 1.5f.

# Turret 
<img width="1000" height="1000" alt="BigTurret" src="https://github.com/user-attachments/assets/91789fae-2a63-453e-aa49-70ad660f51ce" />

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