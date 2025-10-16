# Weapons
Clash of Clankers features a variety of melee and ranged weapons to create an engaging combat experience. Here is a comprehensive list of weapons which feature in the game:

## Dagger Melee Weapon

The dagger is a melee weapon that the player starts the game with:

<p align="center">
  <img width="372" height="363" alt="dagger" src="https://github.com/user-attachments/assets/4640bf99-d2a6-48e9-922b-b7588484c169" />
</p>

Designed by [Freepik](https://www.freepik.com/free-vector/flat-design-pixel-art-element-collection_38680436.htm#fromView=keyword&page=1&position=2&uuid=61f40b58-e19d-4509-9349-ff7f08554bef&query=Pixel+knife)

### Stats:
- **Base Attack**: 2
- **Attack Timer**: 0.8s

## Lightsaber Melee Weapon

The player will be able to upgrade their weapon to the lightsaber during the game. It will look like this:

<p align="center">
  <img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/lightsaber.png" width="400" height = "400"/>
</p>

Find the link to the author [here](https://beaglebits.itch.io/):

### Stats (To be fine tuned later)
- **Base Attack Damage**: 10
- **Attack Timer**: 0.8s
- **Range** : 3m

### Animation
When the player attacks, the following animation will play
<p align="center">
  <img src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/lightsaberAnimation.png" width="300"/>
</p>

## Pistol Ranged Weapon

The baseline ranged weapon the player has access to is the pistol, as seen below:  

<img width="700" height="700" alt="image" src="https://github.com/user-attachments/assets/a998a758-9486-4a58-bbc9-38764c3d4a67" />  

_Credit: sprite by @jjjeidennn_


### Stats:
* **Base attack**: 8
* **Firing rate**: 5 rounds per second


### Bullet
When the user clicks on the screen, a pistolBullet will fly to where they clicked:  

<img width="300" height="300" alt="round" src="https://github.com/user-attachments/assets/81778006-5d72-4c23-929a-330ed47e3ec9" />

_Credit: sprite by @Euan-KearneyUQ_


Upon contact with enemies the bullet deals damage.


SFX references:

jgrzinich (Freesound). (n.d.). laser gun blast. Pixabay. https://pixabay.com/sound-effects/laser-gun-blast-80752/

KlawyKogut (Freesound). (n.d.). Empty Gun Shot. Pixabay. https://pixabay.com/sound-effects/empty-gun-shot-6209/

Shelby_Wideman (Freesound). (n.d.). gun load. Pixabay. https://pixabay.com/sound-effects/gun-load-88938/

## Pistol Rifle Weapon

The baseline ranged weapon the player has access to is the rifle, as seen below:

<img width="500" height="275" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/weapons-branch/source/core/assets/images/rifle.png" />  

_Credit: sprite by @aam-naa_


### Stats:
* **Base attack**: 12
* **Firing rate**: 10 rounds per second

### Bullet:
When the user clicks on the screen, a rifleBullet (same as pistolBullet for now will fly to where they clicked:  

<img width="300" height="300" alt="round" src="https://github.com/user-attachments/assets/81778006-5d72-4c23-929a-330ed47e3ec9" />

_Credit: sprite by @Euan-KearneyUQ_


Upon contact with enemies the bullet deals damage.

SFX references:

jgrzinich (Freesound). (n.d.). laser gun blast. Pixabay. https://pixabay.com/sound-effects/laser-gun-blast-80752/

KlawyKogut (Freesound). (n.d.). Empty Gun Shot. Pixabay. https://pixabay.com/sound-effects/empty-gun-shot-6209/

Shelby_Wideman (Freesound). (n.d.). gun load. Pixabay. https://pixabay.com/sound-effects/gun-load-88938/

## Rocker Launcher Weapon
The rocket launcher is a weapon that launches a homing rocket at the enemy that deals high damage and leaves an explosion in its wake

### Stats
- **Damage**: 80
- **Magazine Capacity**: 1 rocket
- **Reload Time**: 2 seconds

### Assets
### Rocket Launcher
[Source](https://www.vecteezy.com/vector-art/22276361-rocket-launcher-in-pixel-art-style)
<img width="400" height="400" alt="Explosion SpriteSheet" src="https://github.com/user-attachments/assets/766d8aeb-e030-44a4-928f-548263f46bb4" />
### Rocket
This was generated from ChatGPT
<img width="400" height="400" alt="Rocket Asset" src="https://github.com/user-attachments/assets/13d8147d-9f5b-459c-a624-cd64afdf5903" />

### Rocket Explosion Animation

<img width="400" height="400" alt="Explosion SpriteSheet" src="https://github.com/user-attachments/assets/ea815b6d-471b-401c-9965-7741fc15756b" />

![sprite-animation](https://github.com/user-attachments/assets/0e3edf43-c7db-452d-9c51-48e1e47df863)

[Source](https://www.freepik.com/free-vector/video-game-explosion-animation-pixel-art-explosion-animation-frames_13437690.htm#fromView=keyword&page=1&position=0&uuid=a1303aff-33a2-4279-8e6a-c3965b45c6e8&query=Pixel+art+explosion)
### Testing Plan
| File | Testing Done|
|----------|----------|
| `LauncherConfig`| Values for the config were verified to be valid/not null |
| `TouchAttackComponent` | When rockets hit a target, they should explode with the animation. When regular projectiles hit a target, no explosion should happen.
| `ProjectileFactory` | Rockets should spawn from the rocket launcher and not other bullets
| `TextureRenderWithRotation` | Only guns should rotate towards the mouse all the time. Bullets should rotate to the mouse at the very start, and not move after. The rocket bullets should rotate towards the closest enemy that its moving towards

### UML
Below is the UML detailing the classes used in the rocket launcher
<img width="812" height="834" alt="rocket drawio" src="https://github.com/user-attachments/assets/098fed9b-6d7d-400f-a5d8-d6acb521774a" />

### Sequence Diagram
Below is the sequence diagram for obtaining/shooting the rocket launcher.
<img width="1562" height="597" alt="launchersequence" src="https://github.com/user-attachments/assets/f3109d6e-f5c9-409d-ab58-c2b257fba6d0" />
