# Tutorial Page
The tutorial system show new players the basic game controls and machanics through a sequence of steps. Each step contains a title, a description and an animated clip. The tutorial UI allows players to navigate between steps using Next and Previous button and provides option to return to the main menu.




## Example
A `tutorial` button is provided in the main menu for player to access the tutorial. When the tutorial is opened, the Tutorial Screen displays the first step of the tutorial.
The UI includes:
* A title
* A description
* An animated clip
* Navigation buttons:
  * Previous - goes to the previous step (hidden on the first step)
  * Next - goes to the next step (hidden on the last step)
* Main Menu button -> returns to the main menu
<img width="1000"  alt="TutorialExample" src="https://github.com/user-attachments/assets/6bc753b1-1502-489c-b34a-876aa8e4828e" />

## UML
### Classes
**TutorialClip**: Describes an animated clip made from PNG frames.

**TutorialStep**: Represents a single tutorial step (title, description, and optional clip).

**TutorialScreen**: ScreenAdapter that sets up the tutorial screen and registers UI.

**TutorialScreenDisplay**: UI component that renders tutorial steps, handles navigation, and provides return to main menu.

<img width="1000" height="377" alt="TutorialUML" src="https://github.com/user-attachments/assets/085e862f-9608-4a99-83f1-49d26db5b6d0" />



## Implementation
### Tutorial Screen
* Creates a list of TutorialStep objects, including title, description and clip.
* Passes these steps to a new TutorialScreenDisplay
```
List<TutorialStep> steps = List.of(
                new TutorialStep("Welcome!", "Use WASD to move your character.",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true)),
                new TutorialStep("Attack", "Use space to attack enemies.",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true)),
                new TutorialStep("Pick up item", "Walk on an item to pick it up",
                        new TutorialClip("images/tutorial/move", "frame_%04d.png", 25, 12f, true))
        );

        Entity ui = new Entity();
        ui.addComponent(new TutorialScreenDisplay(game, steps))
                .addComponent(new InputDecorator(stage, 10));
```

## TutorialScreenDisplay
* Render the tutorial UI and handle navigation
** Next and Previous Button listeners**
* Next button
```
nextBtn.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                if (currentStep < steps.size() - 1) {
                    currentStep++;
                    showStep(currentStep);
                }
            }
        });
```
* Previous button
```
prevBtn.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                if (currentStep > 0) {
                    currentStep--;
                    showStep(currentStep);
                }
            }
        });
```

## TutorialStep
```
public TutorialStep(String title, String description, TutorialClip clip) {
        this.title = title;
        this.description = description;
        this.clip = clip;
    }

    public String getTitle() { return title; }
    public String getDescription() { return description; }
    public TutorialClip getClip() { return clip; }
```

## TutorialClip
```
public class TutorialClip {
  public final String folder;
  public final String pattern;
  public final int frameCount;
  public final float fps;
  public final boolean loop;

  public TutorialClip(String folder, String pattern, int frameCount, float fps, boolean loop) {
    this.folder = folder;
    this.pattern = pattern;
    this.frameCount = frameCount;
    this.fps = fps;
    this.loop = loop;
  }
}
```

## AnimatedClipImage