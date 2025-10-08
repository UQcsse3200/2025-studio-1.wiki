# Description
The minimap backend handles all the logic associated with the creation, configuration and rendering of the in game minimap.
This class holds all the data related to the positioning, scale and image paths for all images in the minimap. In order to use it it must be constructed and in some capacity passed the information about the room layout, after which, it can be opened and have transformations applied. Upon calling the render method, it will return the necessary data to directly generate the UI representation of the minimap.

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
map.put(new Vector2(0, 0), "spawn);
Minimap minimap = new Minimap(1080, 1920, map);
```

## Constructor with initialisation from a config file
This constructure initialises the minimap from a given valid config file.
```java
Minimap minimap = new Minimap(1080, 1920, "configs/room_layout.txt");
```
# Methods
## render
## zoom
## getScale
## pan
## reset
