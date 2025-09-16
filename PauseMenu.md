# Introduction 
The pause and resume feature is used for stopping all actions in the game and allows the user to adjust settings, quit, resume, save and load. 

## UML
<img width="1200" height="1150" alt="LoadSaveLoader" src="https://github.com/user-attachments/assets/45aa7249-2675-4627-9a7e-90bf1ba90618" />

## Overview of pause display
After the 'esc' key is pressed the game will freeze all entities and display the pausescreen Ui until the game is resumed. While in this state the internal game clock is stopped preventing any actions outside interacting with the Pause screen can occur. Whilst this screen is open they player can resume by pressin 'esc' or the resume button, save the game, access settings or quit to the main menu screen.
