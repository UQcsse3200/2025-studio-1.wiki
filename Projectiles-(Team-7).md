Projectiles Entities are a type of entity which can move at a predetermined velocity. Additional components can also be added to projectiles, such as collision layers to adjust which other entities it can collide with. Projectiles can also be given combat stats components which determine how much damage they can do upon collision. 

For example, take the pistol round which deals 8 damage upon contact with NPCS:

<img width="250" height="250" alt="round" src="https://github.com/user-attachments/assets/68122ecb-977b-4dbe-b4f1-a840f209285d" />

A base projectile has a Physics and physics projectile component. Below is the class diagram for the pistol bullet:

<img width="1091" height="684" alt="projectile_uml drawio" src="https://github.com/user-attachments/assets/e1a6ede9-3893-4a37-bf49-c87a8d9bcee3" />

Process to create and fire a projectile: 
1. Add your create projectile method to the projectileFactory class (eg. createMissile())
2. Add any additional components you desire (texture, combat, etc)
3. Set the collider layer to the physics layer of your choice (eg. npc, player) and use the .filter method to determine whiche entities you want the projectile to collide with.

Up to this point there should be a method looking like this:
<img width="1154" height="692" alt="image" src="https://github.com/user-attachments/assets/13d48f07-2397-4795-88fe-33e2a825182b" />

4. Spawn your projectile at your desired location (example method)

<img width="896" height="183" alt="image" src="https://github.com/user-attachments/assets/f25690d3-b58f-42db-9e86-a10a82de0c95" />

5. After spawning the bullet, execute the fire method in your desired direction and speed:

<img width="764" height="118" alt="image" src="https://github.com/user-attachments/assets/63fb2a9b-060f-4735-b53b-26e6dddedd6d" />

If the projectile collides with an entity, or exceeds its lifetime (5 seconds) it will despawn.