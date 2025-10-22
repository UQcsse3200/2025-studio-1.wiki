# Overview
This page details all background sprites used within the game alongside explanations on how to add new backgrounds and apply them to any given game area.
# Sprites
The following are the backgrounds able to be used in the game right now.
<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/SpawnWiki.png" />
Spawn - 
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/ReceptionWiki.png" />
Reception -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/MainHallWiki.png" />
Main Hall -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/SecurityWiki.png" />
Security -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/OfficeWiki.png" />
Office -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/shipping_storage_refurb/assets/wiki/backgrounds/ElevatorWiki.png" />
Elevator -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/ResearchWiki.png" />
Research -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/ShippingWiki.png" />
Shipping -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/StorageWiki.png" />
Storage -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/ServerWiki.png" />
Server -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/shipping_storage_refurb/assets/wiki/backgrounds/TunnelWiki.png" />
Tunnel -
_Credit: Made by @Quafan_

<img width="877" height="620" alt="image" src="https://github.com/UQcsse3200/2025-studio-1/blob/main/assets/wiki/backgrounds/SecretWiki.png" />
Secret -
_Credit: Made by @Quafan_

# How To Use
The following section will show you how to easily add new backgrounds to TerrainFactory.java for use in Game Areas.
## Creating a New Terrain Component
To add new backgrounds for use you must do the following:
- Add your background (.png) to `Images` within the `assets` folder in `core`.
- Add a new (appropriately named) constant to the `TerrainType` enum in `TerrainFactory`.
- Create a new switch case that shares your enum constant within the `createTerrain` function and fill in similarly to the `SPAWN_ROOM` and `LOBBY` cases.
- (Temporary) Also add your image to the `forestTextures` within `ForestGameArea`.
- Your new background is ready to use!
## Using Your New Terrain Component
This part is fairly simple:
- In a `GameArea` file add a `spawnTerrain` function and include the following: terrain = terrainFactory.createTerrain(TerrainType.enum); where enum is the constant associated with your background.
- And you should be good to go!