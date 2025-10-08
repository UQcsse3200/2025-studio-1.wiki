# Description
The minimap backend handles all the logic associated with the creation, configuration and rendering of the in game minimap.
This class holds all the data related to the positioning, scale and image paths for all images in the minimap. In order to use it it must be constructed and in some capacity passed the information about the room layout, after which, it can be opened and have transformations applied. Upon calling the render method, it will return the necessary data to directly generate the UI representation of the minimap.

The java class can be found here: [Minimap](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/screens/Minimap.java)
The tests for the class can be found here: [MinimapTest](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/test/com/csse3200/game/components/screens/MinimapTest.java)

# Usage
The minimap depends on the discovery service and current game area. You will have to ensure that all rooms you intend exist as a `GameArea` with a `toString` method that returns the name of the area. Each room also must be registered with the `DiscoveryService` and have have a corresponding image in the `images/minimap-images` folder named "{room_name}.png"

# Config file
The minimap can be constructed using a config file. One already exists in the config folder and is called "map_layout.txt". Any changes to the map should be reflected in this file. This file has the format shown below.

`room_name, x, y`

Each line contains the name of the room and it's x and y coordinates in the grid of map rooms. The x and y coordinates are integers and are measured relative to the spawn room which is given coordinates (0, 0). 

For example, if a room was added directly above the spawn room called "Upstairs". The file should be changed to include the following:

`Upstairs, 0, 1`

# Constructor
This class has three constructors.
## Basic constructor
The basic constructor simply initialises all required values and takes in parameters of the minimap screen width and height. All rooms would need to be added manually with the addRoom method.
```java
Minimap minimap = new Minimap(1080, 1920);
minimap.addRoom(new Vector2(0, 0), "spawn");
```

## Constructor with initialisation form a map
This constructor initialises the minimap using the map passed in that contains key value pairs of grid coordinates and room names.
```java
Map<Vector2, String> map = new HashMap<>();
map.put(new Vector2(0, 0), "spawn");
Minimap minimap = new Minimap(1080, 1920, map);
```

## Constructor with initialisation from a config file
This constructure initialises the minimap from a given valid config file.
```java
Minimap minimap = new Minimap(1080, 1920, "configs/room_layout.txt");
```
# Methods
## open
This method is sent to the minimap when it is opened, it determines where to centre the minimap and allows the map to be rendered. It checks and updates what rooms that have been been discovered. If a room is discovered, it is replaced by it's actual image in the render method rather than the default locked image.
```java
minimap.open(); // opens and updates the minimap
```
## render
This method returns a map from Vector2 to String, this maps the coordinates of each image on the picture to the path to the image that should be shown at that position. The position specifies where the centre of the image should be placed on the screen with the coordinate (0, 0) being the bottom left of the screen with x and y increasing as you go right and up.

The render method is dynamic, and will thus only return the entries in the map that would be currently visible on the screen. As calls are made to zoom and or pan, the data returned by the render method will change, possibly including or removing entries.
```java
minimap.render() // returns all images and their positions
```
## zoom
This method changes the zoom on the minimap by the percentage specified by the argument, i.e if 10 is passed into the method, the map will zoom in by 10%. The zoom will be handled and reflected in the next render call.
```java
minimap.zoom(2f); // zooms in by 2%
```
## getScale
This method returns the current scale of the images in the minimap to assist with drawing it on the screen. All images should be multiplied by the scaling factor before being displayed on the screen.
```java
minimap.getScale() // returns the scale factor to apply to the images
```
## pan
This method pans the minmap by the vector provided, which is a vector contaning x and y coordinates which represent how many screen coordinates to pan by. 
```java
minimap.pan(new Vector2(-2, 5); // pans the minimap 2 pixels to the left and and 5 pixels up
```
## reset
Resets the centre and zoom on the minimap. The minimap will centre on the current room the player is in and reset to 100% zoom.
```java
minmap.reset();
```
## close
This method marks the minimap as closed, not allowing any render operations to be made.
```java
minimap.close()
```
# Related Components
This component is currently only used by the [MinimapDisplay](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/main/com/csse3200/game/components/screens/MinimapDisplay.java)