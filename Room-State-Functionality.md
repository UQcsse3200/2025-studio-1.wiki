# Room State
The code related to room state functionality is integrated within ```GameArea.java``` and all the concrete classes implementing it. The main functionality is event-driven and static variables. Static variables are usually avoided, so each room has only a single static variable related to it's room state and its respective static setter to limit the use of global variables.

The static setters & variables are identical in each room. In Java, if you have a static variable and setter in an abstract class, it won't make a copy for each class inheriting it.

An event-driven approach was chosen so that each code is modulated correctly. Furthermore, it's now very easy to extend existing code and make more things happen when a room is cleared (i.e. a text book appears when room clears -> just add a listener). For example, Team 2's teleporter also enables after room cleared by listening on to the event, and until then is disabled (unless room is already cleared). The main functionality is implemented in the abstract class. Here is a flowchart representing the sequence of events:

## Flow Chart

<img width="562" height="731" alt="roomStateFlowChart" src="https://github.com/user-attachments/assets/baf062fc-4616-46da-a49b-d7ec631a3648" />

## UML Diagram

This UML Diagram displays the related classes and functionality with respect to the room states:

<img width="1081" height="595" alt="RoomStateListUMLDiagram" src="https://github.com/user-attachments/assets/20fec59a-f960-40af-a17f-c8f083bf9126" />

The order of operations starts with the abstract class GameArea. The doors are registered into with ```registerDoors(...)``` and they are kept in the field ```doorList``` in GameArea. An event for ```"room cleared"``` is added to GameArea's event handler. Enemies are also register with ```registerEnemy``` and each enemy increments ```GameArea```'s internal integer ```enemyCount```, and then ```GameArea``` calls ```addListener``` on the entity's death event. When each enemy's death happens, this integer is decremented, and each time it checks for if there are any enemies left (if the integer tracker is 0). Once this happens, the ```"room cleared"``` event is triggered. This enables the teleporter and unlocks all the doors and runs the ```clearRoom``` static function in the respective concrete class.

In the concrete classes (```RoomArea```), there is a single static boolean to check if the room has been cleared, as well as 2 static setters to make this variable true and false. (Just having one static setter with an argument would be unclear; it would be like ```setIsClear``` which someone might assume sets the clear variable is true, so I decided two static setters, ```clearRoom``` and ```unclearRoom``` would be more transparent to other developers). The class ```MainGameScreen``` uses the static setters for two reasons:

1. Unclearing all rooms: when the game starts, all rooms need to be uncleared so enemies actually spawn (```unclearAllRooms```).
2. When a game is loaded from a save file, all the rooms up to but excluding the room the player got up to should be cleared (```clearUpTo```).