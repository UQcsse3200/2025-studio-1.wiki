# Rocker Launcher Weapon
The rocket launcher is a weapon that launches a homing rocket at the enemy that deals high damage and leaves an explosion in its wake

## Stats
- **Damage**: 80
- **Magazine Capacity**: 1 rocket
- **Reload Time**: 2 seconds
## Description

## Assets
### Rocket Launcher
[Source](https://www.vecteezy.com/vector-art/22276361-rocket-launcher-in-pixel-art-style)
![rocket-launcher-in-pixel-art-style-vector](https://github.com/user-attachments/assets/766d8aeb-e030-44a4-928f-548263f46bb4)

### Rocket
This was generated from ChatGPT
<img width="1024" height="1024" alt="ChatGPT Image Oct 6, 2025, 12_28_21 AM" src="https://github.com/user-attachments/assets/13d8147d-9f5b-459c-a624-cd64afdf5903" />

### Rocket Explosion Animation
[Source](https://www.freepik.com/free-vector/video-game-explosion-animation-pixel-art-explosion-animation-frames_13437690.htm#fromView=keyword&page=1&position=0&uuid=a1303aff-33a2-4279-8e6a-c3965b45c6e8&query=Pixel+art+explosion)
<img width="567" height="440" alt="1601 m00 i104 n010 P c25 259592090_Video_game_explosion_animation_in_Pixel_Art _Explosion_animation_frames-removebg-preview" src="https://github.com/user-attachments/assets/ea815b6d-471b-401c-9965-7741fc15756b" />

### Sounds
[Sound](https://pixabay.com/sound-effects/launching-missile-313226/)
## Testing Plan
| File | Testing Done|
|----------|----------|
| `LauncherConfig`| Values for the config were verified to be valid/not null |
| `TouchAttackComponent` | When rockets hit a target, they should explode with the animation. When regular projectiles hit a target, no explosion should happen.
| `ProjectileFactory` | Rockets should spawn from the rocket launcher and not other bullets
