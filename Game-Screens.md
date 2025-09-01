# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The Main Menu Screen is the starting screen.

<p align="left">
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/06e7ab4d80b8b835a8c6032a9b95e232d8cfd5e4/assets/wiki/main_screen.png" width="500"><br>
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/06e7ab4d80b8b835a8c6032a9b95e232d8cfd5e4/assets/wiki/settings_screen.png" width="500"><br>
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/06e7ab4d80b8b835a8c6032a9b95e232d8cfd5e4/assets/wiki/win_screen.png" width="500"><br>
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/06e7ab4d80b8b835a8c6032a9b95e232d8cfd5e4/assets/wiki/death_screen.png" width="500"><br>
<sub><sup>Background image generated with ChatGPT</sup></sub>
</p>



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