# Overview
The `DeathScreenDisplay` and `WinScreenDisplay`class classes show the game's end screens. 
The Death Screen is responsible displaying the "defeated" screen from main game screen when the player dies. It displays game status information such as current round and elapsed time, and provides options for user to either restart the game or return to main menu. The Win Screen appears when the player wins, displaying "Victory" message with similar information and options to continue or return to main menu.

# Example
## Death Screen
When player dies (player's health reaches 0), the Main Game Screen switches to the Death Screen
The Death Screen UI includes:
* "Defeated" title in red
* Labels for Round and Time (currently hardcoded as `Round: 1` and `Time: 00:00`
* Two buttons:
    * Try Again -> restarts the game
    * Main Menu -> returns to the main menu
<img width="720" alt="Screenshot 2025-08-31 at 8 22 29 PM" src="https://github.com/user-attachments/assets/87b32720-d572-4cee-bf7b-d75317d7412d" />

## Win Screen
The Win Screen can be triggered manually through the in-game terminal:
* Press `fn+F1` to open the terminal during game
* Enter the command: `winscreen`
The Win Screen UI includes:
* "Victory" title in green
* Labels for Round and Time (currently hardcoded as `Round: 1` and `Time: 00:00`
* Two buttons:
    * Continue -> (currently unimplemented)
    * Main Menu -> returns to the main menu
```
<img width="720" alt="win_screen" src="https://github.com/user-attachments/assets/1fbd5b19-5bd0-4cba-819e-17b783bd065c" />

# Death Screen Implementation
## MainGameScreen
In `render()`:
* Detects if the player is dead 
* If so, the screen switches to `DeathScreen`
```
if (player != null) {
    var playerStat = player.getComponent(CombatStatsComponent.class);
    if (playerStat != null && playerStat.isDead()) {
      game.setScreen(ScreenType.DEATH_SCREEN);
    }
}
```

## DeathScreenDisplay
Button listeners for `Try Again` and `Main Menu`:
```tryAgainBtn.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent changeEvent, Actor actor) {
    logger.debug("Try Again Button clicked");
    restartGame();
    }
});

mainMenuBtn.addListener(new ChangeListener() {`
    @Override
    public void changed(ChangeEvent changeEvent, Actor actor) {
    logger.debug("Main Menu button clicked");
    backMainMenu();
    }
});
```

# Win Screen Implementation
## WinScreenCommand
* The Win Screen can be triggered through the game terminal using the `winscreen` command:
```public class WinScreenCommand implements Command {
    private static final Logger logger = LoggerFactory.getLogger(WinScreenCommand.class);
    private final GdxGame game;
    public WinScreenCommand(GdxGame game) {
        this.game = game;
    }

    @Override
    public boolean action(ArrayList<String> args) {
        game.setScreen(GdxGame.ScreenType.WIN_SCREEN);
        return true;
    }
}
```

## WinScreenDisplay
Button listeners for `Continue` and `Main Menu`:
continue.addListener(
                new ChangeListener() {
                    @Override
                    public void changed(ChangeEvent changeEvent, Actor actor) {
                        logger.debug("Continue Button clicked");

                    }
                });

mainMenuBtn.addListener(
                new ChangeListener() {
                    @Override
                    public void changed(ChangeEvent changeEvent, Actor actor) {
                        logger.debug("Main Menu button clicked");
                        backMainMenu();
                    }
                });
```