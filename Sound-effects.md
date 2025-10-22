# Introduction

Sound effects refer to background music that is played in the main menu and screens accessed from the main menu (besides the game screen), and button clicking sounds on UI components (tutorial buttons, settings buttons etc.). 
These are both handled through the following dedicated services:

**MusicService** - controls background music depending on the active screen

**ButtonSoundService** - plays consistent click sounds for UI buttons

# UML

<img width="1264" height="936" alt="musicServiceuml" src="https://github.com/user-attachments/assets/228fa322-b996-4fc7-b28b-06ef349b7bd6" />
<img width="1099" height="894" alt="buttonservice uml" src="https://github.com/user-attachments/assets/00e2bda0-2ead-42df-94d8-ac00b4ce8479" />

# Usage

For **buttons sounds**, the player will notice that all UI buttons (besides the ones in the actual game), will generate a clicking sound once clicked on. 

For **music**, once the player has launched the game and entered the main menu, the music will automatically start playing. If the player would like the music to stop, they can go into the settings menu and untick the box next to the music button. Clicking apply after unticking will then make the music stop playing

Button sound source: https://pixabay.com/sound-effects/retro-coin-4-236671/<br>
Music source: https://pixabay.com/sound-effects/8bit-mix-56351/

<img width="625" height="550" alt="Screenshot 2025-09-29 165750" src="https://github.com/user-attachments/assets/d128916b-9077-49e1-94b2-2e7ad904c168" />
<img width="559" height="498" alt="Screenshot 2025-09-29 165917" src="https://github.com/user-attachments/assets/daddc7e9-6f31-4ef1-8066-019fdf172ecb" />

# Testing

Both services have a test file associated with them, made to test whether or not the sound plays when needed to

**[MusicServiceTest](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/test/com/csse3200/game/services/MusicServiceTest.java)** - MusicService

**[ButtonSoundServiceTest](https://github.com/UQcsse3200/2025-studio-1/blob/main/source/core/src/test/com/csse3200/game/services/ButtonSoundServiceTest.java)** - ButtonSoundService