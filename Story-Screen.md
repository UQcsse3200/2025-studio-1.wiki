Wiki page for the story screen

The story screen is a text based display at the beginning of each game. Using the game story as its prompt https://github.com/UQcsse3200/2025-studio-1/wiki/Design-Document#story. The text is progressively displayed as if being typed. Pressing `space` while text is being being typed causes the section to be displayed in full. Pressing `space` once the text in a section has been fully typed causes the next section of text to begin displaying. Once all sections have been viewed the game begins. Pressing `esc` skips the remaining sections to begin the game as well.

## UML 

### Classes 

**StoryScreen**: Represents the screen that displays the story text to the player. 

**GdxGame**: The `setScreen()` method of this class is used within `StoryScreen.java` to transition to the main game. 

<img width="1636" height="1346" alt="Story Screen" src="https://github.com/user-attachments/assets/27db9fd0-49ca-4d88-b1e5-0747151ed488" />