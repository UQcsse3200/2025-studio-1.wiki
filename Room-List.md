# Rooms List

There are 5 rooms currently implemented at this stage in the game. The map is ordered linearly, with the player starting 
on the left and traversing to their right to the next progressive room. The current rooms from left to right are:

- Spawn Room (Currently called ForestGameArea.java for coding compatibility reasons)
- Reception
- Main Hall
- Security
- Office
- Elevator
- Research
- Storage
- Shipping
- Server

UML 
<img width="1827" height="821" alt="image" src="https://github.com/user-attachments/assets/6a5b2e20-2cfb-4453-b5b9-b950d30cbea0" />


## Spawn Room

This is the left-most room and the room that the player spawns in. The player spawns in at the left-most side of the screen.
Undecided how many or which enemies are to spawn here. Contains key card number 1 as well as the key card 1 door, so to leave the 
room the player must pick up the key card (This is done as a sort-of tutorial). There are only 4 small marble platforms in the room.

## Reception

This is the second room, contains a simple parkour section for the player to get used to the controls. No enemies spawning currently

## Main Hall

Third room, Contains various objects and sprites 

## Security Room

Security Room Contains camera sprites, and another simple parkour section with the door in the top right corner of the screen.

## Office room

Office room contains related sprites and background

## Elevator Room
 
this is the sixth room and this has a locked door which requires a level 2 key card to access the next rooms. Currently has the background implemented but no sprites as of yet.

## Research Room
This is the seventh room containing objects and sprites

## Shipping Room

The eighth room. Contains boxes in the centre of the screen upon which have collision, and these boxes are also integrated in with the background.
Collisions also exist for the crane and the conveyor as the player needs to parkour to the top right side of the screen to progress to Storage room.

## Storage Room
This is the ninth room. The player is spawned atop the conveyor in the top left corner of the screen as this room directly carries on from the Shipping room. It features a weapon pickup under the conveyor and enemy spawns in the bottom right of the screen.

## Server Room

Server Room which is the tenth room and contains three platforms on the right side of the map. GhostGPTs spawn on the top-most platform and a rifle spawns on the middle platform, kind of 'guarded' by the enemies. Also filled with server rack foreground sprites, crates and railings to add ambience to the game. Currently enemies and rifle are not spawning as of yet.


