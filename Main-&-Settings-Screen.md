# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The Main Menu Screen is the starting screen.

* Main Screen
<p align="left">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/8d806cb5aaf0419670e1d02ca55a7abb3a5f8cc5/assets/wiki/main_screen.png" width="500">
</p>

* Settings Screen
<p align="left">
<img src="https://github.com/UQcsse3200/2025-studio-1/blob/8d806cb5aaf0419670e1d02ca55a7abb3a5f8cc5/assets/wiki/settings_screen.png" width="500"><br>
</p>
<sub><sup>Background image generated with ChatGPT</sup></sub>
<br><br>
Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!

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