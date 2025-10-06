# Rocker Launcher Weapon
The rocket launcher is a weapon that launches a homing rocket at the enemy that deals high damage and leaves an explosion in its wake

## Stats
- **Damage**: 80
- **Magazine Capacity**: 1 rocket
- **Reload Time**: 2 seconds

## Assets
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
## Testing Plan
| File | Testing Done|
|----------|----------|
| `LauncherConfig`| Values for the config were verified to be valid/not null |
| `TouchAttackComponent` | When rockets hit a target, they should explode with the animation. When regular projectiles hit a target, no explosion should happen.
| `ProjectileFactory` | Rockets should spawn from the rocket launcher and not other bullets
| `TextureRenderWithRotation` | Only guns should rotate towards the mouse all the time. Bullets should rotate to the mouse at the very start, and not move after. The rocket bullets should rotate towards the closest enemy that its moving towards

## UML
Below is the UML detailing the classes used in the rocket launcher
<img width="812" height="834" alt="rocket drawio" src="https://github.com/user-attachments/assets/098fed9b-6d7d-400f-a5d8-d6acb521774a" />

## Sequence Diagram
Below is the sequence diagram for obtaining/shooting the rocket launcher.
<img width="1562" height="597" alt="launchersequence" src="https://github.com/user-attachments/assets/f3109d6e-f5c9-409d-ab58-c2b257fba6d0" />
