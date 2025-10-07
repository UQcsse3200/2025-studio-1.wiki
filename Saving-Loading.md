# Introduction 
saving and loading is a required field that allows the user to save their current game in a file to be accessed at a later point via the loading mechanic. The saving is accessed through the [Pause screen](url) and the loading can be accessed via the [main screen](url) respective UI's.
## UML - sprint 2 now outdated 
<img width="1400" height="1150" alt="LoadSaveLoader" src="https://github.com/user-attachments/assets/45aa7249-2675-4627-9a7e-90bf1ba90618" />


# Sprint 2
## Implementation
This Sprint introduced the core foundations and classes necessary for the saving and loading mechanics to be utilized. as of Sprint 2 the Loading takes is initialised as another form of the MainGameScreen class which has a second method constructor to overload it taking in a String file which will be properly implemented in future sprints. From there it loads in the inventory from the json passed into it. This new constructor uses a switch case for all the different areas (currently can only take the forest game area) and makes the gameArea that specific area (yes it bad practice I think however it was the only way that was working).

<img width="200" height="350" alt="Screenshot 2025-09-16 210359" src="https://github.com/user-attachments/assets/22741f16-47cb-46c3-acc0-91919caed77f" />


The Save file is in json format and is outputted like above allowing the future implementation of libgdx json code methods to manipulate the classes that will need to be loaded.

# Sprint 3
This sprint refactored the entire saving and loading system to streamline, allow easy reading and address some of the bugs that were in the code. This included a redesign and adjusted the code to be in proper Json format to allow easy reading. The creation of a SaveGame file and its 3 nested classes improves the readability of the json file and allows easier manipulation for future extension. 

## UML 
<img width="813" height="596" alt="image" src="https://github.com/user-attachments/assets/98bff52c-a6f4-4794-8c38-c135acf016f8" />

## sequence diagram 
see below for a sequence diagram up to the point of creating a entity at which point it gets far too hard to follow as it goes into the components unique to each item type <br>
<img width="716" height="712" alt="image" src="https://github.com/user-attachments/assets/6cdf4162-c049-4a16-802f-5f0c7d7fe4b0" /> <br>

## example of inventory by end of sprint three
the current example of the inventory when saved this current framework allows for easy retrieval and setting from loading file by way of the tw onested classes within the GameState class. You can access all player Information bar the inventory by the player variable which is made from a information clas. The inventory is accessed via a arraylist made from specific item statistics.<br>

<img width="297" height="875" alt="image" src="https://github.com/user-attachments/assets/c408e819-25fe-470b-a0a9-e244b73ca84f" />
##extending 
to extend the file saving and loading to include new components the item creation method in the SaveLoadService class will need to be adjusted to feed the information to and from as well as putting in the necessary getters and setter methods to ensure proper retrieval.

For testing these functions (future implementation ) adjust the valid savefile or create a new json in the test files folder.
## Testing 
loading tests will be added in sprint 4 (i ran out of time i have no idea how it takes me so long to make file loading and saving) As far as testing goes at the moment it is a manual check of looking at the json file and comparing if it can save and load in the proper information thats been parsed through it. 

Currently due to the setbacks from small errors the testing is not implemented properly and as of [07/10] is causing a test case failure this will be refactored out in the next sprint. The errors recieved were due to a small minor change in the fileloader class that went completely unoticed (changed a value to Object in json.fromjson()) and problems stemming from the way the saved files were written where some were public and so were getting written in but not being able to be accessed. 

