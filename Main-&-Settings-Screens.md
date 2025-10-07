# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

The game includes five primary screens: the Main Menu Screen, Main Game Screen, Settings Screen, Tutorial Screen, and Difficulty Screen.

## Main Menu Screen
The Main Menu Screen is the starting screen of the game, providing navigation to all other primary screens. 
<p align="left">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/8d806cb5aaf0419670e1d02ca55a7abb3a5f8cc5/assets/wiki/main_screen.png" width="500">
</p>
<sub><sup>Background image generated with ChatGPT</sup></sub>

## Main Game Screen
The Main Game Screen is split into different Game Areas which are used to create different levels and rooms. Read more [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Map-Rooms(Structure-and-connectivity)).

## Settings Screen
The Settings Screen allow players to adjust game settings.
<p align="left">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/8d806cb5aaf0419670e1d02ca55a7abb3a5f8cc5/assets/wiki/settings_screen.png" width="500">
</p>
<sub><sup>Background image generated with ChatGPT</sup></sub>

## Tutorial Screen
The Tutorial Screen provides instructions for playsers on how to play the game. Read more [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Tutorial-Page).

## Difficulty Screen
The Difficulty Screen allows player to choose a difficulty level for the game. Read more [here](https://github.com/UQcsse3200/2025-studio-1/wiki/Difficulty).

<br>

# Usage

## Add a new screen 
Create a new screen class, e.g. NewScreen.

``` Java
  public class NewScreen extends ScreenAdapter {
    ...
  }
```

Then, register the new screen in `GDXGame.java` by adding `NEW_SCREEN` to `ScreenType` and modifying `newScreen`:
``` Java
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen
``` Java
  private void switchScreen(GdxGame game, ScreenType screenType) {
    game.setScreen(screenType);
  }
```