# Description
The mini-map is a visual representation of all the rooms in the order that they can be traversed in. The mini-map shows the rooms that the player has been to while the rooms that player has not visited are shown as locked. The images of these are provided below.

The mini-map can be brought up by pressing `TAB` while in game (after pressing play in the main menu screen). The player can zoom in using the `=` key or by scrolling up on the mouse wheel. The player can zoom out using the `-` key or by scrolling down on the mouse wheel. The mini-map is also draggable that is, the player can hold down `Mouse 1` and drag it to see all the different rooms that are present. The player can also move the mini-map image to the right or to the left with the right and left arrow keys respectively.

The mini-map is also clamped to the screen, i.e., it is not lost if moved out of the screen. The minimap will never move out of the screen if using arrow keys to pan the mini-map. If the dragging with the mouse is used to pan the mini-map goes just outside the right border of the screen but can be brought back by just dragging it back in or using the left arrow key.

# Class Diagram
![MinimapUML](https://github.com/user-attachments/assets/14ae550b-fce5-4936-9024-716afd89fc9d)

# Mini-map Images
Each room's image separately can be found [here](../blob/main/source/core/assets/images/minimap-images).

## Complete mini map image
![minimap](https://github.com/user-attachments/assets/0f9cbae8-1cb8-474e-8503-83fb632e521d)

The entire image is too big to be shown together, so here's the rooms in a continuous order from start to finish (left to right in traversal).

## Locked image
<img width="1280" height="720" alt="Locked" src="https://github.com/user-attachments/assets/59f5835f-d8a6-41f9-a87e-11ebb85d0f6f" />

In the case where the player has not yet visited a room, the room images as seen in the complete image will be replaced by the lock image above.

# Backend
The backend is composed of the Minimap class, which handles all the logic behind positioning, scaling and representing the mini map. It runs independent of the front end and the documentation for the class can be found here: [MiniMap Backend](https://github.com/UQcsse3200/2025-studio-1/wiki/MiniMap-Backend)