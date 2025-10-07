# Introduction 
saving and loading is a required field that allows the user to save their current game in a file to be accessed at a later point via the loading mechanic. The saving is accessed through the [Pause screen](url) and the loading can be accessed via the [main screen](url) respective UI's.
## UML
<img width="1400" height="1150" alt="LoadSaveLoader" src="https://github.com/user-attachments/assets/45aa7249-2675-4627-9a7e-90bf1ba90618" />


# Sprint 2
## Implementation
This Sprint introduced the core foundations and classes necessary for the saving and loading mechanics to be utilized. as of Sprint 2 the Loading takes is initialised as another form of the MainGameScreen class which has a second method constructor to overload it taking in a String file which will be properly implemented in future sprints. From there it loads in the inventory from the json passed into it. This new constructor uses a switch case for all the different areas (currently can only take the forest game area) and makes the gameArea that specific area (yes it bad practice I think however it was the only way that was working).

<img width="200" height="350" alt="Screenshot 2025-09-16 210359" src="https://github.com/user-attachments/assets/22741f16-47cb-46c3-acc0-91919caed77f" />


The Save file is in json format and is outputted like above allowing the future implementation of libgdx json code methods to manipulate the classes that will need to be loaded.

# Sprint 3
This sprint refactored the entire saving and loading system to streamline, allow easy reading and address some of the bugs that were in place 

## Testing 
loading tests will be added in sprint 3
