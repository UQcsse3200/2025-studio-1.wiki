# Difficulty Setting

The functionality for the difficulty setting is outlined in this wiki page. It mostly utilises the Enemy Scaling functionality, as when NPC Factory is called, a 'scaling factor' float argument is used which scales the difficulty.

The difficulty was designed so that the enemies get harder as the game progresses. Furthermore, there is an option at the start of the game for the player to choose a preset difficulty, which would affect the 'baseline' difficulty for the enemies. The 4 following difficulties are present in the game so far:

- Easy
- Normal
- Hard
- Insane

A Difficulty class is used to hold the difficulty type throughout the game, and has a method where a room area would invoke it with the room area's room number, and gets returned a float ready to call NPC Factory. It has been designed so that the room numbers are expected between 1 and 15.

## Diagrams

This UML Diagram displays the interaction between the different classes:

### UML Diagram

<img width="1141" height="861" alt="DifficultyUML" src="https://github.com/user-attachments/assets/0dadeb20-37a7-4434-b93d-eabe4a17bc4d" />

After the player sets the difficulty, DifficultyMenuDisplay calls the Difficulty constructor with a specified DifficultyType enum. When the user clicks 'apply', the difficulty is set and put into ServiceLocator. Then, all rooms that inherit GameArea can use their specified float to find the Difficulty class in ServiceLocator, and then call the method getRoomDifficulty to return a float ready to be used as an argument when calling NPC Factory.

This sequence diagram displays the sequence of events:

### Sequence Diagram

<img width="997" height="1003" alt="DifficultySequencediagram" src="https://github.com/user-attachments/assets/c770a7dd-d605-4515-a44a-1ee0cfffef70" />

## Adding / Changing Difficulties

In order to add a difficulty, need to:
- Add another enum option in DifficultyType.java with a specified float constant
- Creating another button in DifficultyMenuDisplay.java that applies the difficulty

In order to change the scaling, need to:

- Change the getRoomDifficulty function in Difficulty.java
- Can also change the 'baseline' difficulty for the already set difficulties by changing their float in DifficultyType.java

## Testing
Refer to this wiki page for testing:
...
