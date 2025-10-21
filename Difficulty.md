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

## Integration with Wave Functionality

In terms of the wave functionality, the first wave for each room will be at the float that ```getRoomDifficulty()``` returns, and then the second waves is + 0.25 of ```getRoomDifficulty()```, regardless of position or chosen difficulty. This will probably have overlap for the second room, but at least the player has a chance to reload and get a feel of the room before the slight difficulty increase.

## Adding / Changing Difficulties

In order to add a difficulty, need to:
- Add another enum option in DifficultyType.java with a specified float constant
- Creating another button in DifficultyMenuDisplay.java that applies the difficulty

In order to change the scaling, need to:

- Change the getRoomDifficulty function in Difficulty.java
- Can also change the 'baseline' difficulty for the already set difficulties by changing their float in DifficultyType.java

## Testing Plan
This java file holds unit tests for Difficulty:
```DifficultyTest.java```
Has the following unit tests:
- ```RoomProgression()```: Tests that increasing the float argument in ```getRoomDifficulty``` returns a higher float number (testing that rooms progress throughout the game) as well as tests that the return number is in a reasonable float factor (between 0f and 5f)
- ```diffProgression()```: Tests that increasing the difficulty set (i.e. choosing Easy vs Insane) makes ```getRoomDifficulty``` return a higher number as well as tests that the return number is in a reasonable float factor (between 0f and 5f)
- ```testExtremes()```: tests the easiest possible difficulty is at least more than 0f, and tests that the most hardest difficulty is at most 5f (to test that the progression doesn't go outside what is expected)
- Logging is used as well to show what difficulty is applied on button pressing, difficulty switching, as well as on game start, when the game is played.

If more difficulties that are easier or harder are added, it's important to update these unit tests with additional float scaling. The current unit tests are made with a bit of room (Insane only goes up a little over 4f) so that there is still 'room' to add more difficulties. Furthermore, if the start game functionality is changed, making sure that a difficulty is set is imperative because the functionality and would crash the game if ServiceLocator does not have a difficulty.