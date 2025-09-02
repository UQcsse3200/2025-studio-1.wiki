# Overview
The pause menu is a visual overlay that appears on top of gameplay, providing the options to resume the game, restart the game or return to main menu.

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
In `render()`:
* only update physics when not paused:
```
if (!isPauseVisible) {
  physicsEngine.update();
}
```

* pressing `ESC` toggles the overlay on and off:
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

`showPauseOverlay()` creates the pause menu UI entity and listens for "resume" events:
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

`hidePauseOverlay()` cleans it up when `Resume` is triggered:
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

## PauseMenuDisplay
Button listeners for `Resume`, `Restart` and `Main Menu` buttons in `addActors()`:
```
resumeBtn.addListener(new ChangeListener() {
  @Override
  public void changed(ChangeEvent event, Actor actor) {
    logger.debug("Resume button clicked");
    entity.getEvents().trigger("resume");
  }
});

restartBtm.addListener(new ChangeListener() {
  @Override 
  public void changed(ChangeEvent event, Actor actor) {
    logger.debug("Restart button clicked");
    game.setScreen(ScreenType.MAIN_GAME);
  }
});

mainBtn.addListener(new ChangeListener() {
  @Override
  public void changed(ChangeEvent event, Actor actor) {
    logger.debug("Main Menu button clicked");
    game.setScreen(ScreenType.MAIN_MENU);
  }
});
```