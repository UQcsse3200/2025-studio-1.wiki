# Homing Projectiles

Homing projectiles are a type of projectile within Clash of Clankers which move towards a target. This is done through the HomingPhysics class, which extends upon existing projectile physics (see https://github.com/UQcsse3200/2025-studio-1/wiki/Projectiles for more details on base projectile). A homing projectile is constructed as seen below:

<img width="1226" height="751" alt="image" src="https://github.com/user-attachments/assets/e6f559a5-31fa-4acd-9962-973ec0450491" />

The Homing physics components chooses a target upon spawning (a non player combat entity), and throughout its lifetime its velocity undergoes vector interpolation, updating its direction based on its position relative to the target. This results in a homing affect, and the degree to which the projectile homes in on a target can be adjusted by changing its turn rate. 

Homing Projectiles have a couple of uses within Clash of Clankers. First, as an "Aimbot" powerup given to the player. This allows the player to shoot homing projectiles for 10 seconds, giving them a significant edge in combat. The second usage is within the rocket launcher weapon, which has homing projectiles by default (see https://github.com/UQcsse3200/2025-studio-1/wiki/RocketLauncher for more details)