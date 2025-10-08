# Description
The minimap backend handles all the logic associated with the creation, configuration and rendering of the in game minimap.
This class holds all the data related to the positioning, scale and image paths for all images in the minimap. In order to use it it must be constructed and in some capacity passed the information about the room layout, after which, it can be opened and have transformations applied. Upon calling the render method, it will return the necessary data to directly generate the UI representation of the minimap.

# Usage
The minimap has no dependencies on other classes and can be used completely by itself. You will, however, have to ensure that all rooms you intend to add have a corresponding image in the images/minimap-images folder named 
"{room_name}.png"
