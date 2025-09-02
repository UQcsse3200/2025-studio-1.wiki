## Weapons System
The weapons system uses the Factory Design pattern to create entities and attach components to later become weapons. Below is a UML Diagram showing how classes relate to one another.

## UML Diagram
<img width="500" height="500" alt="Weapons UML" src="https://github.com/user-attachments/assets/00bf1f9b-e74a-4ea9-aba5-6cf7a8cc8702" />



## Factories
The weapons system uses a WeaponsFactory and a ProjectileFactory. In the WeaponsFactory, the lightsaber, pistol, dagger and rifle are created. These start as a baseWeaponEntity which has Physics/Colliders to the weapon. Then, functions like createPistol() are used to assign the sprite, necessary components and stats. The ProjectileFactory is very similar, but with the necessary components for projectiles.

## Components
Necessary components can be created by extending the Component class. For weapons, we need a CombatStatsComponent, ItemHoldComponent, TagComponent and a TouchAttackComponent (for projectiles). The CombatStatsComponent is used to assign stats to the weapon. ItemHoldComponent is used to keep the weapon attached to the player. TagComponent helps with identification of melee and ranged weapons, so different keybinds/attacks can be used. The TouchAttackComponent is used for damaging enemies with bullets.

## Configs
In order to give the weapons stats, we use config files. In these, we assign values to different fields like `baseAttack` or `capacity`. These are coupled with `.json` config files. Then, when making the weapon in the WeaponsFactory, these values can be accessed, making the code modular.


