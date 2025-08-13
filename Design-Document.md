## Summary
The goal is to make an endless game based on the theme "Superintelligence 2077". The player will spawn into a map with multiple rooms seperated by doors. Enemies (based off of AI Chat models) will spawn and attack the player. By killing these enemies, the player will earn points to buy doors, new weapons, stat boosts or upgrades. When all AI has been deleted in that round, a waiting period will happen between rounds where the player can upgrade/rest. Then the next round begins, with more/harder AI to defeat. 

The player can try to survive for the highest rounds. They can also collect access cards to collect parts needed to escape and complete the story. The player can either aim for the quickest run, or the highest rounds.

## Influences
The current design takes largely inspiration from the Call of Duty Zombies games and particularly in regards to the core gameplay loop of fending off waves of enemies whilst racing against the clock.
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/Zombies.jpg" alt="Call of Duty Black Ops 3 Zombies Gameplay" width="1000"/>
</p>
However, the design turns the generic 3D FPS zombie defense genre into a 2D side-view platformer, taking other inspiration from games such as Hollow Knight, Rain World, Mario and the likes. Whilst maintaining the stressful, high intensity gameplay found in COD Zombies.
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/hollowknight.jpg" alt="Hollow Knight Gameplay" width="500"/>

<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/rainworld.jpg" alt="Rain World Gameplay" width="500"/>

<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/mario.jpg" alt="Super Mario World Gameplay" width="500"/>
</p>
This is especially in regards to certain decisions made about the room logic (which is key for traversing the game’s world). A core example of this is to preserve enemies when entering different rooms so as to maintain the desired stressful nature of the game and minimise the room for bugs, glitches and opportunities to bypass vital game mechanics

## Story
In the not so far future, robotic companions have become a fully realised reality. Ranging from simple janitors to full blown military application - their use is seen on a global scale. A manufacturing plant heavily funded by the government has been conducting research to further the endless possibilities of the artificial intelligence within these machines; however, this suddenly halts due to rogue behaviours within their newest model. With the facility now in lockdown and eager beneficiaries breathing down their neck, a lone operative has infiltrated the plant and must now navigate its chaotic twists and turns to shut down the artificial menace.

## Features and Game Entities
[Feature Page](https://github.com/UQcsse3200/2025-studio-1/wiki/Features-Outline)

## Emotional Goals

### General Goals
- During the game, the player should feel slightly pressured as the AI is constantly chasing them and more AI is spawning from other directions. 
- Since the AI is the enemy, the player will feel some type of disliking to AI. This can possibly help them not use AI for their assignments.

### Specific Goals
- During boss fights, the player should be under more stress. Things like more intense music, screen shakes and more danger can accomplish this. 
- When the boss fight ends, they will feel very relieved that they completed this difficult task. They will also be happy when they get a nice reward (more points, item). 
- During event rounds, players should be under some pressure to complete the objective (there will probably be some time limit for these events). However, when they complete these events, they will be compensated (in terms of points, or even easter egg items) which will make them happy they went through it. 
- During breaks between rounds, they will feel relieved and will have time to recover from mental fatigue and prepare for the next round.

## Art Style
2D pixel art is the chosen art style for this game, as its easier to make and is suitable for 2D platformers. Games like "Terraria", "Stardew Valley" and "Undertale" are big inspirations for this choice.
<p align="center">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/stardew.webp" alt="Stardew Valley Pixel Art Style" width="500"/>

<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/terrari.jpeg" alt="Terraria Pixel Art Style" width="500"/>

<img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/undertale.jpeg" alt="Undertale Pixel Art Style" width="500"/>
</p>

## Code Style
All functions should be attached with docstrings and put into the JavaDoc. Complex code should be modularised when possible, or have concise explanations attached. Seperate features should be kept to seperate classes when possible, and all classes should be located in their appropriate directories.

