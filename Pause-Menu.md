# Overview
The pause menu overlay allows user to pause the current game process, with the options to resume the game, restart the game or return to main menu.

# Examples
## Paused Screen
Pressing the `ESC` key during the game brings up the pause menu.
<p align="left">
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/5b961855a04042369926ca74af960ce196caf71c/assets/wiki/paused_screen.png" width="800"><br>
</p>

## Resumed Screen
Clicking the `Resume` button resumes the game.
<p align="left">
<img src="https://raw.githubusercontent.com/UQcsse3200/2025-studio-1/5b961855a04042369926ca74af960ce196caf71c/assets/wiki/resume_screen.png" width="800"><br>
</p>

# Implementation
## MainGameScreen
In `render()`, pressing `ESC` toggles the overlay on and off:

```
  if (Gdx.input.isKeyJustPressed(Input.Keys.ESCAPE)) {
    if (!isPauseVisible) {
      showPauseOverlay();
    } else {
      hidePauseOverlay();
    }
    return;
  }
```

`showPauseOverlay()` creates the pause menu UI entity and listens for "resume" events.
```
private void showPauseOverlay() {
  Stage stage = ServiceLocator.getRenderService().getStage();
  pauseOverlay = new Entity()
      .addComponent(new PauseMenuDisplay(game))
      .addComponent(new InputDecorator(stage, 100));

  pauseOverlay.getEvents().addListener("resume", this::hidePauseOverlay);

  ServiceLocator.getEntityService().register(pauseOverlay);
  isPauseVisible = true;
}
```

`hidePauseOverlay()` cleans it up when `Resume` is triggered inside the overlay.
```
private void hidePauseOverlay() {
  if (pauseOverlay != null) {
    pauseOverlay.dispose();
    ServiceLocator.getEntityService().unregister(pauseOverlay);
    pauseOverlay = null;
  }
  isPauseVisible = false;
}
```