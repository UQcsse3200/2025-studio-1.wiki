# Rooms List

There are 5 rooms currently implemented at this stage in the game. The map is ordered linearly, with the player starting 
on the left and traversing to their right to the next progressive room. The current rooms from left to right are:

- Spawn Room (Currently called ForestGameArea.java for coding compatibility reasons)
- Shipping Room
- Office
- Security Room
- Server Room

## Spawn Room

This is the left-most room and the room that the player spawns in. The player spawns in at the left-most side of the screen.
Undecided how many or which enemies are to spawn here. Contains keycard number 1 as well as the keycard 1 door, so to leave the 
room the player must pick up the keycard (This is done as a sort-of tutorial). There are only 4 small marble platforms in the room.

## Shipping Room

The second room. Contains boxes in the centre of the screen upon which have collision, and these boxes are also integrated in with the background.
Undecided how many or which enemies are to spawn here.

## Office room

Contains office room sprites

## Security Room
Security Room Contains camera sprites

## Server Room

Server Room which contains three platforms on the right side of the map. GhostGPTs spawn on the top-most platform and a rifle spawns on the middle platform, kind of 'guarded' by the enemies. Also filled with server rack foreground sprites, crates and railings to add ambience to the game.
